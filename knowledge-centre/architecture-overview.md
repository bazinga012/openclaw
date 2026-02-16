# OpenClaw Architecture Overview

## What Is OpenClaw?

OpenClaw is a **multi-channel AI gateway** — it connects AI/LLM agents to messaging platforms (Telegram, Discord, Slack, WhatsApp, iMessage, Signal, and 30+ more) through a unified gateway server, with a rich CLI, native apps, and an extensible plugin system.

> [!NOTE]
> The package description says it all: *"Multi-channel AI gateway with extensible messaging integrations"*

---

## High-Level Architecture

```mermaid
graph TB
    subgraph "Native Apps"
        MAC[macOS App]
        IOS[iOS App]
        AND[Android App]
    end

    subgraph "Core (src/)"
        CLI[CLI Layer]
        GW[Gateway Server]
        AG[Agent Runner - Pi]
        CH[Channel System]
        PL[Plugin System]
        HK[Hooks Engine]
        MEM[Memory / Embeddings]
        CFG[Config System]
        INF[Infrastructure]
    end

    subgraph "Messaging Channels"
        TG[Telegram]
        DC[Discord]
        SL[Slack]
        WA[WhatsApp]
        IM[iMessage]
        SIG[Signal]
        WEB[Web UI]
        EXT["30+ Extensions (Matrix, Teams, IRC, ...)"]
    end

    subgraph "AI Providers"
        OAI[OpenAI]
        ANT[Anthropic]
        GEM[Google Gemini]
        BED[AWS Bedrock]
        OLL[Ollama - local]
        MORE["+ dozens more"]
    end

    MAC & IOS & AND --> GW
    CLI --> GW
    GW --> AG
    AG --> OAI & ANT & GEM & BED & OLL & MORE
    GW --> CH
    CH --> TG & DC & SL & WA & IM & SIG & WEB & EXT
    PL --> CH
    PL --> HK
    AG --> MEM
    CFG --> GW & AG & CH
```

---

## Major Patterns & Systems

### 1. 🌐 Gateway Server (`src/gateway/`)
> Central WebSocket + HTTP server that orchestrates everything.

- **Express + WebSocket** server with OpenAI-compatible HTTP endpoints (`/v1/chat/completions`, Open Responses API)
- Manages **auth**, **sessions**, **channels**, **cron jobs**, **plugins**, and **node events**
- Supports **Bonjour/mDNS discovery** for local network pairing with native apps
- Provides a **Control UI** (web dashboard) for management

---

### 2. 🤖 Embedded Agent Runner — "Pi" (`src/agents/`)
> The AI brain — runs LLM conversations with tool use, streaming, and multi-turn context.

