# OpenClaw Extensions Catalog

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** Complete catalog of all 37 extensions in `extensions/` — what each does, what type it is, how it integrates, and what libraries/APIs it uses.

---

## Overview

OpenClaw uses a **plugin-based extension system** where each extension registers itself via the Plugin SDK (`openclaw/plugin-sdk`). Extensions live in `extensions/<name>/index.ts` and register capabilities through the `OpenClawPluginApi`:

- **Channel plugins** — `api.registerChannel()` — messaging platform integrations
- **Auth plugins** — `api.registerProvider()` — OAuth/token flows for model providers
- **Tool plugins** — `api.registerTool()` — agent-callable tools and commands
- **Service plugins** — `api.registerService()` — background services (telemetry, etc.)
- **Event hooks** — `api.on()` — react to gateway events (messages, lifecycle, etc.)

All 37 extensions break down as:

| Type | Count | Extensions |
|---|---|---|
| Channel Plugins | 22 | bluebubbles, discord, feishu, googlechat, imessage, irc, line, matrix, mattermost, msteams, nextcloud-talk, nostr, signal, slack, telegram, tlon, twitch, voice-call, whatsapp, zalo, zalouser, open-prose (skill) |
| Auth Plugins | 4 | google-antigravity-auth, google-gemini-cli-auth, minimax-portal-auth, qwen-portal-auth |
| Tool Plugins | 4 | llm-task, lobster, talk-voice, voice-call |
| Memory Plugins | 2 | memory-core, memory-lancedb |
| Service Plugins | 1 | diagnostics-otel |
| Control Plugins | 2 | device-pair, phone-control |
| Event Hook Plugins | 1 | thread-ownership |
| Model Providers | 1 | copilot-proxy |

---

## 1. Channel Plugins — Messaging Platforms

These are the core of OpenClaw — each connects the gateway to a messaging platform so users can chat with their AI agent from anywhere.

### 1.1 WhatsApp

| | |
|---|---|
| **Directory** | `extensions/whatsapp/` |
| **Library** | `@whiskeysockets/baileys` v7.0.0-rc.9 |
| **Protocol** | WhatsApp Web (reverse-engineered WebSocket) |
| **Auth** | QR code scan → stored Signal protocol credentials |
| **Features** | Multi-account, DMs, groups, polls, reactions, media, voice notes, read receipts, typing indicators |
| **Delivery mode** | `gateway` (messages flow through gateway server) |

### 1.2 Telegram

| | |
|---|---|
| **Directory** | `extensions/telegram/` |
| **Library** | grammY (Telegram Bot API framework) |
| **Protocol** | Telegram Bot API (polling or webhook) |
| **Auth** | Bot token from @BotFather |
| **Features** | Native `/commands`, inline buttons, threads/topics, sticker caching, voice messages, video notes, group migration, draft streaming, proxy support |
| **Delivery mode** | `direct` |

Most mature and feature-rich channel implementation (~90 source files).

### 1.3 Discord

| | |
|---|---|
| **Directory** | `extensions/discord/` |
| **Library** | discord.js |
| **Protocol** | Discord Bot API (Gateway WebSocket) |
| **Auth** | Bot token from Discord Developer Portal |
| **Features** | Guild/channel resolution, threads, reactions, polls, PluralKit integration, voice messages, emoji/sticker support, block streaming |
| **Delivery mode** | `direct` |

### 1.4 Slack

| | |
|---|---|
| **Directory** | `extensions/slack/` |
| **Library** | `@slack/bolt` v4.6.0 + `@slack/web-api` v7.14.0 |
| **Protocol** | Socket Mode (WebSocket) or HTTP Events API |
| **Auth** | Bot token (xoxb) + App token (xapp) or Signing secret |
| **Features** | DMs, channels, threads, reactions, pins, slash commands, file uploads, user/channel resolution, ephemeral messages |
| **Delivery mode** | `direct` |

Supports dual-token strategy (bot token for writes, optional user token for reads).

### 1.5 Signal

