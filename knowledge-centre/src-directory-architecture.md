# OpenClaw `src/` Directory Architecture

> **Date:** 2026-02-15
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** Complete breakdown of the `src/` directory structure — what each directory does, how the boot-up cycle works, and when the main PI agent gets invoked.

---

## Overview

The `src/` directory contains **~2,846 files** across **50 subdirectories** and **19 root-level files**. It is a **monolithic TypeScript Node.js application** organized as a CLI tool with a long-running gateway server, multi-channel messaging support, AI agent orchestration, and extensive plugin/extension capabilities.

---

## Boot-Up Cycle (The Complete Startup Flow)

Here is the step-by-step lifecycle when you run `openclaw`:

### Phase 1: Process Entry (`entry.ts`)

```
User runs `openclaw <command>`
        │
        ▼
    entry.ts
```

1. Sets `process.title = "openclaw"`
2. Installs **process warning filters** (suppresses noisy Node.js warnings)
3. **Normalizes environment variables** via `normalizeEnv()`
4. Handles `--no-color` flag
5. **Respawn check**: If experimental warnings aren't suppressed, it **respawns** itself as a child process with `--disable-warning=ExperimentalWarning` to get a clean Node.js environment
6. Parses **CLI profile args** (e.g., `--profile production`)
7. Dynamically imports and calls `runCli()` from `cli/run-main.ts`

### Phase 2: CLI Initialization (`cli/run-main.ts`)

```
    entry.ts
        │
        ▼
    cli/run-main.ts → runCli()
```

1. Loads `.env` files (`loadDotEnv`)
2. Normalizes env vars again
3. Ensures the `openclaw` binary is on `$PATH`
4. **Asserts supported Node.js runtime** version
5. Tries **CLI routing** (fast-path for certain subcommands)
6. Enables **console capture** into structured logs
7. Builds the **Commander.js program** tree (`buildProgram`)
8. Installs global **error handlers** (uncaught exceptions, unhandled rejections)
9. **Registers subcommands** lazily (only the one being invoked)
10. **Registers plugin CLI commands** if applicable
11. Parses argv and executes the matched command

### Phase 3: Gateway Server Start (`gateway/server.impl.ts`)

When `openclaw gateway` (or `openclaw start`) is run, the `startGatewayServer()` function (~750 lines) orchestrates the full server lifecycle:

```
    cli/run-main.ts
        │
        ▼  (if command = "gateway" or "start")
    gateway/server.impl.ts → startGatewayServer()
```

1. **Loads configuration** (`loadConfig`) + validates schema
2. **Loads plugins** from plugin registry
3. Sets up **HTTP server** (Fastify-based) with WebSocket support
4. Registers **OpenAI-compatible API endpoints** (`/v1/chat/completions`)
5. Registers **Open Responses API** endpoints
6. Creates **channel manager** (WhatsApp, Telegram, Discord, etc.)
7. Sets up **config hot-reload** watcher
8. Starts **sidecar services** via `startGatewaySidecars()`:
   - **Browser control server** (CDP-based)
   - **Gmail watcher** (for hooks)
   - **Internal hooks** system
   - **Messaging channels** (WhatsApp, Telegram, Discord, Signal, iMessage, Slack, LINE)
   - **Plugin services**
   - **Memory/RAG backend** (vector embeddings for memory)
   - **Cron scheduler**
   - **BOOT.md execution** (runs BOOT.md instructions on startup)
9. Sets up **heartbeat runner**, **node registry**, and **exec approval manager**
10. Binds to port (default `18789`) and starts listening

---

## Full Boot Flow Diagram

```
User runs `openclaw <command>`
        │
        ▼
    entry.ts (bootstrap, respawn if needed)
        │
        ▼
    cli/run-main.ts (env setup, build Commander program)
        │
        ├── `openclaw start` / `openclaw gateway`
        │       ▼
        │   gateway/server.impl.ts → startGatewayServer()
        │       ├── Load config + plugins
        │       ├── Start HTTP/WS server
        │       ├── Start channels (WhatsApp, Telegram, Discord, etc.)
        │       ├── Start browser control server
        │       ├── Start cron scheduler
        │       ├── Start memory/RAG backend
        │       ├── Start hooks system + Gmail watcher
        │       ├── Run BOOT.md if present
        │       └── Listen on port (default 18789)
        │
        ├── `openclaw doctor` → commands/doctor.ts
        ├── `openclaw config` → cli/config-cli.ts
        ├── `openclaw status` → commands/status.command.ts
        ├── `openclaw models` → cli/models-cli.ts
        └── ... (other subcommands)
```

---

## PI Agent Invocation (On-Demand, Not at Boot)

The PI (Personal Intelligence) agent **does not start as a long-running process** during the gateway boot cycle. It is **invoked per-message** — every time a message arrives, a fresh `runEmbeddedPiAgent()` call is made.

### Invocation Chain

