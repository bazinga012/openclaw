# OpenClaw Browser Architecture

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** How OpenClaw controls browsers — CDP protocol, headless vs GUI modes, sandbox containers, remote proxy, and Chrome Extension relay.

---

## Overview

OpenClaw includes a **built-in browser control system** that lets the AI agent navigate web pages, click elements, type text, take screenshots/snapshots, and run JavaScript. It does **not** use Puppeteer. Instead, it communicates directly with a Chromium-based browser over the **Chrome DevTools Protocol (CDP)** using raw WebSocket connections.

The browser can run in two fundamental modes:

| Mode | Flag | Description |
|---|---|---|
| **GUI (headed)** | `headless: false` (default) | Launches a visible Chrome window with an OpenClaw-branded profile |
| **Headless** | `headless: true` | Runs Chrome with `--headless=new` — no visible window |

---

## Architecture Layers

```
┌────────────────────────────────────────────────────────────────────┐
│                    CLI / Agent Tool                                │
│  (openclaw browser <command> / browser tool in agent)             │
├────────────────────────────────────────────────────────────────────┤
│               Browser Control Server                              │
│  (src/browser/ — HTTP + WebSocket bridge to CDP)                  │
├───────────────────┬────────────────────────────────────────────────┤
│  Browser Profiles │          Connection Drivers                    │
│  (config.ts —     │  ┌─────────────────┐  ┌────────────────────┐  │
│   named routing   │  │  "openclaw"     │  │  "extension"       │  │
│   configs)        │  │  (launch/attach │  │  (Chrome Extension │  │
│                   │  │   local Chrome) │  │   relay via        │  │
│                   │  │                 │  │   toolbar button)  │  │
│                   │  └─────────────────┘  └────────────────────┘  │
├───────────────────┴────────────────────────────────────────────────┤
│              Chrome DevTools Protocol (CDP)                        │
│  (WebSocket — /json/version, /json/list, page.* domains)          │
├────────────────────────────────────────────────────────────────────┤
│           Chromium-based Browser                                   │
│  (Chrome / Brave / Edge / Chromium / Chrome Canary)               │
└────────────────────────────────────────────────────────────────────┘
```

---

## 1. Browser Executable Resolution

**File:** `src/browser/chrome.executables.ts`

OpenClaw auto-detects the browser executable in this priority order:

1. **Default OS browser** (if it's Chromium-based)
2. **Google Chrome**
3. **Brave Browser**
4. **Microsoft Edge**
5. **Chromium**
6. **Chrome Canary**

This can be overridden via the `browser.executablePath` config:

```json5
{
  browser: {
    executablePath: "/Applications/Brave Browser.app/Contents/MacOS/Brave Browser",
  },
}
```

Platform-specific finder functions exist for **macOS**, **Linux**, and **Windows**.

---

## 2. Browser Profiles

**File:** `src/browser/config.ts`

Profiles are **named browser routing configurations** — not Chrome user profiles. Each profile specifies how to reach a browser instance.

### Built-in Profiles

| Profile | Driver | Purpose |
|---|---|---|
| `openclaw` | `openclaw` | Launches/attaches to a dedicated, isolated Chrome instance with its own user data dir |
| `chrome` | `extension` | Controls existing Chrome tabs via the Chrome Extension relay (no auto-launch) |

### Custom Profiles

Users can create additional profiles with explicit CDP ports or remote URLs:

```json5
{
  browser: {
    profiles: {
      openclaw: { cdpPort: 18800, color: "#FF4500" },
      work: { cdpPort: 18801, color: "#0066CC" },
      remote: { cdpUrl: "http://10.0.0.42:9222", color: "#00AA00" },
    },
  },
}
```

### Profile Resolution

```typescript
type ResolvedBrowserProfile = {
  name: string;        // e.g., "openclaw", "work"
  cdpPort: number;     // The CDP port to connect to
  cdpUrl: string;      // Full CDP URL (http://host:port)
  cdpHost: string;     // Hostname
  cdpIsLoopback: boolean; // true if 127.0.0.1/localhost
  color: string;       // Hex color for visual branding
  driver: "openclaw" | "extension";
};
```

---

## 3. Headless vs GUI Mode

**Files:** `src/browser/chrome.ts`, `src/config/types.browser.ts`

### Config Type

```typescript
type BrowserConfig = {
  headless?: boolean;   // Default: false — launches a visible window
  noSandbox?: boolean;  // Default: false — needed for Linux containers
  attachOnly?: boolean; // Default: false — never launch, only attach
  // ...
};
```

### How the Flag Is Used

When launching Chrome (`launchOpenClawChrome()`), the `headless` flag controls CLI arguments:

```typescript
// src/browser/chrome.ts — line 204
if (resolved.headless) {
  args.push("--headless=new");  // Chrome's "new headless" mode
  args.push("--disable-gpu");
}
if (resolved.noSandbox) {
  args.push("--no-sandbox");
  args.push("--disable-setuid-sandbox");
}
if (process.platform === "linux") {
  args.push("--disable-dev-shm-usage");
}
```

### Environment-Based Decision Matrix

| Environment | `headless` | `noSandbox` | Display | Notes |
|---|---|---|---|---|
| **Desktop (macOS/Windows)** | `false` (default) | `false` | Real GUI window | User sees the browser; can interact alongside the agent |
| **Desktop, headless opt-in** | `true` | `false` | None | For background/daemon use cases |
| **Linux server (no X11)** | `true` (required) | `true` (recommended) | None | No display server available |
| **Docker container** | `true` | `true` | None | Standard container deployment |
| **Docker sandbox (with VNC)** | `false` | `true` | Xvfb + noVNC | Virtual display, viewable in a web browser |
| **Docker sandbox (headless)** | `true` | `true` | None | No VNC, pure headless |

### Key Insight

> **OpenClaw defaults to GUI mode (`headless: false`).** On a headless server without a display, you **must** set `headless: true` or the browser launch will fail. There is no automatic detection — the user must configure this.

---

## 4. Chrome Launch Process

**File:** `src/browser/chrome.ts` — `launchOpenClawChrome()`

The launch sequence is:

1. **Ensure port available** — checks that the CDP port is free
2. **Resolve executable** — finds Chrome/Brave/Edge/Chromium
3. **Create user data dir** — isolated dir at `~/.config/openclaw/browser/<profile>/user-data`
4. **Bootstrap (first run only)** — launches Chrome briefly to create default preference files, then kills it
5. **Decorate profile** — sets custom name and accent color for the OpenClaw profile
6. **Ensure clean exit** — clears any crash-recovery flags
7. **Spawn Chrome** with flags:
   - `--remote-debugging-port=<cdpPort>` — enables CDP
   - `--user-data-dir=<path>` — isolated profile
   - `--no-first-run`, `--no-default-browser-check` — skip setup wizard
   - `--disable-blink-features=AutomationControlled` — stealth, hides `navigator.webdriver`
   - `--headless=new` (if headless)
   - `--no-sandbox` (if configured)
   - `about:blank` — ensures at least one target tab exists
8. **Wait for CDP** — polls `http://127.0.0.1:<port>/json/version` until reachable (up to 15s)

---

## 5. Chrome Extension Relay

**Files:** CLI `openclaw browser extension`, docs at `docs/tools/chrome-extension.md`

The extension relay is a **separate mode** that lets the agent control your *existing* Chrome tabs without launching a new browser:

1. **Install** the unpacked extension: `openclaw browser extension install`
2. **Load** in Chrome via `chrome://extensions` → Developer mode → Load unpacked
3. The extension adds a **toolbar button** — click it to **attach/detach** the current tab
4. Attached tabs become controllable by the agent via CDP-like commands routed through the extension

This is useful when:
- You want the agent to interact with pages where you're already logged in
- You don't want a separate browser instance
- You need to control specific tabs selectively

Use via CLI: `openclaw browser --browser-profile chrome tabs`

---

## 6. Docker Sandbox Browser

**Files:** `src/agents/sandbox/browser.ts`, `scripts/sandbox-browser-entrypoint.sh`

For sandboxed agent sessions, OpenClaw can run a **browser inside a Docker container** — completely isolated from the host.

### Container Architecture

```
┌─────────────────────────────────────────────────┐
│  Docker Container (openclaw-sandbox-browser)     │
│                                                  │
│  ┌──────────────┐  ┌──────────────────────────┐ │
│  │  Xvfb :1     │→ │  Chromium                │ │
│  │  (virtual    │  │  --remote-debugging-port  │ │
│  │   display)   │  │  connected to :1          │ │
│  └──────┬───────┘  └──────────┬───────────────┘ │
│         │                     │                  │
│  ┌──────┴───────┐  ┌─────────┴────────────────┐ │
│  │  x11vnc      │  │  socat (CDP port proxy)  │ │
│  │  (VNC        │  │  0.0.0.0:9222 →          │ │
│  │   server)    │  │  127.0.0.1:<internal>     │ │
│  └──────┬───────┘  └─────────────────────────┘  │
│         │                                        │
│  ┌──────┴───────┐                                │
│  │  websockify  │  ← http://host:6080/vnc.html  │
│  │  (noVNC)     │     (view in web browser)      │
│  └──────────────┘                                │
└─────────────────────────────────────────────────┘
```

### Entrypoint Script

The container runs `scripts/sandbox-browser-entrypoint.sh` which:

1. Starts **Xvfb** virtual framebuffer (`1280x800x24`)
2. Launches **Chromium** with CDP (headless or headed depending on env var)
3. Uses **socat** to proxy the CDP port to `0.0.0.0` for host access
4. If `headless != 1` and `enableNoVnc == 1`:
   - Starts **x11vnc** for VNC access
   - Starts **websockify** for noVNC web access

### Sandbox Browser Config

```json5
{
  agents: {
    defaults: {
      sandbox: {
        browser: {
          enabled: false,        // Must opt-in
          image: "openclaw-sandbox-browser:bookworm-slim",
          cdpPort: 9222,
          vncPort: 5900,
          noVncPort: 6080,
          headless: false,       // false = Xvfb + noVNC (viewable)
          enableNoVnc: true,     // Web-based VNC viewer
          autoStart: true,
          autoStartTimeoutMs: 12000,
        },
      },
    },
  },
}
```

### How the Host Connects

The sandbox browser module (`src/agents/sandbox/browser.ts`):

1. Creates/starts a Docker container with the browser image
2. Maps container ports to random host ports (`-p 127.0.0.1::<port>`)
3. Reads the mapped ports via `docker port`
4. Starts a **bridge server** on the host that proxies agent tool calls to the container's CDP
5. Injects the noVNC URL into the agent's system prompt (so the user can watch)

---

## 7. Remote Browser Control (Node Host Proxy)

**Docs:** `docs/cli/browser.md`, `docs/tools/browser.md`

For a setup where the **Gateway runs on a server** but you want browser control on a **different machine** (e.g., your desktop):

```
┌──────────────┐         WebSocket          ┌──────────────────┐
│   Gateway    │◄──────────────────────────►│  Node Host        │
│   (server)   │   (proxied browser ops)    │  (desktop with    │
│              │                            │   Chrome/Brave)   │
└──────────────┘                            └──────────────────┘
```

1. Run a **node host** on the machine that has the browser: `openclaw node start`
2. The Gateway proxies browser actions to that node over WebSocket
3. Config controls:
   - `gateway.nodes.browser.mode` — auto-routing behavior
   - `gateway.nodes.browser.node` — pin a specific node

This is useful when you want your server-hosted Gateway to control a browser running on a user's PC, without installing Chrome on the server.

---

## 8. Browser Actions & Capabilities

The browser tool exposes these capabilities to the agent:

| Action | CLI Command | Description |
|---|---|---|
| **List tabs** | `openclaw browser tabs` | Show all open tabs |
| **Open URL** | `openclaw browser open <url>` | Open a new tab |
| **Navigate** | `openclaw browser navigate <url>` | Navigate current tab |
| **Click** | `openclaw browser click <ref>` | Click an element by accessibility ref |
| **Type** | `openclaw browser type <ref> "text"` | Type into an input field |
| **Snapshot** | `openclaw browser snapshot` | Get an accessibility tree snapshot (text-based DOM view) |
| **Screenshot** | `openclaw browser screenshot` | Capture a visual screenshot |
| **Focus tab** | `openclaw browser focus <targetId>` | Switch to a specific tab |
| **Close tab** | `openclaw browser close <targetId>` | Close a specific tab |
| **Evaluate JS** | `act:evaluate` | Run arbitrary JavaScript (gated by `evaluateEnabled`) |

### Stealth Features

OpenClaw hides automation fingerprints:
- `--disable-blink-features=AutomationControlled` — hides `navigator.webdriver` from detection scripts

---

## 9. Configuration Reference

### Full `browser` Config Block

```typescript
type BrowserConfig = {
  enabled?: boolean;            // Enable browser control (default: depends on context)
  evaluateEnabled?: boolean;    // Allow JS evaluation via act:evaluate (default: true)
  cdpUrl?: string;              // Base CDP URL for remote browsers
  remoteCdpTimeoutMs?: number;  // Remote CDP HTTP timeout (default: 1500)
  remoteCdpHandshakeTimeoutMs?: number; // WebSocket handshake timeout
  color?: string;               // Accent color for the OpenClaw profile (default: #FF4500)
  executablePath?: string;      // Override browser executable path
  headless?: boolean;           // Run headless (default: false)
  noSandbox?: boolean;          // Pass --no-sandbox (default: false, needed for Linux containers)
  attachOnly?: boolean;         // Never launch, only attach (default: false)
  defaultProfile?: string;      // Default profile name (default: "chrome")
  profiles?: Record<string, BrowserProfileConfig>; // Named profiles
  snapshotDefaults?: {
    mode?: "efficient";         // Default snapshot mode
  };
};
```

### Minimal Server Config

```json5
// For a headless Linux server
{
  browser: {
    enabled: true,
    headless: true,
    noSandbox: true,
  },
}
```

### Desktop Config with Extension Relay

```json5
// Control your existing Chrome + a dedicated OpenClaw instance
{
  browser: {
    enabled: true,
    defaultProfile: "chrome",  // Default to extension relay
    profiles: {
      openclaw: { cdpPort: 18800, color: "#FF4500" },
    },
  },
}
```

---

## 10. Key Design Principles

1. **CDP-native, no Puppeteer** — Direct WebSocket communication with Chrome's DevTools Protocol for minimal dependencies and full control.

2. **GUI by default** — The default experience is a visible, branded browser window. Headless is opt-in for servers/containers.

3. **Profile isolation** — Each OpenClaw browser profile gets its own user data directory, preventing interference with the user's main browser.

4. **Flexible deployment** — Supports local GUI, local headless, Docker sandbox (with/without VNC), remote proxy via node host, and Chrome Extension relay — covering every deployment topology.

5. **Stealth automation** — Hides automation markers (`navigator.webdriver`) to avoid bot detection on websites.

6. **Security-gated JS execution** — `evaluateEnabled` can be set to `false` to prevent the agent from running arbitrary JavaScript on pages.

7. **Multi-profile** — Multiple named profiles allow the agent to operate different browser contexts (e.g., personal vs work) simultaneously.