| | |
|---|---|
| **Directory** | `extensions/signal/` |
| **Library** | signal-cli REST API |
| **Protocol** | Signal protocol via signal-cli (linked device) |
| **Auth** | signal-cli device linking |
| **Features** | SSE reconnection, reactions (with level system), identity management, daemon management, UUID-based sender matching |
| **Delivery mode** | `direct` |

### 1.6 iMessage

| | |
|---|---|
| **Directory** | `extensions/imessage/` |
| **Library** | macOS native (imsg CLI) |
| **Protocol** | macOS iMessage framework |
| **Auth** | Local macOS account (requires Full Disk Access) |
| **Features** | DMs, groups, reactions, media, handle normalization (phone/email/service prefixes) |
| **Delivery mode** | `direct` |

macOS-only. See also: BlueBubbles for cross-platform iMessage.

### 1.7 BlueBubbles

| | |
|---|---|
| **Directory** | `extensions/bluebubbles/` |
| **Library** | BlueBubbles HTTP API |
| **Protocol** | HTTP webhooks to BlueBubbles server (runs on a Mac) |
| **Auth** | BlueBubbles server URL + password |
| **Features** | iMessage bridging, DMs, groups, reactions, media, tapbacks |
| **Delivery mode** | `direct` |

Alternative iMessage backend — recommended for remote setups where the gateway isn't on the Mac running iMessage.

### 1.8 Matrix

| | |
|---|---|
| **Directory** | `extensions/matrix/` |
| **Library** | `matrix-js-sdk` |
| **Protocol** | Matrix protocol (element-hq) |
| **Auth** | Matrix homeserver credentials |
| **Features** | Live directory sync, DMs, rooms, threads, reactions, media, E2EE support |
| **Delivery mode** | `direct` |

Largest extension by file count (~71 files).

### 1.9 Microsoft Teams

| | |
|---|---|
| **Directory** | `extensions/msteams/` |
| **Library** | Microsoft Bot Framework |
| **Protocol** | Bot Framework (Azure Bot Service) |
| **Auth** | Azure AD app registration (client ID + secret) |
| **Features** | DMs, channels, threads, reactions, media, adaptive cards |
| **Delivery mode** | `direct` |

~64 source files.

### 1.10 Feishu (Lark)

| | |
|---|---|
| **Directory** | `extensions/feishu/` |
| **Library** | Feishu REST API / SDK |
| **Protocol** | Feishu API with event subscriptions |
| **Auth** | Feishu app credentials (App ID + Secret) |
| **Features** | DMs, groups, **5 tool categories**: bitable (spreadsheets), docs, wiki, drive, permissions |
| **Delivery mode** | `direct` |

Most feature-rich in terms of workspace tools — goes beyond messaging into document/spreadsheet manipulation.

### 1.11 LINE

| | |
|---|---|
| **Directory** | `extensions/line/` |
| **Library** | LINE Messaging API SDK |
| **Protocol** | LINE Messaging API with webhook |
| **Auth** | Channel access token + Channel secret |
| **Features** | Flex templates (rich cards), rich menus, template messages, signature verification, markdown → LINE formatting |
| **Delivery mode** | `direct` |

### 1.12 Google Chat

| | |
|---|---|
| **Directory** | `extensions/googlechat/` |
| **Library** | Google Chat API |
| **Protocol** | HTTP webhooks |
| **Auth** | Google Workspace service account |
| **Features** | Threads, reactions, media, block streaming, per-space configuration |
| **Delivery mode** | `direct` |

### 1.13 IRC

| | |
|---|---|
| **Directory** | `extensions/irc/` |
| **Library** | IRC protocol client |
| **Protocol** | IRC (server + nick) |
| **Auth** | Server credentials (nick, password, optional SASL) |
| **Features** | DM/channel routing, pairing controls, per-channel tool policies, block streaming with coalesce |
| **Delivery mode** | `direct` |
| **Chunk limit** | 350 chars (IRC message size constraint) |

### 1.14 Mattermost

| | |
|---|---|
| **Directory** | `extensions/mattermost/` |
| **Library** | Mattermost API client |
| **Protocol** | Mattermost REST API + WebSocket |
| **Auth** | Personal access token or bot token |
| **Features** | DMs, channels, threads, reactions, media |
| **Delivery mode** | `direct` |