```
Message arrives (via WhatsApp/Telegram/Discord/Web UI/API)
        │
        ▼
gateway/server-methods/agent.ts  →  agentHandlers.agent()
    (WebSocket "agent" method handler)
        │
        ▼
commands/agent.ts  →  agentCommand()
    (validates, resolves session, model, thinking level, etc.)
        │
        ▼
agents/model-fallback.ts  →  runWithModelFallback()
    (wraps the run with retry logic if the primary model fails)
        │
        ▼
agents/pi-embedded-runner/run.ts  →  runEmbeddedPiAgent()    ← 🧠 THE PI AGENT
    (the actual LLM call — builds system prompt, loads session
     history, streams the response, handles tool calls, manages
     auth profiles, compaction, etc.)
```

### Where Exactly in `agentCommand()` (line 415 of `commands/agent.ts`)

```typescript
return runEmbeddedPiAgent({
    sessionId,
    sessionKey,
    agentId: sessionAgentId,
    messageChannel,
    sessionFile,
    workspaceDir,
    config: cfg,
    skillsSnapshot,
    prompt: body,
    images: opts.images,
    provider: providerOverride,
    model: modelOverride,
    thinkLevel: resolvedThinkLevel,
    timeoutMs,
    runId,
    // ... many more params
});
```

### The Three Entry Points That Trigger the PI Agent

| Entry Point | File | How |
|---|---|---|
| **WebSocket `agent` method** | `gateway/server-methods/agent.ts` (line 397) | Primary path — the control UI, mobile apps, and WebSocket clients send an `agent` message → `agentCommand()` → `runEmbeddedPiAgent()` |
| **OpenAI-compatible HTTP API** | `gateway/openai-http.ts` (line 230) | Using the `/v1/chat/completions` endpoint → `agentCommand()` → `runEmbeddedPiAgent()` |
| **BOOT.md at startup** | `gateway/boot.ts` (line 89) | The **only** automatic invocation — if a `BOOT.md` file exists in the workspace, `runBootOnce()` calls `agentCommand()` with BOOT.md content as the message |

### What `runEmbeddedPiAgent()` Actually Does (~950 lines)

This function in `agents/pi-embedded-runner/run.ts` is the real "brain":

1. **Resolves auth** — picks API key, rotates auth profiles
2. **Loads session history** — reads the session transcript file
3. **Builds system prompt** — via `agents/system-prompt.ts` (identity, tools, skills, context)
4. **Assembles tools** — bash exec, file read/write, browser control, memory search, messaging, etc.
5. **Makes the LLM API call** — streams to the configured provider (Anthropic, OpenAI, Google, etc.)
6. **Handles tool calls** — executes tools the LLM requests, feeds results back in an agentic loop
7. **Manages compaction** — if the context window overflows, it compacts the history and retries
8. **Handles failover** — if auth fails or billing errors occur, it rotates to alternative auth profiles
9. **Persists transcript** — saves the conversation to the session file for future context

### Key Insight

> **The PI agent is a stateless, per-request function call, not a running process.** It gets invoked via `runEmbeddedPiAgent()` every time a message needs a response — whether that message comes from the WebSocket gateway, the OpenAI-compatible API, or the one-time BOOT.md execution at startup.

---

## Directory-by-Directory Breakdown

### Core AI / Agent System

| Directory | Files | Purpose |
|-----------|-------|---------|
| `agents/` | ~494 | **The brain of OpenClaw.** AI agent orchestration including: model selection & fallback, system prompt building, session management, tool definitions (bash, file read/write, browser), embedded PI runner, auth profiles, compaction, sandbox management, skills system, subagent spawning, workspace management |
| `commands/` | ~243 | **CLI command implementations.** Each `openclaw` subcommand lives here: `configure`, `doctor`, `status`, `health`, `onboard`, `auth-choice`, `sessions`, `models`, `agents`, `sandbox`, etc. |
| `auto-reply/` | ~219 | Auto-reply system — templating engine, reply configuration, message routing rules |

### Messaging Channels

| Directory | Files | Purpose |
|-----------|-------|---------|
| `channels/` | ~105 | Channel abstraction layer — common registry, config, typing indicators, ack reactions, command gating, mention handling |
| `gateway/` | ~215 | **The WebSocket/HTTP gateway server.** Handles incoming messages from all channels, routes to agents, manages sessions, chat history, auth, hooks, cron, node subscriptions, broadcast |
| `discord/` | ~73 | Discord bot integration |
| `telegram/` | ~93 | Telegram bot integration |
| `slack/` | ~65 | Slack bot integration |
| `signal/` | ~27 | Signal messenger integration |
| `whatsapp/` | ~2 | WhatsApp integration (thin, most logic in `channels/`) |
| `imessage/` | ~18 | Apple iMessage integration |
| `line/` | ~40 | LINE messenger integration |
| `web/` | ~81 | Web channel / control UI |

### Browser Control