- **Pi-embedded runner**: wraps the [@mariozechner/pi-agent-core](file:///Users/vishal/personal/openclaw/package.json#L139) SDK to run agentic LLM sessions
- **Model selection & fallback**: supports 30+ providers with auth profiles, cooldown rotation, and failover chains
- **Tool system**: bash execution, file ops, browser control, camera, memory search, canvas, and channel tools
- **Sandboxing**: Docker-based sandbox environments for safe code execution
- **Sub-agents**: spawns child agent sessions with depth limits and announcement queues
- **Skills**: loadable instruction bundles (SKILL.md + scripts) that extend agent capabilities
- **Context compaction**: automatically compresses long conversations to stay within token limits

---

### 3. 📡 Multi-Channel Messaging (`src/channels/`, `src/telegram/`, `src/discord/`, etc.)
> Unified abstraction over 15+ built-in + 30+ extension messaging platforms.

- **Channel registry** with a common interface: send, receive, typing indicators, reactions, media
- **Allowlist & mention gating**: per-channel access control (who can talk to the bot)
- **Routing**: message routing between channels, group activation rules, DM policies
- **Auto-reply system** (`src/auto-reply/`): template-based replies with configurable triggers, inbound debouncing, block-streaming chunked delivery
- **Command system** (`src/commands/`): slash-command registry with auth gating, directives (model switching, thinking level, status)

---

### 4. 🔌 Plugin System (`src/plugins/`)
> npm-based plugins that extend channels, tools, hooks, and providers.

- **Manifest-driven**: each plugin declares capabilities via a manifest (channels, tools, hooks, providers)
- **Plugin SDK** (`src/plugin-sdk/`): published as `openclaw/plugin-sdk` for third-party plugin development
- **Lifecycle**: install → discover → load → register hooks → uninstall
- **Hook wiring**: plugins can hook into LLM calls, message events, session lifecycle, compaction, and tool execution

---

### 5. 🪝 Hooks Engine (`src/hooks/`)
> Event-driven extensibility layer for injecting custom logic at key points.

- **Lifecycle hooks**: before/after tool calls, LLM requests, message send, session start/end, compaction
- **Bundled hooks** + workspace-scoped hooks + plugin-contributed hooks
- **Config-driven**: hooks are declared in the OpenClaw config file with module paths and frontmatter metadata
- **Gmail integration** as a built-in hook example (watch inbox, process emails)

---

### 6. 🧠 Memory & Embeddings (`src/memory/`)
> Long-term semantic memory via vector embeddings stored in SQLite-vec.

- **Embedding providers**: OpenAI, Gemini, Voyage, with batched embedding generation
- **SQLite-vec** for local vector storage and similarity search
- **QMD (Query-Memory-Document) manager**: indexes session transcripts and files for semantic retrieval
- **Sync pipeline**: watches for new sessions/files, chunks content, embeds, and indexes automatically
- **Hybrid search**: combines vector similarity with keyword/scope filters

---

### 7. ⚙️ Configuration System (`src/config/`)
> YAML-based config with Zod schema validation, env substitution, and legacy migration.

- **Zod schemas** (40+ schema files) define every config surface: agents, channels, models, sandbox, tools, plugins, hooks, providers
- **Env variable substitution** and `.env` file loading
- **Config includes**: split config across multiple files with `!include` directives
- **Legacy migrations**: multi-part migration pipeline for backwards compat across versions
- **Per-agent configuration**: each agent can have its own model, tools, identity, and sandbox settings
- **Runtime overrides**: config can be hot-reloaded and patched at runtime via the gateway

---

### 8. 💻 CLI (`src/cli/`)
> Comprehensive CLI (`openclaw ...`) covering every subsystem.

- Built with **Commander.js**, ~120 files covering: `gateway`, `agent`, `config`, `channels`, `plugins`, `hooks`, `models`, `memory`, `sandbox`, `skills`, `dns`, `pairing`, `browser`, `cron`, `daemon`, `doctor`, `onboard`, and more
- **TUI mode** (`src/tui/`): full terminal UI built on [@mariozechner/pi-tui](file:///Users/vishal/personal/openclaw/package.json#L142)
- **Onboarding wizard** (`src/commands/onboard*.ts`): interactive setup for auth providers, channels, hooks, and skills
- **Doctor command**: diagnoses config issues, state integrity, legacy migrations, security

---

### 9. 📱 Native Apps (`apps/`)
> Cross-platform companion apps that connect to the gateway.

| Platform | Tech | What It Does |
|----------|------|-------------|
| **macOS** | Swift/SwiftUI | Menubar app, runs gateway as a background process, Sparkle auto-update |
| **iOS** | Swift/SwiftUI | Mobile companion, connects to gateway via WebSocket |
| **Android** | Kotlin | Mobile companion, similar to iOS |
| **Shared** | Swift (OpenClawKit) | Shared protocol layer between iOS/macOS via a typed WebSocket protocol |

- Protocol codegen: `scripts/protocol-gen.ts` → JSON Schema → `scripts/protocol-gen-swift.ts` → Swift models

---

### 10. 🧩 Extensions (`extensions/`)
> 37 workspace packages adding channels, auth providers, and specialized features.

Key categories:
- **Chat platforms**: Matrix, MS Teams, IRC, Mattermost, Twitch, Nostr, Tlon, Nextcloud Talk, Google Chat, Feishu, Zalo, LINE
- **Auth providers**: Google Antigravity, Google Gemini CLI, MiniMax Portal, Qwen Portal
- **Features**: voice-call, phone-control, device-pair, copilot-proxy, thread-ownership, open-prose, llm-task
- **Memory backends**: memory-core, memory-lancedb (alternative vector stores)

---

### 11. 🛠️ Skills (`skills/`)
> 51 installable skill bundles that teach agents new capabilities.

Each skill is a folder with a `SKILL.md` and optional scripts/examples. Examples:
- **Coding**: `coding-agent`, `canvas`, `github`, `tmux`
- **Productivity**: `apple-notes`, `apple-reminders`, `notion`, `obsidian`, `trello`, `things-mac`
- **Media**: `openai-image-gen`, `openai-whisper`, `video-frames`, `camsnap`, `peekaboo`
- **Communication**: `discord`, `slack`, `himalaya` (email), `voice-call`
- **System**: `1password`, `weather`, `goplaces`, `healthcheck`, `sonoscli`, `spotify-player`

---

### 12. 🏗️ Infrastructure (`src/infra/`)
> Supporting services that keep the system running.

| System | What It Does |
|--------|-------------|
| **Heartbeat** | Periodic health-check messages with configurable schedules, ghost reminders, and wake detection |
| **Update runner** | Auto-update via npm with stable/beta/dev channels, restart orchestration |
| **Tailscale** | Tailnet integration for secure remote access to the gateway |
| **Bonjour/mDNS** | Local network discovery so native apps find the gateway automatically |
| **Provider usage** | Tracks API usage/costs per provider (Anthropic, OpenAI, Gemini, etc.) |
| **Exec approvals** | Safety gate for agent shell commands — allowlist analysis + forwarding to the user |
| **Device pairing** | QR code + token pairing for mobile/desktop apps |
| **State migrations** | Multi-step migration framework for upgrading on-disk state across versions |
| **Session cost tracking** | Per-session token + cost accounting |

---

### 13. 🔐 Security (`src/security/`)
> Security layer for gateway access and agent operations.

- Token-based auth for gateway HTTP and WebSocket connections
- Rate limiting on auth attempts
- Exec approval pipeline: command analysis → allowlist check → user approval forwarding
- Sandbox isolation via Docker containers

---

### 14. 🎨 Web UI (`ui/`)
> Vite + Lit Elements web dashboard.

- Built with **Lit** web components for the Control UI dashboard
- Served by the gateway at its HTTP endpoint
- Used for session management, channel status, config viewing

---

### 15. 🤖 Bot Packages (`packages/`)
> Pre-configured bot deployments.

- **clawdbot**: a specific bot deployment configuration
- **moltbot**: another bot deployment configuration

---

### 16. Agent Architecture & Memory Loop

#### The "Agentic Loop"
OpenClaw's agent loop is a **Tool-Use System** wrapped in a **Resiliency Layer**, rather than a simple "prompt-response" chain.

*   **Outer Loop (Resiliency)**: Located in `src/agents/pi-embedded-runner/run.ts`.
    *   **Context Guard**: Checks if the prompt/history fits the model's window (`context-window-guard`).
    *   **Auth Rotation**: Rotates keys/profiles on 401/429 errors.
    *   **Overflow Compaction**: If the conversation gets too long, it pauses to "compact" (summarize) the history using a separate LLM call, then retries the run with the shortened context.
    *   This ensures the agent can run indefinitely without crashing due to token limits.

*   **Inner Loop (Execution)**: Located in `src/agents/pi-embedded-runner/run/attempt.ts` and `@mariozechner/pi-agent-core`.
    1.  **Bootstrap**: Loads `BOOTSTRAP.md` (project customs), `SKILL.md` (active capabilities), and `SOUL.md` (persona).
    2.  **System Prompt**: Dynamically assembled (`system-prompt.ts`) to include:
        *   **Runtime Info**: OS, Shell, Time.
        *   **Tool Definitions**: Auto-generated documentation for all available tools.
        *   **Memory Instructions**: Explicit directives to "search memory first".
    3.  **Steer**: The user's prompt is sent to the model via `activeSession.steer(text)`.
    4.  **Reaction**: The model emits text (streamed via `subscribeEmbeddedPiSession`) or **Tool Calls**.
    5.  **Tool Execution**:
        *   If the model calls a tool (e.g., `read`, `exec`), the system executes it (sandboxed if configured).
        *   The output is fed back to the model as a "Tool Result".
        *   The model observes the result and continues (Loop).

#### Memory Management
Memory in OpenClaw is **Tool-Driven**, not automatic RAG.

*   **The Engine**: `src/memory/manager.ts` (`MemoryIndexManager`).
    *   **Storage**: Hybrid system using SQLite.
        *   `chunks_vec`: Stores 400-token text chunks + Vector Embeddings (OpenAI/Gemini/Voyage).
        *   `chunks_fts`: Stores Full-Text Search indices (BM25).
    *   **Search**: Performs **Hybrid Search** (Vector + Keyword) and merges results using Reciprocal Rank Fusion (RRF).
    *   **Sync**: A file watcher (`chokidar`) detects changes in the workspace and auto-re-indexes moved/modified files in the background.

*   **The Interface**:
    *   **`memory_search`**: A tool exposed to the agent. The System Prompt instructs: *"Before answering... run memory_search... then use memory_get"*.
    *   **`memory_get`**: A tool to retrieve specific content.
    *   **No Auto-Stuffing**: The agent *decides* what is relevant. It queries memory like a search engine, reads the results, and then formulates an answer. This reduces hallucinations compared to blind RAG stuffing.

#### Key Components
*   **`run.ts`**: The supervisor. Handles retries, errors, and context limits.
*   **`attempt.ts`**: The builder. Assembles the environment, tools, and session.
*   **`pi-tools.ts`**: The toolset. Defines standard tools (`read`, `write`, `exec`) and applies security policies (allowlists, read-only modes).
*   **`pi-embedded-subscribe.ts`**: The listener. Handles the LLM's streaming output, parsing `<think>` blocks for internal reasoning and `<final>` blocks for user-facing replies.

### 17. Tool Injection & MCP Status

#### Custom Plugin System (Not MCP)
OpenClaw does **NOT** use the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) for its internal tool system.

*   **Extensions ≠ MCP Servers**: Extensions (like `whatsapp`, `discord`) are standard npm packages that export a factory function.
*   **Injection Process**:
    1.  `src/plugins/tools.ts` loads installed plugins at runtime.
    2.  `src/agents/pi-tools.ts` calls `resolvePluginTools()`.
    3.  The system iterates through loaded plugins, executes their factories to instantiate tool definitions, and **injects** them directly into the `tools` array passed to the Pi agent session.
    4.  The LLM calls these tools as standard function calls.

> [!NOTE]
> MCP may be added in the future as a bridge, but currently, all tools are native TypeScript functions injected via the plugin system.

#### What is `src/acp`?
The `src/acp` directory implements the **Agent Client Protocol**, which is distinct from MCP.

*   **Purpose**: A protocol for **external clients (like IDEs) to control OpenClaw** (e.g., "Run this agent", "Get status").
*   **Role**: It acts as a server implementation for the `@agentclientprotocol/sdk`, allowing OpenClaw to specific commands from authorized clients.
*   **Contrast**: MCP is for *agents consuming tools*; ACP is for *clients controlling agents*.

---

## Cross-Cutting Patterns

| Pattern | How OpenClaw Uses It |
|---------|---------------------|
| **pnpm Monorepo** | Root + `ui/` + `packages/*` + `extensions/*` as workspace packages |
| **TypeScript ESM** | Strict TypeScript throughout, ES modules, `tsdown` for bundling |
| **Zod Schemas** | Config validation, protocol definition, API schemas |
| **Dependency Injection** | `createDefaultDeps()` pattern for testable CLI and command wiring |
| **Colocated Tests** | Every `foo.ts` has a `foo.test.ts` next to it (Vitest) |
| **Hook/Event System** | Extensibility at every layer via hooks and event-driven architecture |
| **Plugin Architecture** | npm-based plugins with manifests, typed SDK, and install lifecycle |
| **Protocol Codegen** | TypeScript → JSON Schema → Swift for native app communication |
| **Multi-provider Failover** | Auth profiles with cooldown, rotation, and automatic fallback chains |
| **Sandboxed Execution** | Docker containers for agent code execution with mounted workspaces |

---

## Key Tech Stack

| Layer | Technology |
|-------|-----------|
| **Language** | TypeScript (ESM), Swift, Kotlin |
| **Runtime** | Node.js 22+, Bun (dev) |
| **Package Manager** | pnpm (workspace monorepo) |
| **Bundler** | tsdown (Rolldown-based) |
| **Linting/Formatting** | Oxlint, Oxfmt |
| **Type Checking** | TypeScript (+ tsgo native preview) |
| **Testing** | Vitest (unit + e2e + live + Docker) |
| **Web Framework** | Express 5 |
| **Real-time** | WebSocket (ws) |
| **UI Framework** | Lit (web components), SwiftUI |
| **Vector DB** | SQLite-vec |
| **Docs** | Mintlify |
| **Deployment** | Fly.io, Docker, npm global install |