### 1.15 Nextcloud Talk

| | |
|---|---|
| **Directory** | `extensions/nextcloud-talk/` |
| **Library** | Nextcloud Talk API |
| **Protocol** | HTTP webhook bots |
| **Auth** | Nextcloud server URL + credentials |
| **Features** | Self-hosted chat, rooms, messaging |
| **Delivery mode** | `direct` |

### 1.16 Nostr

| | |
|---|---|
| **Directory** | `extensions/nostr/` |
| **Library** | Nostr protocol libraries |
| **Protocol** | Nostr relays using NIP-04 (encrypted DMs) |
| **Auth** | Nostr private key (nsec) |
| **Features** | Decentralized direct messaging, relay management |
| **Delivery mode** | `direct` |

### 1.17 Tlon (Urbit)

| | |
|---|---|
| **Directory** | `extensions/tlon/` |
| **Library** | Urbit HTTP API |
| **Protocol** | Urbit/Tlon messaging |
| **Auth** | Urbit ship credentials |
| **Features** | Decentralized messaging, groups |
| **Delivery mode** | `direct` |

### 1.18 Twitch

| | |
|---|---|
| **Directory** | `extensions/twitch/` |
| **Library** | Twitch Chat API |
| **Protocol** | Twitch IRC/Chat |
| **Auth** | Twitch OAuth token |
| **Features** | Chat messaging, message actions, streaming support |
| **Delivery mode** | `direct` |

### 1.19 Zalo (Official Account)

| | |
|---|---|
| **Directory** | `extensions/zalo/` |
| **Library** | Zalo Bot API |
| **Protocol** | Zalo OA (Official Account) API |
| **Auth** | Zalo OA app credentials |
| **Features** | Vietnamese messaging platform, DMs, media |
| **Delivery mode** | `direct` |

### 1.20 Zalo (Personal Account)

| | |
|---|---|
| **Directory** | `extensions/zalouser/` |
| **Library** | zca-cli (Zalo personal API) |
| **Protocol** | Zalo personal account API |
| **Auth** | Zalo personal account login |
| **Features** | Friends list, groups, profile access, messaging — also registers agent tools for Zalo operations |
| **Delivery mode** | `direct` |

This is both a channel plugin AND a tool plugin.

---

## 2. Auth Plugins — Provider Authentication

These extensions handle OAuth/token flows for connecting to AI model providers.

### 2.1 Google Antigravity Auth (Deep Dive)

| | |
|---|---|
| **Directory** | `extensions/google-antigravity-auth/` |
| **Purpose** | OAuth 2.0 (PKCE) for Google Cloud Code Assist ("Antigravity") |
| **Provider ID** | `google-antigravity` (alias: `antigravity`) |
| **Default model** | `google-antigravity/claude-opus-4-6-thinking` |
| **API** | Google OAuth 2.0, `cloudcode-pa.googleapis.com` |

#### What is "Antigravity"?

"Antigravity" is Google's internal codename for their **Cloud Code Assist** API — an enterprise service that provides access to Claude models (including Claude Opus 4.6 with extended thinking) through Google's infrastructure. Users authenticate with their Google account and use Claude via Google Cloud project quotas — no Anthropic API key needed.

#### OAuth Flow (step by step)

```
User runs: openclaw models auth login --provider google-antigravity
    ↓
1. PKCE generated — random 32-byte verifier + SHA256 challenge
    (index.ts:49-53)
    ↓
2. Browser opens to accounts.google.com with challenge + 5 scopes
    (index.ts:59-71 — or prints URL for remote/WSL2 setups)
    ↓
3. Callback server listens on localhost:51121 for OAuth redirect
    (index.ts:95-167 — 5 minute timeout)
    ↓
4. Authorization code exchanged for tokens via oauth2.googleapis.com/token
    (index.ts:169-210 — sends code + PKCE verifier + client_id + client_secret)
    ↓
5. User email fetched from googleapis.com/oauth2/v1/userinfo
    (index.ts:212-225 — used for naming the profile)
    ↓
6. Google Cloud project ID discovered via cloudcode-pa.googleapis.com
    (index.ts:227-277 — falls back to hardcoded "rising-fact-p41fc")
    ↓
7. Credentials stored: access token, refresh token, expiry, email, projectId
    → profile created as "google-antigravity:<email>"
```

