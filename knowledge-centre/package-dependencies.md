# Package Dependencies — OpenClaw Monorepo

> **Last updated:** 2026-02-14
>
> A complete reference of every `package.json` in the repository, what each dependency does,
> and how it fits into the overall architecture.

---

## Table of Contents

- [Workspace Structure](#workspace-structure)
- [1. Root — openclaw (Core)](#1-root--openclaw-core)
  - [Production Dependencies](#production-dependencies)
  - [Dev Dependencies](#dev-dependencies)
  - [Peer Dependencies](#peer-dependencies)
- [2. UI — openclaw-control-ui](#2-ui--openclaw-control-ui)
- [3. Packages — Compatibility Shims](#3-packages--compatibility-shims)
- [4. Extensions — Messaging Channels & Feature Plugins](#4-extensions--messaging-channels--feature-plugins)
  - [Messaging Channel Plugins](#messaging-channel-plugins)
  - [Feature / Utility Plugins](#feature--utility-plugins)
  - [Auth Provider Plugins](#auth-provider-plugins)
- [5. Vendor — A2UI](#5-vendor--a2ui)
- [Architecture Summary](#architecture-summary)

---

## Workspace Structure

Defined in `pnpm-workspace.yaml`, the monorepo has **4 workspace groups**:

```yaml
packages:
  - .              # root package (openclaw core)
  - ui             # web control panel
  - packages/*     # compatibility shims (clawdbot, moltbot)
  - extensions/*   # messaging channel & feature plugins
```

Package manager: **pnpm 10.23.0** — Node.js **≥ 22.12.0** required.

---

## 1. Root — `openclaw` (Core)

**File:** `/package.json`
**Version:** `2026.2.13`
**Description:** Multi-channel AI gateway with extensible messaging integrations

This is the **main application**. It bundles the core server, CLI entry point, and every
foundational dependency that the rest of the workspace relies on.

### Production Dependencies

#### AI / LLM Integration

| Package | Purpose |
|---------|---------|
| `@aws-sdk/client-bedrock` | AWS Bedrock client — access to Amazon-hosted LLMs (Claude, Titan, etc.) |
| `@mariozechner/pi-agent-core` | PI agent core framework — tool-use, planning, agent orchestration |
| `@mariozechner/pi-ai` | PI AI module — LLM provider abstraction layer (multi-provider routing) |
| `@mariozechner/pi-coding-agent` | PI coding agent — code generation, editing, and code-tool capabilities |
| `@mariozechner/pi-tui` | PI terminal UI — rich text user interface for the TUI mode |
| `sqlite-vec` | SQLite vector extension — local vector search for memory & embeddings |

#### Messaging Platform SDKs (used by channel extensions)

| Package | Purpose |
|---------|---------|
| `@whiskeysockets/baileys` | WhatsApp Web API (unofficial) — powers WhatsApp channel via QR code login |
| `grammy` | Telegram Bot API framework — powers the Telegram channel |
| `@grammyjs/runner` | Concurrent update runner for grammY (handles Telegram polling efficiently) |
| `@grammyjs/transformer-throttler` | Rate-limit throttler for Telegram API calls |
| `@buape/carbon` | Discord bot framework — powers the Discord channel |
| `discord-api-types` | TypeScript type definitions for Discord API |
| `@slack/bolt` | Slack app framework — powers the Slack channel integration |
| `@slack/web-api` | Slack Web API client — posting messages, file uploads, reactions |
| `@larksuiteoapi/node-sdk` | Feishu/Lark API SDK — enterprise messaging (China market) |
| `@line/bot-sdk` | LINE Messaging API SDK — LINE channel integration |

#### Web Server & Networking

| Package | Purpose |
|---------|---------|
| `express` | HTTP server — serves the gateway's web API, webhook endpoints, and control panel |
| `ws` | WebSocket client/server — real-time communication between gateway ↔ native apps |
| `undici` | Modern HTTP client — faster than built-in fetch for outgoing API calls |
| `https-proxy-agent` | HTTPS proxy support for outbound requests through corporate proxies |
| `@homebridge/ciao` | mDNS/Bonjour service discovery — local network presence for macOS app auto-discovery |

#### CLI & Terminal

| Package | Purpose |
|---------|---------|
| `commander` | CLI argument parsing framework |
| `@clack/prompts` | Beautiful interactive CLI prompts (used during setup/onboarding) |
| `chalk` | Terminal string styling — colored output |
| `cli-highlight` | Syntax highlighting in terminal — renders code blocks in CLI responses |
| `osc-progress` | Progress bar / spinner for CLI output |
| `qrcode-terminal` | QR code rendering in terminal — used for WhatsApp login |
| `@lydell/node-pty` | Pseudo-terminal — spawns shell processes for the coding agent's terminal tool |

#### Data Processing & Parsing

| Package | Purpose |
|---------|---------|
| `sharp` | Image processing — resize, convert, and compress images for channel constraints |
| `pdfjs-dist` | PDF text extraction — reads PDFs uploaded by users |
| `@mozilla/readability` | Article content extraction — extracts clean text from web pages |
| `linkedom` | Server-side DOM — parses HTML for readability / web browsing tool |
| `markdown-it` | Markdown parser/renderer — converts markdown to HTML for UI rendering |
| `file-type` | Binary file type detection — identifies media attachments by magic bytes |
| `jszip` | ZIP archive creation/extraction — bundles skills, handles attachments |
| `tar` | Tar archive handling — packaging and skill bundles |
| `node-edge-tts` | Microsoft Edge TTS engine — text-to-speech for voice features |
| `playwright-core` | Headless browser automation — web browsing tool for the agent |

#### Configuration & Validation

| Package | Purpose |
|---------|---------|
| `@sinclair/typebox` | JSON Schema type builder — runtime validation and schema generation |
| `zod` | Schema declaration and validation — used for config and protocol schemas |
| `ajv` | JSON Schema validator — validates configs and protocol messages |
| `dotenv` | Loads `.env` file variables into `process.env` |
| `json5` | JSON5 parser — allows comments and trailing commas in config files |
| `yaml` | YAML parser/serializer — config files, skill definitions |
| `jiti` | Runtime TypeScript/ESM loader — loads extension `.ts` files without pre-compilation |

#### Utilities

| Package | Purpose |
|---------|---------|
| `chokidar` | File system watcher — hot reload of skills and config changes |
| `croner` | Cron/scheduled task scheduler — periodic tasks, scheduled messages |
| `proper-lockfile` | File-based locks — prevents concurrent writes to config/state files |
| `signal-utils` | TC39 Signals polyfill — reactive state management |
| `long` | 64-bit integer support — protocol buffer message IDs |
| `tslog` | Structured logging framework |

#### Protocol

| Package | Purpose |
|---------|---------|
| `@agentclientprotocol/sdk` | Agent Client Protocol (ACP) SDK — the gateway speaks ACP |

### Dev Dependencies

| Package | Purpose |
|---------|---------|
| `@grammyjs/types` | TypeScript types for grammY (Telegram bot types) |
| `@lit-labs/signals` | Lit Signals integration (for A2UI reactivity) |
| `@lit/context` | Lit context protocol (component DI in web components) |
| `@types/express` | TypeScript types for Express |
| `@types/markdown-it` | TypeScript types for markdown-it |
| `@types/node` | TypeScript types for Node.js APIs |
| `@types/proper-lockfile` | TypeScript types for proper-lockfile |
| `@types/qrcode-terminal` | TypeScript types for qrcode-terminal |
| `@types/ws` | TypeScript types for ws |
| `@typescript/native-preview` | Experimental Go-based TypeScript compiler (`tsgo`) |
| `@vitest/coverage-v8` | V8-based code coverage for Vitest |
| `lit` | Lit web component framework — used by A2UI renderers |
| `ollama` | Ollama SDK — local LLM for development/testing |
| `oxfmt` | Rust-based code formatter (Oxidation project) |
| `oxlint` | Rust-based linter — extremely fast (Oxidation project) |
| `oxlint-tsgolint` | TypeScript-aware linting via tsgo integration |
| `rolldown` | Rust-based bundler (powers tsdown internally) |
| `tsdown` | TypeScript build tool — compiles the project to `dist/` |
| `tsx` | Run TypeScript files directly (scripts, dev tools) |
| `typescript` | TypeScript compiler |
| `vitest` | Test runner for unit, integration, e2e, and live tests |

### Peer Dependencies

| Package | Purpose |
|---------|---------|
| `@napi-rs/canvas` | Node.js Canvas API — optional image generation capability |
| `node-llama-cpp` | Local LLM inference via llama.cpp — optional local model support |

---

## 2. UI — `openclaw-control-ui`

**File:** `/ui/package.json`
**Private:** Yes
**Description:** Web-based control panel for the gateway

Built with **Lit** web components and served via **Vite**. This is the settings/conversation
management interface accessible from a browser.

| Package | Type | Purpose |
|---------|------|---------|
| `@noble/ed25519` | prod | Ed25519 cryptographic signatures — client-side authentication/signing |
| `dompurify` | prod | HTML sanitizer — prevents XSS in rendered messages |
| `lit` | prod | Web component framework — the entire UI is built with Lit |
| `marked` | prod | Markdown → HTML renderer — displays formatted AI responses |
| `vite` | prod | Dev server and production bundler |
| `@vitest/browser-playwright` | dev | Browser-based test runner |
| `playwright` | dev | Browser automation for UI tests |
| `vitest` | dev | Test runner |

---

## 3. Packages — Compatibility Shims

### `packages/clawdbot`

**File:** `/packages/clawdbot/package.json`
**Description:** Compatibility shim that forwards to openclaw

A **backward-compatibility wrapper**. Users who installed the project under its previous name
(`clawdbot`) can continue using it. The package simply re-exports everything from `openclaw`.

- **Only dependency:** `openclaw: workspace:*`

### `packages/moltbot`

**File:** `/packages/moltbot/package.json`
**Description:** Compatibility shim that forwards to openclaw

Same pattern as `clawdbot` — another legacy name that forwards to `openclaw`.

- **Only dependency:** `openclaw: workspace:*`

---

## 4. Extensions — Messaging Channels & Feature Plugins

All extensions live in `/extensions/` and follow a consistent pattern:

- They list `openclaw: workspace:*` as a **devDependency** (for type access)
- They declare their entry point via the `openclaw.extensions` field
- Channel plugins additionally have `openclaw.channel` metadata (id, label, docs, ordering)
- Many are **zero-dependency** — they leverage SDKs already bundled in the root package

### Messaging Channel Plugins

| Extension | Pkg Name | Extra Dependencies | Notes |
|-----------|----------|-------------------|-------|
| `whatsapp` | `@openclaw/whatsapp` | None | Uses core's `@whiskeysockets/baileys` |
| `telegram` | `@openclaw/telegram` | None | Uses core's `grammy` |
| `discord` | `@openclaw/discord` | None | Uses core's `@buape/carbon` |
| `slack` | `@openclaw/slack` | None | Uses core's `@slack/bolt` |
| `imessage` | `@openclaw/imessage` | None | macOS native integration |
| `signal` | `@openclaw/signal` | None | Signal messenger |
| `bluebubbles` | `@openclaw/bluebubbles` | None | iMessage via BlueBubbles REST API |
| `googlechat` | `@openclaw/googlechat` | `google-auth-library` | Google Chat via workspace API |
| `feishu` | `@openclaw/feishu` | `@larksuiteoapi/node-sdk`, `@sinclair/typebox`, `zod` | Feishu/Lark (飞书) enterprise |
| `irc` | `@openclaw/irc` | None | IRC protocol |
| `line` | `@openclaw/line` | None | Uses core's `@line/bot-sdk` |
| `matrix` | `@openclaw/matrix` | `@matrix-org/matrix-sdk-crypto-nodejs`, `@vector-im/matrix-bot-sdk`, `markdown-it`, `music-metadata`, `zod` | Matrix open protocol with E2EE |
| `mattermost` | `@openclaw/mattermost` | None | Self-hosted Slack alternative |
| `msteams` | `@openclaw/msteams` | `@microsoft/agents-hosting*`, `express`, `proper-lockfile` | MS Teams Bot Framework |
| `nextcloud-talk` | `@openclaw/nextcloud-talk` | None | Nextcloud Talk webhooks |
| `nostr` | `@openclaw/nostr` | `nostr-tools`, `zod` | Decentralized NIP-04 encrypted DMs |
| `twitch` | `@openclaw/twitch` | `@twurple/api`, `@twurple/auth`, `@twurple/chat`, `zod` | Twitch chat integration |
| `tlon` | `@openclaw/tlon` | `@urbit/aura`, `@urbit/http-api` | Tlon/Urbit decentralized messaging |
| `zalo` | `@openclaw/zalo` | `undici` | Zalo Bot API (Vietnam market) |
| `zalouser` | `@openclaw/zalouser` | `@sinclair/typebox` | Zalo personal account via QR code |

### Feature / Utility Plugins

| Extension | Pkg Name | Extra Dependencies | Purpose |
|-----------|----------|-------------------|---------|
| `memory-core` | `@openclaw/memory-core` | None | Core memory search — built-in semantic search |
| `memory-lancedb` | `@openclaw/memory-lancedb` | `@lancedb/lancedb`, `@sinclair/typebox`, `openai` | LanceDB-backed long-term memory with auto-recall/capture |
| `llm-task` | `@openclaw/llm-task` | None | JSON-only LLM task execution |
| `voice-call` | `@openclaw/voice-call` | `@sinclair/typebox`, `ws`, `zod` | Voice call support |
| `open-prose` | `@openclaw/open-prose` | None | OpenProse VM skill pack (slash commands + telemetry) |
| `copilot-proxy` | `@openclaw/copilot-proxy` | None | GitHub Copilot proxy provider |
| `lobster` | `@openclaw/lobster` | None | Lobster workflow tool — typed pipelines + resumable approvals |
| `diagnostics-otel` | `@openclaw/diagnostics-otel` | Full `@opentelemetry/*` stack | OpenTelemetry diagnostics exporter (traces, metrics, logs) |

### Auth Provider Plugins

| Extension | Pkg Name | Purpose |
|-----------|----------|---------|
| `google-antigravity-auth` | `@openclaw/google-antigravity-auth` | Google Antigravity OAuth provider |
| `google-gemini-cli-auth` | `@openclaw/google-gemini-cli-auth` | Gemini CLI OAuth provider |
| `minimax-portal-auth` | `@openclaw/minimax-portal-auth` | MiniMax Portal OAuth provider |

All three auth plugins are **zero-dependency** (beyond the `openclaw` devDependency).

---

## 5. Vendor — A2UI

**Directory:** `/vendor/a2ui/`

Vendored third-party packages from Google's [A2UI](https://github.com/google/A2UI) project
(Agent-to-User Interface protocol). These render rich, interactive agent responses.

| Package | File | Purpose |
|---------|------|---------|
| `@a2ui/lit` | `renderers/lit/package.json` | Lit-based A2UI renderer — renders interactive cards/forms in the web UI. Dependencies: `lit`, `markdown-it`, `signal-utils`, `@lit-labs/signals`, `@lit/context` |
| `@a2ui/angular` | `renderers/angular/package.json` | Angular-based A2UI renderer — for embedding in Angular apps. Peer-depends on `@angular/core` v21 |
| `a2ui_genkit_eval` | `specification/0.8/eval/package.json` | Genkit-based LLM evaluation harness for A2UI spec v0.8. Uses `genkit`, `@genkit-ai/google-genai`, `genkitx-anthropic` |
| `a2ui_0_9_eval_llm` | `specification/0.9/eval/package.json` | Updated eval harness for A2UI spec v0.9. Adds `ajv`, `js-yaml`, `winston`, `zod` |

---

## Architecture Summary

```
openclaw (root)
│
│  Core server + CLI + all base dependencies
│  (bundles common SDKs so extensions can be zero-dep)
│
├── ui/                     Lit web component control panel
│                           (Vite · marked · dompurify · ed25519 auth)
│
├── packages/
│   ├── clawdbot/           Backward-compat shim → openclaw
│   └── moltbot/            Backward-compat shim → openclaw
│
├── extensions/
│   ├── 20 channel plugins  WhatsApp, Telegram, Discord, Slack, iMessage,
│   │                       Signal, Matrix, MS Teams, LINE, Feishu, IRC,
│   │                       Google Chat, Nostr, Twitch, Tlon, Zalo,
│   │                       Zalo Personal, BlueBubbles, Mattermost,
│   │                       Nextcloud Talk
│   │
│   ├── 8 feature plugins   memory-core, memory-lancedb, llm-task,
│   │                       voice-call, open-prose, copilot-proxy,
│   │                       lobster, diagnostics-otel
│   │
│   └── 3 auth plugins      google-antigravity-auth, google-gemini-cli-auth,
│                            minimax-portal-auth
│
└── vendor/a2ui/            Google A2UI renderers (Lit, Angular)
                            + LLM evaluation harnesses (v0.8, v0.9)
```

**Design philosophy:** The root package bundles commonly-used SDKs (Baileys, grammY, Slack Bolt,
Carbon, LINE SDK, etc.) so that most channel extensions can be **zero-dependency** — they simply
import from core. Extensions that need platform-specific SDKs not already in core (Matrix, MS
Teams, Twitch, Nostr, OpenTelemetry, LanceDB) declare their own dependencies.
