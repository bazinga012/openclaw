# OpenClaw Daemon & Cron Architecture

> **Date:** 2026-02-17
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** How the daemon and cron subsystems work — their directories, boot behavior, runtime dynamics, and key types.

---

## Overview

OpenClaw has two distinct background-work systems:

| System | Directory | Purpose |
|--------|-----------|---------|
| **Daemon** | `src/daemon/` (32 files) | OS-level service that keeps the gateway process alive |
| **Cron** | `src/cron/` (48 files, 2 subdirs) | In-process job scheduler that runs timed/recurring tasks inside the gateway |

---

## Daemon (`src/daemon/`)

The daemon is the mechanism that registers `openclaw gateway` as a **background system service** so it auto-starts and stays running.

### Platform Implementations

| Platform | Mechanism | Service Label | Key File |
|----------|-----------|---------------|----------|
| **macOS** | `launchd` (LaunchAgent) | `ai.openclaw.gateway` | `launchd.ts` |
| **Linux** | `systemd` (user unit) | `openclaw-gateway` | `systemd.ts` |
| **Windows** | `schtasks` (Scheduled Task) | `OpenClaw Gateway` | `schtasks.ts` |

### Service Abstraction (`service.ts`)

`resolveGatewayService()` auto-detects the platform and returns a `GatewayService` adapter with a unified interface:

```
install()       — register the service with the OS
uninstall()     — remove the service registration
stop()          — stop the running gateway process
restart()       — restart the gateway process
isLoaded()      — check if the service is registered/running
readCommand()   — read the current program arguments from the service config
readRuntime()   — read runtime metadata (PID, status, exit code, etc.)
```

### How It Works (macOS Example)

1. During `openclaw configure` or onboarding, `installLaunchAgent()` is called
2. A `.plist` XML file is written to `~/Library/LaunchAgents/ai.openclaw.gateway.plist`
3. `launchctl bootstrap` registers it with launchd
4. launchd keeps the gateway process alive (auto-restarts on crash)
5. Logs go to `~/Library/Logs/openclaw/`

### Key Behavior

- **Predefined at install time** — set up once during onboarding/configuration
- **Not dynamic** — the daemon doesn't add or modify cron jobs; it just keeps `openclaw gateway` running
- Supports **profiles** (e.g., `--profile production`) for multiple gateway instances via `resolveGatewayLaunchAgentLabel(profile)`
- Handles **legacy migration** — `findLegacyLaunchAgents()` / `uninstallLegacyLaunchAgents()` clean up old service registrations

### Directory Contents

| File | Purpose |
|------|---------|
| `service.ts` | Platform-agnostic `GatewayService` interface + `resolveGatewayService()` |
| `constants.ts` | Service labels, names, profile resolution |
| `launchd.ts` | macOS LaunchAgent install/uninstall/restart/status |
| `launchd-plist.ts` | `.plist` XML generation and parsing |
| `systemd.ts` | Linux systemd unit install/uninstall/restart/status |
| `systemd-unit.ts` | `.service` unit file generation |
| `systemd-linger.ts` | User linger management (keeps user services alive after logout) |
| `schtasks.ts` | Windows Scheduled Task management |
| `schtasks-exec.ts` | Low-level schtasks.exe execution |
| `program-args.ts` | Resolves command-line arguments for the service |
| `service-env.ts` | Builds environment variables for the service |
| `service-audit.ts` | Audits the service configuration for issues |
| `runtime-paths.ts` | Resolves state/log/config paths for the daemon |
| `paths.ts` | Home dir, state dir resolution |
| `inspect.ts` | Inspects running daemon state |
| `diagnostics.ts` | Diagnostic helpers |
| `node-service.ts` | Separate "Node Host" service for distributed control |

---

## Cron (`src/cron/`)

The cron system is an **in-process job scheduler** that runs inside the gateway server process. It manages timed and recurring tasks.

### Boot-Up Integration

```
gateway/server.impl.ts
    │
    ▼
gateway/server-cron.ts → buildGatewayCronService()
    │   - Resolves store path (~/.config/openclaw/cron/jobs.json)
    │   - Checks if cron is enabled (config + env var OPENCLAW_SKIP_CRON)
    │   - Wires up dependencies (system events, heartbeat, isolated agent runner)
    │   - Creates CronService instance
    │
    ▼
cron/service.ts → CronService
    │   - Facade class delegating to cron/service/ops.ts
    │
    ▼
cron/service/ops.ts → start()
    │   - Loads jobs from jobs.json
    │   - Clears stale "running" markers from crashes
    │   - Catches up any missed jobs (runMissedJobs)
    │   - Recomputes all next-run times
    │   - Arms setTimeout for the next due job
    └── Timer loop: fire → execute → recompute → persist → re-arm
```

### CronService API

```typescript
class CronService {
  start()                                    // Load jobs, catch up, arm timer
  stop()                                     // Stop the timer
  add(input: CronJobCreate)                  // Create new job → persist → re-arm
  update(id: string, patch: CronJobPatch)    // Patch job → persist → re-arm
  remove(id: string)                         // Remove job → persist → re-arm
  run(id: string, mode?: "due" | "force")    // Manually trigger a job
  list(opts?: { includeDisabled?: boolean })  // List active (or all) jobs
  status()                                   // Return scheduler summary
  getJob(id: string)                         // Lookup by id
  wake(opts: { mode, text })                 // Wake agent immediately or on next heartbeat
}
```

### 3 Schedule Types

Defined in `cron/types.ts` as `CronSchedule`:

| Kind | Description | Example |
|------|-------------|---------|
| `"at"` | One-shot at an absolute time | `{ kind: "at", at: "2026-03-01T10:00:00Z" }` |
| `"every"` | Repeat every N milliseconds (with optional anchor) | `{ kind: "every", everyMs: 3600000 }` |
| `"cron"` | Standard cron expression with optional timezone | `{ kind: "cron", expr: "0 9 * * *", tz: "America/New_York" }` |

Schedule resolution is in `cron/schedule.ts` using the `croner` library. It handles timezone-aware cron expressions and guards against duplicate-second firing.

### 2 Payload Types

Each cron job carries a payload determining what happens when it fires:

| Payload Kind | Session Target | What Happens |
|-------------|---------------|--------------|
| `"systemEvent"` | `"main"` | Enqueues text into the main agent session → triggers PI agent via heartbeat |
| `"agentTurn"` | `"isolated"` | Spawns an isolated PI agent call in a `cron:<jobId>` session with its own history, model, thinking level, timeout |

The isolated agent runner (`cron/isolated-agent/run.ts`, ~704 lines) performs a full agent turn: loads config, resolves model, calls `runEmbeddedPiAgent()`, handles delivery of results.

### Predefined vs Runtime: Both!

> **Cron jobs can be both predefined AND dynamically created at runtime.** This is a key design feature.

**Predefined:**
- Jobs are stored in `~/.config/openclaw/cron/jobs.json` (configurable via `cron.store` in YAML config)
- On gateway startup, `CronService.start()` loads this file and resumes all jobs

**Added at runtime:**
- The **PI agent** can create/update/remove cron jobs as tool calls (e.g., user says "remind me every day at 9am")
- External **WebSocket/API clients** can manage cron via server method handlers
- `CronService.add()` creates the job, persists to disk, and re-arms the timer immediately

**Hot-reload:**
- The service checks file mtime and reloads if `jobs.json` was modified externally

### Storage & Persistence (`cron/store.ts`)

```
~/.config/openclaw/cron/
├── jobs.json          ← All job definitions (CronStoreFile)
├── jobs.json.bak      ← Backup copy (best-effort)
└── <jobId>/
    └── run.log        ← Per-job run log (append-only JSONL)
```

- **Atomic writes**: `jobs.json` is written to a `.tmp` file then renamed (crash-safe)
- **Format**: `CronStoreFile = { version: 1, jobs: CronJob[] }`
- Loaded via `loadCronStore()`, saved via `saveCronStore()`

### CronJob Data Model (`cron/types.ts`)

```typescript
type CronJob = {
  id: string;                    // UUID
  agentId?: string;              // Which agent this job belongs to
  name: string;                  // Human-readable name
  description?: string;
  enabled: boolean;              // Can be disabled without deleting
  deleteAfterRun?: boolean;      // One-shot: auto-delete after execution
  createdAtMs: number;
  updatedAtMs: number;
  schedule: CronSchedule;        // at / every / cron
  sessionTarget: "main" | "isolated";
  wakeMode: "next-heartbeat" | "now";
  payload: CronPayload;          // systemEvent or agentTurn
  delivery?: CronDelivery;       // How to deliver results
  state: CronJobState;           // Runtime state (next run, last status, errors)
};
```

### Delivery Modes

When a cron job completes, results can be delivered via:

| Mode | Behavior |
|------|----------|
| `"none"` | Silent — no output delivery |
| `"announce"` | Send result to a messaging channel (WhatsApp, Telegram, etc.) |
| `"webhook"` | POST result JSON to an HTTP URL (with optional Bearer token from `cron.webhookToken`) |

Webhook delivery is handled in `gateway/server-cron.ts` `onEvent()` callback with a 10s timeout.

### Scheduler Internals (`cron/service/`)

| File | Purpose |
|------|---------|
| `state.ts` | `CronServiceState` type, `CronServiceDeps` dependency injection, state factory |
| `ops.ts` | High-level operations (start, stop, add, update, remove, run, wake) |
| `jobs.ts` | Job-level logic: create, patch, next-run computation, due-checking |
| `timer.ts` | Timer management: arm/stop setTimeout, execute jobs, catch up missed jobs |
| `store.ts` | Store loading, persistence, migration, stale-check logic |
| `locked.ts` | Serialization lock to prevent concurrent state mutations |
| `normalize.ts` | Input normalization for job creation/patches |

### Error Handling & Resilience

- **Consecutive error tracking**: `CronJobState.consecutiveErrors` counts sequential failures (reset on success)
- **Schedule error isolation**: `scheduleErrorCount` tracks computation errors; auto-disables after threshold
- **Crash recovery**: On startup, stale `runningAtMs` markers are cleared and missed jobs are caught up
- **Session reaping**: `cron/session-reaper.ts` cleans up old isolated cron sessions based on retention settings

---

## Key Differences Summary

| Aspect | Daemon | Cron |
|--------|--------|------|
| **What it is** | OS service manager | In-process job scheduler |
| **Runs where** | OS service controller (launchd/systemd/schtasks) | Inside the gateway Node.js process |
| **When created** | Once, during installation/onboarding | Either predefined or at runtime |
| **Dynamic?** | No — install once, stays the same | Yes — AI agent and clients can add/modify/remove jobs |
| **Purpose** | Keep the gateway alive | Execute timed/recurring AI agent tasks |
| **Persistence** | OS service registry (plist/unit/task) | `~/.config/openclaw/cron/jobs.json` |
| **Key entry point** | `src/daemon/service.ts` → `resolveGatewayService()` | `src/gateway/server-cron.ts` → `buildGatewayCronService()` |