**Two OAuth paths:**
- **Automatic (desktop)** — starts HTTP server on `localhost:51121`, opens browser, captures redirect automatically
- **Manual (remote/WSL2)** — prints auth URL, user pastes redirect URL back into terminal

#### Token Storage & Refresh

Tokens are stored in OpenClaw's auth profile store (encrypted on disk). The API key sent to the Antigravity endpoint is a JSON object:

```typescript
// src/agents/auth-profiles/oauth.ts:26-33
{ token: accessToken, projectId: projectId }
```

**Automatic refresh:** Before each API call, the token expiration is checked (with a 5-minute safety buffer). If expired, the refresh token is used transparently to get a new access token. Refreshed credentials are persisted to disk.

#### What it Enables

- Access to Claude models through Google's infra (no Anthropic API key)
- **Extended thinking** support — thinking blocks with base64 signature validation (`src/agents/pi-embedded-runner/google.ts:50-125`)
- **Usage/quota tracking** — `openclaw models usage` calls `cloudcode-pa.googleapis.com` to show remaining credits and model quotas

#### Registration (`index.ts:375-437`)

```typescript
api.registerProvider({
  id: "google-antigravity",
  label: "Google Antigravity",
  aliases: ["antigravity"],
  auth: [{ id: "oauth", kind: "oauth", run: loginAntigravity }],
});
```

On successful auth, it:
1. Creates profile `google-antigravity:<email>`
2. Stores OAuth credentials (access, refresh, expiry, projectId)
3. Sets default model to `google-antigravity/claude-opus-4-6-thinking`
4. Patches config to include the model in agent defaults

#### User Setup

```bash
openclaw plugins enable google-antigravity-auth
openclaw gateway restart
openclaw models auth login --provider google-antigravity --set-default
```

No API keys, no env vars, no client credentials to provide — everything is embedded.

#### vs Google Gemini CLI Auth

| | Antigravity | Gemini CLI |
|---|---|---|
| **Default model** | `claude-opus-4-6-thinking` | `gemini-3-pro-preview` |
| **Client credentials** | Hardcoded (base64 in source) | Extracted from user's installed Gemini CLI |
| **Callback port** | `51121` | `8085` |
| **Project fallback** | Hardcoded default | Requires env var |
| **Complexity** | Self-contained, simpler | Searches filesystem for CLI, handles tiers/onboarding |

Key distinction: Antigravity = **Claude models through Google's infra**. Gemini CLI = **Gemini models through Google's CLI tool**.

### 2.2 Google Gemini CLI Auth

| | |
|---|---|
| **Directory** | `extensions/google-gemini-cli-auth/` |
| **Purpose** | OAuth 2.0 (PKCE) for the Gemini CLI provider |
| **Flow** | Browser-based OAuth → token stored locally → used for Gemini API calls |
| **API** | Google OAuth 2.0 |

### 2.3 MiniMax Portal Auth

| | |
|---|---|
| **Directory** | `extensions/minimax-portal-auth/` |
| **Purpose** | OAuth device code flow for MiniMax API (CN/Global regions) |
| **Flow** | Device code → user approves in browser → token stored → Anthropic Messages API compatible |
| **API** | MiniMax Portal OAuth |

### 2.4 Qwen Portal Auth

| | |
|---|---|
| **Directory** | `extensions/qwen-portal-auth/` |
| **Purpose** | OAuth flow and provider setup for Alibaba Qwen free-tier models |
| **Flow** | Device code → user approves → token stored → OpenAI-compatible API endpoint |
| **API** | Qwen OAuth, OpenAI-compatible Completions API |

---

## 3. Agent Tool Plugins

These register tools that the AI agent can invoke during conversations.

### 3.1 LLM Task

