# OpenClaw Message Gateway Architecture

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** Full analysis of the multi-channel messaging gateway — plugin system, inbound/outbound flows, and per-channel implementations.

---

## Overview

The OpenClaw project has a **plugin-based, multi-channel messaging gateway** that abstracts communication across many messaging platforms. The architecture is layered and modular, with a clear separation between the **gateway server**, **channel plugin system**, **inbound message handling**, and **outbound delivery**.

---

## Architecture Layers

```
┌────────────────────────────────────────────────────────────────┐
│                      Gateway Server                            │
│  (src/gateway/server*.ts — WebSocket + HTTP API)               │
├────────────────────────────────────────────────────────────────┤
│                  Channel Manager                               │
│  (src/gateway/server-channels.ts — lifecycle mgmt)             │
├────────────────────────────────────────────────────────────────┤
│                  Plugin Registry                               │
│  (src/plugins/ — discovers & loads channel plugins)            │
├────────────────┬───────────────────────────────────────────────┤
│  Channel Docks │           Channel Plugins                     │
│ (src/channels/ │  (extensions/<channel>/index.ts)              │
│  dock.ts —     │  Each implements ChannelPlugin interface      │
│  lightweight)  │  registered via api.registerChannel()         │
├────────────────┴───────────────────────────────────────────────┤
│              Channel Implementations                           │
│  src/telegram/  src/discord/  src/slack/  src/signal/          │
│  src/whatsapp/  src/imessage/ src/line/   src/web/ (WhatsApp)  │
├────────────────────────────────────────────────────────────────┤
│          Auto-Reply Engine (Inbound → AI → Outbound)           │
│  (src/auto-reply/ — dispatch, envelope, reply, commands)       │
└────────────────────────────────────────────────────────────────┘
```

---

## 1. Channel Registry

**File:** `src/channels/registry.ts`

The channel registry defines all supported core messaging channels with their order and metadata:

```typescript
export const CHAT_CHANNEL_ORDER = [
  "telegram",    // Telegram (Bot API)
  "whatsapp",    // WhatsApp (QR link / WhatsApp Web)
  "discord",     // Discord (Bot API)
  "irc",         // IRC (Server + Nick)
  "googlechat",  // Google Chat (Chat API)
  "slack",       // Slack (Socket Mode)
  "signal",      // Signal (signal-cli)
  "imessage",    // iMessage (imsg)
] as const;
```

Each channel has metadata including `label`, `selectionLabel`, `docsPath`, `blurb`, and `systemImage`. There are also **aliases** (e.g., `"imsg" → "imessage"`, `"gchat" → "googlechat"`).

### Key Functions

| Function | Purpose |
|---|---|
| `listChatChannels()` | Returns all channel metadata in order |
| `normalizeChatChannelId(raw)` | Resolves aliases and validates channel IDs |
| `normalizeAnyChannelId(raw)` | Also checks the plugin registry for extension channels |
| `getChatChannelMeta(id)` | Returns metadata for a specific channel |

---

## 2. Channel Plugin System (`ChannelPlugin` Interface)

**Files:** `src/channels/plugins/types.plugin.ts`, `types.core.ts`, `types.adapters.ts`

Each messaging platform implements the **`ChannelPlugin`** interface, which is a comprehensive contract with these key adapters:

| Adapter | Purpose |
|---|---|
| `config` | Account management — list accounts, resolve accounts, enable/disable, describe |
| `gateway` | **Lifecycle** — `startAccount()`, `stopAccount()`, QR login, logout |
| `outbound` | **Sending messages** — `sendText()`, `sendMedia()`, `sendPoll()`, chunking |
| `groups` | Group policies — require mention, tool policies |
| `mentions` | Strip self-mention patterns from messages |
| `threading` | Reply-to-mode, thread context building |
| `commands` | Native command support (e.g., Telegram's `/commands`) |
| `security` | DM policy, warning collection |
| `pairing` | User approval/pairing flows |
| `setup` | CLI onboarding wizard hooks |
| `status` | Probing, auditing, snapshot building |
| `actions` | Channel-specific message actions (send, edit, react, etc.) |
| `directory` | List peers, groups, group members |
| `heartbeat` | Readiness checks, heartbeat recipient resolution |
| `messaging` | Target normalization and display formatting |
| `agentPrompt` | Channel-specific agent prompt hints |
| `agentTools` | Channel-owned agent tools (e.g., login flows) |

### ChannelPlugin Type Signature (Simplified)

```typescript
type ChannelPlugin = {
  id: ChannelId;
  meta: ChannelMeta;
  capabilities: ChannelCapabilities;
  config: ChannelConfigAdapter;
  gateway?: ChannelGatewayAdapter;
  outbound?: ChannelOutboundAdapter;
  groups?: ChannelGroupAdapter;
  mentions?: ChannelMentionAdapter;
  threading?: ChannelThreadingAdapter;
  commands?: ChannelCommandAdapter;
  security?: ChannelSecurityAdapter;
  pairing?: ChannelPairingAdapter;
  setup?: ChannelSetupAdapter;
  status?: ChannelStatusAdapter;
  actions?: ChannelMessageActionAdapter;
  directory?: ChannelDirectoryAdapter;
  heartbeat?: ChannelHeartbeatAdapter;
  // ... and more
};
```

### Channel Capabilities

```typescript
type ChannelCapabilities = {
  chatTypes: Array<"direct" | "group" | "channel" | "thread">;
  polls?: boolean;
  reactions?: boolean;
  edit?: boolean;
  unsend?: boolean;
  reply?: boolean;
  effects?: boolean;
  groupManagement?: boolean;
  threads?: boolean;
  media?: boolean;
  nativeCommands?: boolean;
  blockStreaming?: boolean;
};
```

---

## 3. Channel Docks (Lightweight Metadata Layer)

**File:** `src/channels/dock.ts`

**Docks** are the **lightweight, import-safe** metadata layer. While plugins are "heavy" (they pull in monitors, web login, bots, etc.), docks only contain:

- **Capabilities** — what chat types are supported, polls, reactions, media, native commands, block streaming
- **Outbound config** — text chunk limits
- **AllowFrom resolution** — who is permitted to send messages
- **Group policies** — mention requirements, tool policies
- **Threading** — reply-to-mode configuration, thread context building
- **Mention stripping** — regex patterns to remove self-mentions

### Design Principle

> *"Shared code paths (reply flow, command auth, sandbox explain) should depend on `src/channels/dock.ts` instead, and only call `getChannelPlugin()` at execution boundaries."*

This separation prevents heavy channel imports from being pulled into shared code paths, keeping the dependency tree lean.

### Per-Channel Dock Summary

| Channel | Chat Types | Special Capabilities | Chunk Limit |
|---|---|---|---|
| Telegram | direct, group, channel, thread | native commands, block streaming | 4000 |
| WhatsApp | direct, group | polls, reactions, media | 4000 |
| Discord | direct, channel, thread | polls, reactions, media, native commands, threads | 2000 |
| IRC | direct, group | media, block streaming | 350 |
| Google Chat | direct, group, thread | reactions, media, threads, block streaming | 4000 |
| Slack | direct, channel, thread | reactions, media, native commands, threads | 4000 |
| Signal | direct, group | reactions, media | 4000 |
| iMessage | direct, group | reactions, media | 4000 |

---

## 4. Extension Registration

**Location:** `extensions/<channel>/index.ts`

Each channel is packaged as a **separate extension** that registers via the plugin SDK:

```typescript
// extensions/telegram/index.ts
import type { ChannelPlugin, OpenClawPluginApi } from "openclaw/plugin-sdk";
import { telegramPlugin } from "./src/channel.js";
import { setTelegramRuntime } from "./src/runtime.js";

const plugin = {
  id: "telegram",
  name: "Telegram",
  description: "Telegram channel plugin",
  configSchema: emptyPluginConfigSchema(),
  register(api: OpenClawPluginApi) {
    setTelegramRuntime(api.runtime);
    api.registerChannel({ plugin: telegramPlugin as ChannelPlugin });
  },
};

export default plugin;
```

### All Registered Channel Extensions

| Extension | Directory | Protocol / Method |
|---|---|---|
| **Telegram** | `extensions/telegram/` | Telegram Bot API (polling/webhook) |
| **WhatsApp** | `extensions/whatsapp/` | WhatsApp Web (QR link, gateway-mediated) |
| **Discord** | `extensions/discord/` | Discord Bot API |
| **Slack** | `extensions/slack/` | Slack Socket Mode |
| **Signal** | `extensions/signal/` | signal-cli REST API (linked device) |
| **iMessage** | `extensions/imessage/` | macOS native (imsg) |
| **IRC** | `extensions/irc/` | IRC server connection |
| **Google Chat** | `extensions/googlechat/` | Google Chat API (HTTP webhook) |
| **LINE** | `extensions/line/` | LINE Messaging API (webhook) |
| **Matrix** | `extensions/matrix/` | Matrix protocol |
| **Mattermost** | `extensions/mattermost/` | Mattermost API |
| **MS Teams** | `extensions/msteams/` | Microsoft Teams |
| **Twitch** | `extensions/twitch/` | Twitch chat |
| **Nostr** | `extensions/nostr/` | Nostr protocol |
| **BlueBubbles** | `extensions/bluebubbles/` | BlueBubbles (alt. iMessage backend) |
| **Tlon** | `extensions/tlon/` | Tlon/Urbit |
| **Feishu** | `extensions/feishu/` | Feishu/Lark API |
| **Nextcloud Talk** | `extensions/nextcloud-talk/` | Nextcloud Talk |
| **Zalo** | `extensions/zalo/` | Zalo messaging (OA) |
| **ZaloUser** | `extensions/zalouser/` | Zalo messaging (User) |

---

## 5. Gateway Server & Channel Manager

**File:** `src/gateway/server-channels.ts`

The **Channel Manager** is the runtime lifecycle orchestrator. It is created via `createChannelManager()` and exposes:

### Channel Manager API

```typescript
type ChannelManager = {
  getRuntimeSnapshot: () => ChannelRuntimeSnapshot;
  startChannels: () => Promise<void>;
  startChannel: (channel: ChannelId, accountId?: string) => Promise<void>;
  stopChannel: (channel: ChannelId, accountId?: string) => Promise<void>;
  markChannelLoggedOut: (channelId, cleared, accountId?) => void;
};
```

### Lifecycle Flow

#### `startChannels()`

Iterates all registered channel plugins and calls `startChannel()` for each.

#### `startChannel(channelId, accountId?)`

For each account:

1. Resolves the account config via `plugin.config.resolveAccount(cfg, id)`
2. Checks if enabled — `plugin.config.isEnabled(account, cfg)`
3. Checks if configured — `plugin.config.isConfigured(account, cfg)`
4. Creates an `AbortController` for lifecycle management
5. Sets runtime state to `running: true`
6. Calls `plugin.gateway.startAccount()` with a `ChannelGatewayContext`:
   ```typescript
   {
     cfg,             // Current config
     accountId,       // Account identifier
     account,         // Resolved account object
     runtime,         // Runtime environment
     abortSignal,     // For graceful shutdown
     log,             // Subsystem logger
     getStatus(),     // Read current runtime state
     setStatus(next), // Update runtime state
   }
   ```
7. Tracks the running task and handles errors/cleanup

#### `stopChannel(channelId, accountId?)`

1. Aborts the `AbortController`
2. Calls `plugin.gateway.stopAccount()` if available
3. Awaits task completion
4. Cleans up state

### Runtime Snapshot

The `ChannelRuntimeSnapshot` tracks per-channel, per-account status:

```typescript
type ChannelRuntimeSnapshot = {
  channels: Partial<Record<ChannelId, ChannelAccountSnapshot>>;
  channelAccounts: Partial<Record<ChannelId, Record<string, ChannelAccountSnapshot>>>;
};
```

Each `ChannelAccountSnapshot` includes:
- `accountId`, `name`, `enabled`, `configured`
- `running`, `connected`, `reconnectAttempts`
- `lastConnectedAt`, `lastDisconnect`, `lastMessageAt`, `lastError`
- `lastStartAt`, `lastStopAt`, `lastInboundAt`, `lastOutboundAt`
- `tokenSource`, `probe`, `audit`, etc.

---

## 6. Inbound Message Flow

When a message arrives from any platform:

```
Platform SDK (Grammy / discord.js / Baileys / etc.)
    ↓
Channel Monitor (src/<channel>/monitor.ts)
    ↓ Normalizes to MsgContext
Auto-Reply Engine (src/auto-reply/)
    ↓ envelope.ts → Formats "[Channel From timestamp] sender: body"
    ↓ dispatch.ts → dispatchInboundMessage()
    ↓ reply/ → Resolves agent, runs AI, gets response
    ↓
Outbound Delivery
```

### MsgContext (Normalized Message)

The `MsgContext` is a normalized message context used across all channels:

- `Channel` — the channel ID (e.g., "telegram", "discord")
- `ChatType` — "direct", "group", "channel", or "thread"
- `From` — sender identifier (channel-specific format)
- `To` — recipient/self identifier
- `Body` — message text content
- `SenderName`, `SenderUsername`, `SenderId` — sender identity fields
- `GroupSubject` — group/channel name
- `Provider`, `Surface` — platform identifiers
- `ReplyToId`, `MessageThreadId` — threading context

### Envelope Formatting

Inbound messages are wrapped in a standard envelope format for the AI agent:

```
[Channel From timestamp] sender: body
```

Example:
```
[Telegram Alice Wed 2026-02-14 14:30:00 UTC] Hello, how are you?
[Discord Guild #general] Bob: Can you help me?
```

### Dispatch Pipeline

```typescript
dispatchInboundMessage({
  ctx: MsgContext,           // Normalized message
  cfg: OpenClawConfig,       // Current config
  dispatcher: ReplyDispatcher // Handles outbound delivery
})
```

1. `finalizeInboundContext(ctx)` — validates and normalizes the context
2. `dispatchReplyFromConfig()` — routes through the reply system
3. Reply system resolves the agent, runs AI, produces response
4. `ReplyDispatcher` delivers the response back to the originating channel

---

## 7. Outbound Delivery

**Location:** `src/channels/plugins/outbound/<channel>.ts`

Each channel has an outbound adapter implementing `ChannelOutboundAdapter`:

```typescript
type ChannelOutboundAdapter = {
  deliveryMode: "direct" | "gateway" | "hybrid";
  chunker?: (text: string, limit: number) => string[];
  chunkerMode?: "text" | "markdown";
  textChunkLimit?: number;
  pollMaxOptions?: number;
  resolveTarget?: (params) => { ok: true; to: string } | { ok: false; error: Error };
  sendText?: (ctx) => Promise<OutboundDeliveryResult>;
  sendMedia?: (ctx) => Promise<OutboundDeliveryResult>;
  sendPoll?: (ctx) => Promise<ChannelPollResult>;
  sendPayload?: (ctx) => Promise<OutboundDeliveryResult>;
};
```

### Delivery Modes

| Mode | Description | Used By |
|---|---|---|
| `direct` | Plugin sends directly via the platform's API | Telegram, Discord, Slack, Signal, iMessage, IRC, Google Chat |
| `gateway` | Messages routed through the OpenClaw gateway server | WhatsApp (via WhatsApp Web) |
| `hybrid` | Can use either depending on context | — |

### Outbound Adapter Examples

#### Telegram (`src/channels/plugins/outbound/telegram.ts`)
```typescript
export const telegramOutbound: ChannelOutboundAdapter = {
  deliveryMode: "direct",
  chunker: markdownToTelegramHtmlChunks,  // Converts markdown → Telegram HTML
  chunkerMode: "markdown",
  textChunkLimit: 4000,
  sendText: async ({ to, text, accountId, deps, replyToId, threadId }) => {
    const result = await send(to, text, {
      textMode: "html",
      messageThreadId,
      replyToMessageId,
      accountId,
    });
    return { channel: "telegram", ...result };
  },
  // Also: sendMedia, sendPayload (with button support)
};
```

#### WhatsApp (`src/channels/plugins/outbound/whatsapp.ts`)
```typescript
export const whatsappOutbound: ChannelOutboundAdapter = {
  deliveryMode: "gateway",  // Goes through gateway
  chunker: chunkText,
  chunkerMode: "text",
  textChunkLimit: 4000,
  pollMaxOptions: 12,
  resolveTarget: ({ to, allowFrom, mode }) => {
    // Normalizes E.164 phone numbers and group JIDs
    const normalizedTo = normalizeWhatsAppTarget(trimmed);
    // Validates against allowFrom list
    ...
  },
  sendText: async ({ to, text, accountId, deps }) => {
    const send = deps?.sendWhatsApp ?? (await import("...")).sendMessageWhatsApp;
    return { channel: "whatsapp", ...result };
  },
  // Also: sendMedia, sendPoll
};
```

### Outbound Loading

The outbound adapter is loaded lazily to keep imports lightweight:

```typescript
// src/channels/plugins/outbound/load.ts
export async function loadChannelOutboundAdapter(
  id: ChannelId,
): Promise<ChannelOutboundAdapter | undefined> {
  const registry = getActivePluginRegistry();
  const pluginEntry = registry?.channels.find((entry) => entry.plugin.id === id);
  return pluginEntry?.plugin.outbound;
}
```

---

## 8. Per-Channel Implementation Details

### Telegram (`src/telegram/` — ~90 files)

The most mature and feature-rich implementation.

- **Bot Framework:** Grammy
- **Connection:** Bot API polling or webhook
- **Key Files:**
  - `bot.ts` / `bot-handlers.ts` (33KB) — Core bot lifecycle and message handling
  - `bot-message-context.ts` (27KB) — Message normalization and context building
  - `send.ts` (32KB) — Outbound message sending with all media types
  - `format.ts` — Markdown → Telegram HTML conversion
  - `bot-native-commands.ts` (24KB) — `/command` handling
- **Features:** Native `/commands`, inline buttons, model buttons, sticker caching, voice messages, video notes, group migration, draft streaming, topic/thread support, webhook setup, network error handling, proxy support

### Discord (`src/discord/` — ~42 files)

Very well supported with rich Discord features.

- **Bot Framework:** discord.js
- **Connection:** Discord Bot API (Gateway WebSocket)
- **Key Files:**
  - `monitor/` — Event handler and message monitoring
  - `send.outbound.ts` (11KB) — Main outbound logic
  - `send.shared.ts` (13KB) — Shared send utilities
  - `resolve-channels.ts` / `resolve-users.ts` — Discord entity resolution
- **Features:** Guild/channel resolution, user resolution, threads, reactions, polls, PluralKit integration, permissions management, voice messages, emoji/sticker support, block streaming coalesce

### Slack (`src/slack/` — ~34 files)

Fully featured Slack integration.

- **Connection:** Slack Socket Mode (not HTTP webhooks)
- **Key Files:**
  - `monitor/` — Event monitoring
  - `send.ts` — Message sending
  - `resolve-channels.ts` / `resolve-users.ts` — Slack entity resolution
  - `threading-tool-context.ts` — Thread context for tool calls
- **Features:** Channel migration, threading with `thread_ts`, Flex templates, rich menus, markdown→Slack formatting, channel/user resolution, reply-to-mode per chat type

### Signal (`src/signal/` — ~22 files)

Solid implementation via signal-cli.

- **Connection:** signal-cli REST API (linked device)
- **Key Files:**
  - `monitor.ts` (12KB) — Message monitoring with SSE
  - `client.ts` (7KB) — signal-cli REST client
  - `send.ts` (8KB) — Message sending
  - `daemon.ts` — signal-cli process management
  - `send-reactions.ts` — Reaction support with level system
- **Features:** SSE reconnection, reactions (with reaction level system), identity management, daemon management, UUID-based sender matching

### iMessage (`src/imessage/` — ~18 files)

Work in progress, macOS-only.

- **Connection:** macOS native integration
- **Key Files:**
  - `accounts.ts` — Account configuration
  - `targets.ts` (7KB) — Handle/target normalization
  - `client.ts` (7KB) — iMessage client
- **Features:** Handle normalization (phone/email/service prefixes), target resolution, DM/group, reactions, media
- **Note:** Also has a **BlueBubbles** extension (`extensions/bluebubbles/`) as an alternative iMessage backend with 30 files

### WhatsApp (`src/whatsapp/` + `src/web/`)

Uses WhatsApp Web protocol.

- **Connection:** WhatsApp Web (Baileys/WA-JS under the hood)
- **Key Files:**
  - `src/whatsapp/normalize.ts` — E.164 phone number and group JID normalization
  - `src/web/accounts.ts` — WhatsApp account resolution
  - `src/web/outbound.ts` — Message sending functions
- **Delivery Mode:** `gateway` — messages flow through the OpenClaw gateway server
- **Features:** Polls (up to 12 options), reactions, media, heartbeat, group JIDs, QR code login, E.164 normalization

### LINE (`src/line/` — ~36 files)

Comprehensive LINE integration.

- **Connection:** LINE Messaging API with webhook
- **Key Files:**
  - `bot-handlers.ts` (11KB) — Webhook event handling
  - `bot-message-context.ts` (13KB) — Message normalization
  - `send.ts` (15KB) — Message sending
  - `flex-templates.ts` / `flex-templates/` — Rich card templates
  - `rich-menu.ts` (11KB) — Rich menu management
  - `template-messages.ts` (11KB) — Template message support
  - `markdown-to-line.ts` (12KB) — Markdown → LINE formatting
- **Features:** Flex templates (rich cards), rich menus, template messages, signature verification, markdown conversion

### IRC (`extensions/irc/` — 25 files)

Classic IRC network support.

- **Connection:** IRC server connection
- **Chunk Limit:** 350 characters (very small due to IRC message limits)
- **Features:** DM/channel routing, pairing controls, per-channel tool policies, block streaming with coalesce

### Google Chat (`extensions/googlechat/` — 18 files)

Google Workspace Chat integration.

- **Connection:** Chat API with HTTP webhook
- **Features:** Threads, reactions, media, block streaming, per-space configuration

### Additional Extensions

| Extension | Files | Notes |
|---|---|---|
| **Matrix** | 71 files | Full Matrix protocol support |
| **MS Teams** | 64 files | Microsoft Teams integration |
| **Feishu** | 47 files | Feishu/Lark (Chinese enterprise) |
| **Twitch** | 35 files | Twitch chat integration |
| **Nostr** | 27 files | Decentralized Nostr protocol |
| **Mattermost** | 24 files | Mattermost API |
| **Tlon** | 23 files | Tlon/Urbit integration |
| **Zalo** | 21 files | Vietnamese messaging (OA) |
| **ZaloUser** | 19 files | Vietnamese messaging (User) |
| **Nextcloud Talk** | 19 files | Nextcloud Talk |
| **BlueBubbles** | 30 files | Alternative iMessage backend |

---

## 9. Plugin Discovery & Catalog

**File:** `src/channels/plugins/catalog.ts`

The system supports **external plugin discovery** beyond the bundled extensions:

1. **Workspace discovery** — scans workspace `node_modules` for packages with OpenClaw manifests
2. **Config-based discovery** — reads from config-specified plugin paths
3. **Global plugins** — installed globally
4. **External catalog files** — JSON catalog files at:
   - `~/.config/openclaw/mpm/plugins.json`
   - `~/.config/openclaw/mpm/catalog.json`
   - `~/.config/openclaw/plugins/catalog.json`

Each discovered plugin must have a `channel` entry in its package manifest with `id`, `label`, `selectionLabel`, `docsPath`, etc.

---

## 10. Key Design Principles

1. **Plugin-based architecture** — Every channel is a plugin conforming to `ChannelPlugin`. New channels can be added without modifying core code.

2. **Lightweight docks vs. heavy plugins** — Shared code uses docks (metadata-only); full plugin imports only happen at execution boundaries.

3. **Multi-account support** — Each channel supports multiple accounts (e.g., multiple Telegram bots, multiple Slack workspaces).

4. **Consistent `MsgContext`** — All inbound messages are normalized to a common format before hitting the AI/auto-reply system.

5. **Configurable security** — Per-channel `allowFrom` lists, DM policies, group mention requirements, and tool policies.

6. **Graceful lifecycle management** — AbortControllers for clean shutdown, error tracking, runtime state snapshots.

7. **Extensibility** — Third-party channels can be installed via npm or local paths without forking the core.