| Directory | Files | Purpose |
|-----------|-------|---------|
| `browser/` | ~95 | **Chrome/browser automation.** CDP (Chrome DevTools Protocol) client, Playwright-based sessions, extension relay, browser profiles, screenshots, action tools (click, type, navigate), server context management |

### Infrastructure & Plumbing

| Directory | Files | Purpose |
|-----------|-------|---------|
| `infra/` | ~205 | **Core infrastructure.** Env management, dotenv loading, port management, heartbeat system, update checker, exec approvals (sandbox safety), SSH tunnels, Tailscale integration, Bonjour/mDNS discovery, file locking, restart sentinels, session cost tracking, provider usage |
| `config/` | ~157 | **Configuration system.** YAML schema (Zod-based), config loading/validation, sessions, legacy migrations, env substitution, includes system, type definitions for every channel/feature |
| `cli/` | ~191 | **CLI framework.** Commander.js program builder, all subcommand registrations, profile management, ports, progress indicators, TUI controls |
| `daemon/` | ~30 | **Background daemon.** launchd (macOS), systemd (Linux), schtasks (Windows) — manages openclaw as a system service |
| `process/` | ~11 | Child process management, exec utilities |
| `logging/` | ~18 | Structured logging with Pino, subsystem loggers |

### Extensions & Plugins

| Directory | Files | Purpose |
|-----------|-------|---------|
| `plugins/` | ~46 | Plugin system — discovery, loading, manifest parsing, registry, wired hooks, tool slots, install/uninstall |
| `hooks/` | ~37 | Hook system — Gmail hooks, internal hooks, bundled hooks, loader, frontmatter parsing |

### Memory & Data

| Directory | Files | Purpose |
|-----------|-------|---------|
| `memory/` | ~52 | **RAG/vector memory.** Embeddings (OpenAI, Gemini, Voyage), SQLite-vec, batch processing, memory manager, search, sync operations |
| `sessions/` | ~8 | Session storage and key resolution |

### UI & Terminal

| Directory | Files | Purpose |
|-----------|-------|---------|
| `tui/` | ~39 | Terminal UI — Ink-based interactive interface |
| `terminal/` | ~13 | Terminal themes, progress lines, state restoration |
| `canvas-host/` | ~5 | Canvas host server for visual output |

### Networking & Connectivity

| Directory | Files | Purpose |
|-----------|-------|---------|
| `pairing/` | ~5 | Device pairing protocol |
| `node-host/` | ~6 | Remote node host for distributed control |
| `routing/` | ~5 | Message routing engine |
| `security/` | ~20 | Auth, encryption, security checks |

### Media & Content

| Directory | Files | Purpose |
|-----------|-------|---------|
| `media/` | ~22 | Media handling — audio, video, image processing |
| `media-understanding/` | ~40 | Vision/audio AI — image analysis, transcription |
| `tts/` | ~4 | Text-to-speech system |
| `link-understanding/` | ~7 | URL/link content extraction |
| `markdown/` | ~10 | Markdown parsing and rendering |

### Utilities & Shared

| Directory | Files | Purpose |
|-----------|-------|---------|
| `utils/` | ~18 | General utility functions |
| `types/` | ~9 | Shared TypeScript type definitions |
| `shared/` | ~2 | Cross-module shared code |
| `providers/` | ~8 | AI provider abstractions |
| `cron/` | ~48 | Cron job scheduling and execution |
| `wizard/` | ~12 | Setup wizard / interactive onboarding |
| `test-helpers/` | ~2 | Test utilities |
| `test-utils/` | ~3 | Test utilities |

---

## Root-Level Files in `src/`

| File | Purpose |
|------|---------|
| `entry.ts` | **True entry point** — process bootstrapping, respawn logic |
| `index.ts` | **Secondary entry point** — exports public API, runs CLI when executed directly |
| `runtime.ts` | Runtime environment abstraction (log, error, exit) |
| `globals.ts` | Global state (verbose mode, yes mode, theme shortcuts) |
| `logger.ts` / `logging.ts` | Console capture and logging setup |
| `utils.ts` | Common utilities (phone number normalization, channel assertions) |
| `version.ts` | Version detection from package.json |
| `channel-web.ts` | Web channel monitoring |
| `polls.ts` | Polling mechanism |
| `extensionAPI.ts` | Extension API surface |

---

## Architecture Summary

The architecture is a **CLI-first, agent-powered messaging gateway**:

1. **Users configure** via YAML config files
2. **The gateway server** stays running (as a daemon or foreground process)
3. **It listens** across multiple messaging channels (WhatsApp, Telegram, Discord, Slack, Signal, iMessage, LINE, Web UI)
4. **Incoming messages** are routed through `agentCommand()` → `runEmbeddedPiAgent()`
5. **The PI agent** builds a system prompt, loads session history, calls the LLM (Anthropic/OpenAI/Google/etc.), executes tool calls in an agentic loop, and produces a response
6. **Responses are delivered** back through the same channel the message came from
7. **The browser control** and **memory** subsystems give the AI agent the ability to browse the web and maintain long-term memory across conversations