| | |
|---|---|
| **Directory** | `extensions/llm-task/` |
| **Purpose** | Execute multi-step LLM tasks with an embedded Pi agent runtime |
| **How it works** | Spawns a sub-agent (Pi Agent Runner) to handle complex tasks that require multiple LLM calls, tool use, and reasoning |
| **Registered as** | `api.registerTool()` |

### 3.2 Lobster

| | |
|---|---|
| **Directory** | `extensions/lobster/` |
| **Purpose** | Execute shell commands with an approval workflow |
| **How it works** | Spawns the `lobster` executable as a subprocess; agent proposes commands, user approves/denies via the approval system |
| **Registered as** | `api.registerTool()` |

### 3.3 Talk Voice

| | |
|---|---|
| **Directory** | `extensions/talk-voice/` |
| **Purpose** | ElevenLabs voice selection and management for iOS Talk playback |
| **How it works** | Agent can browse/select ElevenLabs voices; selected voice is used for Talk (text-to-speech) on iOS nodes |
| **API** | ElevenLabs API |

### 3.4 Voice Call

| | |
|---|---|
| **Directory** | `extensions/voice-call/` |
| **Purpose** | Voice calling with telephony providers and real-time AI voice streaming |
| **How it works** | Registers both a tool (agent can initiate calls) and a gateway adapter (handles call lifecycle); supports multiple telephony providers |
| **API** | Telnyx, Twilio, Plivo APIs |
| **Type** | Dual: Tool plugin + Gateway plugin |

---

## 4. Memory Plugins

These provide the agent with persistent memory across sessions.

### 4.1 Memory Core

| | |
|---|---|
| **Directory** | `extensions/memory-core/` |
| **Purpose** | File-backed memory search and retrieval with CLI tools |
| **How it works** | Stores memories as files on disk; provides in-memory search index; agent can search/recall/save memories |
| **Storage** | File system (Markdown files in agent workspace) |

### 4.2 Memory LanceDB

| | |
|---|---|
| **Directory** | `extensions/memory-lancedb/` |
| **Purpose** | Vector-based long-term memory with automatic recall and capture |
| **How it works** | Uses OpenAI embeddings to vectorize memories, stores in LanceDB; hooks into agent lifecycle (`before_agent_start` for auto-recall, `agent_end` for auto-capture) |
| **Storage** | LanceDB vector database |
| **API** | OpenAI Embeddings API |

---

## 5. Service & Infrastructure Plugins

### 5.1 Diagnostics OpenTelemetry

| | |
|---|---|
| **Directory** | `extensions/diagnostics-otel/` |
| **Purpose** | Export gateway diagnostics events to OpenTelemetry for observability |
| **How it works** | Registers as a service; forwards gateway events (spans, metrics) to an OTEL collector |
| **API** | OpenTelemetry SDK |

### 5.2 Copilot Proxy

| | |
|---|---|
| **Directory** | `extensions/copilot-proxy/` |
| **Purpose** | VS Code Copilot Proxy — exposes an OpenAI-compatible `/v1` endpoint backed by Copilot |
| **How it works** | Registers as a model provider; proxies requests through GitHub Copilot's backend so agents can use Copilot as a model |
| **API** | OpenAI Completions API (compatible) |

---

## 6. Control & Lifecycle Plugins

### 6.1 Device Pair

| | |
|---|---|
| **Directory** | `extensions/device-pair/` |
| **Purpose** | iOS/Android device pairing setup code generation and approval management |
| **How it works** | Generates pairing codes for mobile nodes; manages device approval lifecycle; integrates with Tailscale for remote pairing |
| **API** | Gateway WebSocket, Tailscale |

### 6.2 Phone Control

| | |
|---|---|
| **Directory** | `extensions/phone-control/` |
| **Purpose** | Arm/disarm high-risk phone node commands (camera, screen capture, file writes) with time-based expiry |
| **How it works** | Registers commands and a service; controls which phone node capabilities are active; uses time-based expiry for security |
| **API** | OpenClaw gateway config |

### 6.3 Thread Ownership

| | |
|---|---|
| **Directory** | `extensions/thread-ownership/` |
| **Purpose** | Multi-agent thread ownership management for Slack with A/B testing support |
| **How it works** | Listens to `message_received` and `message_sending` events; routes threads to specific agents; supports A/B testing between agent configurations |
| **API** | Slack Forwarder HTTP API |

---

## 7. Skill Plugins

### 7.1 Open Prose

| | |
|---|---|
| **Directory** | `extensions/open-prose/` |
| **Purpose** | Ships bundled skills for OpenProse AI writing capabilities |
| **How it works** | Registers plugin-shipped skills that become available to the agent for prose/writing tasks |

---

## Quick Reference (Alphabetical)

| # | Extension | Type | One-liner |
|---|---|---|---|
| 1 | bluebubbles | Channel | iMessage bridging via BlueBubbles server |
| 2 | copilot-proxy | Model Provider | VS Code Copilot as OpenAI-compatible model |
| 3 | device-pair | Control | Mobile device pairing and approval |
| 4 | diagnostics-otel | Service | OpenTelemetry diagnostics export |
| 5 | discord | Channel | Discord bot messaging |
| 6 | feishu | Channel | Feishu/Lark messaging + workspace tools |
| 7 | google-antigravity-auth | Auth | OAuth for Google Cloud Code Assist |
| 8 | google-gemini-cli-auth | Auth | OAuth for Gemini CLI |
| 9 | googlechat | Channel | Google Chat webhook integration |
| 10 | imessage | Channel | Native macOS iMessage |
| 11 | irc | Channel | IRC protocol support |
| 12 | line | Channel | LINE Messaging API |
| 13 | llm-task | Tool | Multi-step LLM task execution |
| 14 | lobster | Tool | Shell command execution with approval |
| 15 | matrix | Channel | Matrix protocol (element-hq) |
| 16 | mattermost | Channel | Mattermost team chat |
| 17 | memory-core | Memory | File-backed memory search/retrieval |
| 18 | memory-lancedb | Memory | Vector-based memory with OpenAI embeddings |
| 19 | minimax-portal-auth | Auth | OAuth for MiniMax API |
| 20 | msteams | Channel | Microsoft Teams bot |
| 21 | nextcloud-talk | Channel | Nextcloud Talk webhook bots |
| 22 | nostr | Channel | Decentralized Nostr encrypted DMs |
| 23 | open-prose | Skill | Bundled writing/prose skills |
| 24 | phone-control | Control | Arm/disarm phone node capabilities |
| 25 | qwen-portal-auth | Auth | OAuth for Alibaba Qwen models |
| 26 | signal | Channel | Signal encrypted messaging |
| 27 | slack | Channel | Slack Socket Mode + HTTP |
| 28 | talk-voice | Tool | ElevenLabs voice selection for Talk |
| 29 | telegram | Channel | Telegram Bot API |
| 30 | thread-ownership | Event Hook | Multi-agent thread routing for Slack |
| 31 | tlon | Channel | Urbit/Tlon decentralized messaging |
| 32 | twitch | Channel | Twitch chat integration |
| 33 | voice-call | Tool + Gateway | Voice calls via Telnyx/Twilio/Plivo |
| 34 | whatsapp | Channel | WhatsApp Web via Baileys |
| 35 | zalo | Channel | Zalo Official Account API |
| 36 | zalouser | Channel + Tool | Zalo personal account via zca-cli |
| 37 | open-prose | Skill | OpenProse writing skills |

---

## Registration Patterns

All extensions follow the same entry point pattern in `extensions/<name>/index.ts`:

```typescript
import type { OpenClawPluginApi } from "openclaw/plugin-sdk";

const plugin = {
  id: "extension-name",
  name: "Human Readable Name",
  description: "What this extension does",
  register(api: OpenClawPluginApi) {
    // Channel plugins:
    api.registerChannel({ plugin: myChannelPlugin });

    // Auth/model providers:
    api.registerProvider({ ... });

    // Agent tools:
    api.registerTool({ name: "tool-name", ... });

    // Services:
    api.registerService({ ... });

    // Event hooks:
    api.on("message_received", handler);
  },
};

export default plugin;
```
