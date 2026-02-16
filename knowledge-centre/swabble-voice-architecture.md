# Swabble — Voice Wake-Word Architecture

> **Date:** 2026-02-17
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** What Swabble is, what it contains, how it integrates with the broader OpenClaw architecture as the voice input layer.

---

## Overview

Swabble is a **Swift 6.2 wake-word hook daemon** — an always-on, local-only speech recognition system that listens for a trigger word (default: **"clawd"** / alias **"claude"**) and executes a configurable shell command with the transcribed text. It uses Apple's `Speech.framework` with on-device models (zero network usage).

In the OpenClaw architecture, **Swabble is the voice input layer** — it turns speech into text and feeds it into the same agent pipeline that handles WhatsApp, Telegram, Discord, and all other messaging channels.

---

## Package Structure

The `Swabble/` folder is a standalone Swift Package Manager project at the repository root, with three targets:

| Target | Path | Platform | Purpose |
|--------|------|----------|---------|
| **`Swabble`** (library) | `Sources/SwabbleCore/` | macOS 26+ | Core speech pipeline — `AVAudioEngine` tap → `SpeechAnalyzer` → `SpeechTranscriber`. Includes config loading, hook execution, transcript storage, and logging |
| **`SwabbleKit`** (library) | `Sources/SwabbleKit/` | iOS 17+ / macOS 15+ | Multi-platform wake-word gate utilities. Handles segment-aware gap detection to ensure a meaningful pause (~0.45s) between the wake word and the command text |
| **`SwabbleCLI`** (executable) | `Sources/swabble/` | macOS 26+ | CLI daemon with 11 subcommands |

### Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| `steipete/Commander` | `0.2.1` (exact) | CLI argument parsing framework |
| `apple/swift-testing` | `≥ 0.99.0` | Test framework |

---

## CLI Subcommands

| Command | Purpose |
|---------|---------|
| `serve` | Run foreground daemon (mic → wake-word gate → hook execution) |
| `transcribe <file>` | Offline file transcription (TXT or SRT with time ranges) |
| `test-hook "text"` | Manually invoke the configured hook with test text |
| `mic list\|set <index>` | Enumerate or select audio input device |
| `setup` | Write default config to `~/.config/swabble/config.json` |
| `doctor` | Check Speech authorization and device availability |
| `health` | Print `ok` if healthy |
| `tail-log` | Show last 10 transcripts |
| `status` | Show wake state + recent transcripts |
| `service install\|uninstall\|status` | User-level launchd plist management (stub) |
| `start\|stop\|restart` | Placeholders until full launchd wiring |

All commands accept runtime flags (`-v/--verbose`, `--json-output`, `--log-level`) plus `--config` where applicable.

---

## Speech Pipeline (ServeCommand)

```
Microphone
    │
    ▼
AVAudioEngine tap → BufferConverter → AnalyzerInput
    │
    ▼
SpeechAnalyzer + SpeechTranscriber (on-device model)
    │
    ├── partial results → logged at debug level
    └── final results ──┐
                        ▼
                  Wake-Word Gate
                  (text-only match for trigger words)
                        │
                        ├── No match → discard, continue listening
                        └── Match → strip wake word from text
                                     │
                                     ▼
                               HookExecutor
                               (spawn configured command with transcript)
                                     │
                                     ▼
                               TranscriptsStore
                               (persist to ~/Library/Application Support/swabble/)
```

### Wake-Word Gating (`SwabbleKit/WakeWordGate.swift`)

Two gating strategies exist:

| Strategy | Used By | How It Works |
|----------|---------|--------------|
| **Text-only** (`matchesTextOnly`) | CLI (`ServeCommand`) | Simple case-insensitive substring match for trigger words in the transcript text |
| **Segment-aware** (`match`) | iOS/macOS apps | Requires a minimum post-trigger gap (~0.45s) between the wake word and command, using speech segment timing data. Prevents false triggers from natural speech |

The segment-aware gate uses `WakeWordSegment` objects (text + start time + duration) and requires:
1. All trigger tokens must match consecutively in the segments
2. A gap ≥ `minPostTriggerGap` (default 0.45s) between the trigger word's end and the next segment
3. The remaining command text must meet `minCommandLength`

---

## Hook Protocol

When a wake-gated transcript passes `minCharacters` and cooldown checks, Swabble executes:

```
<command> <args...> "<prefix><text>"
```

Environment variables injected:

| Variable | Content |
|----------|---------|
| `SWABBLE_TEXT` | Stripped transcript (wake word removed) |
| `SWABBLE_PREFIX` | Rendered prefix (`${hostname}` substituted) |
| + any `hook.env` key/values from config | User-defined extras |

The hook executor (`HookExecutor`) enforces a cooldown between invocations and a timeout per execution.

---

## Configuration

Stored at `~/.config/swabble/config.json` (auto-created by `setup`):

```json
{
  "audio":       { "deviceName": "", "deviceIndex": -1, "sampleRate": 16000, "channels": 1 },
  "wake":        { "enabled": true, "word": "clawd", "aliases": ["claude"] },
  "hook":        { "command": "", "args": [], "prefix": "Voice swabble from ${hostname}: ",
                   "cooldownSeconds": 1, "minCharacters": 24, "timeoutSeconds": 5, "env": {} },
  "logging":     { "level": "info", "format": "text" },
  "transcripts": { "enabled": true, "maxEntries": 50 },
  "speech":      { "localeIdentifier": "en_US", "etiquetteReplacements": false }
}
```

Transcripts persist to `~/Library/Application Support/swabble/transcripts.log`.

---

## Integration with OpenClaw

Swabble connects to the OpenClaw ecosystem through three integration points:

### 1. macOS App — Voice Wake & Push-to-Talk

The macOS app embeds swabble's speech pipeline for two voice input modes:

| Mode | Trigger | Behavior |
|------|---------|----------|
| **Wake-word** (default) | Always-on recognizer waits for trigger tokens (`swabbleTriggerWords`) | On match, shows overlay with partial text, auto-sends after silence (2.0s flowing / 5.0s trigger-only) |
| **Push-to-talk** | Hold right Option key (or Cmd+Fn) | Immediately captures speech, shows overlay while held, finalizes on release |

Key runtime parameters:
- Post-trigger gap: ~0.55s
- Hard stop: 120s (prevents runaway sessions)
- Debounce between sessions: 350ms
- After send, recognizer restarts cleanly for the next trigger

Transcripts are forwarded via `VoiceWakeForwarder` to the active OpenClaw gateway — the same local/remote mode used by the rest of the mac app.

### 2. iOS App — SwabbleKit Dependency

The iOS app (`apps/ios/project.yml`) imports `SwabbleKit` as a local SwiftPM package:

```yaml
packages:
  Swabble:
    path: ../../Swabble

targets:
  OpenClaw:
    dependencies:
      - package: Swabble
        product: SwabbleKit
```

This provides the multi-platform wake-word gate utilities (segment-aware gap detection) for voice wake on iOS.

### 3. Standalone CLI Daemon

As a standalone daemon (`swabble serve`), it can run as a background service via launchd and execute any shell hook when speech is detected — making it a general-purpose voice-to-command bridge that can be wired to send messages to the OpenClaw gateway.

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────┐
│                  User's Voice                       │
└───────────────────────┬─────────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────────┐
│  Swabble (Speech.framework, fully on-device)        │
│                                                     │
│  ┌────────────────┐     ┌────────────────────────┐  │
│  │ SwabbleCore    │     │ SwabbleKit             │  │
│  │ (speech        │     │ (wake-word gate,       │  │
│  │  pipeline,     │     │  gap detection,        │  │
│  │  macOS 26+)    │     │  iOS 17+ / macOS 15+) │  │
│  └───────┬────────┘     └────────┬───────────────┘  │
└──────────┼───────────────────────┼──────────────────┘
           │                       │
     ┌─────┴──────┐         ┌─────┴──────┐
     │ macOS App  │         │ iOS App    │
     │ / CLI      │         │ (voice     │
     │ daemon     │         │  wake)     │
     └─────┬──────┘         └─────┬──────┘
           │                      │
           ▼                      ▼
┌─────────────────────────────────────────────────────┐
│  OpenClaw Gateway (agentCommand → PI Agent)         │
│                                                     │
│  The transcript becomes a regular "message" —       │
│  identical to WhatsApp / Telegram / Discord input   │
└─────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Fully local** (no network) | Privacy — all speech processing uses Apple's on-device models |
| **Separate SwiftPM package** (not embedded in `src/`) | Swabble is a native Swift project, while `src/` is TypeScript. It's also reusable as a standalone library |
| **Two-tier gating** (text-only vs segment-aware) | CLI uses simple text matching for speed; apps use segment timing for accuracy and false-positive reduction |
| **Hook-based execution** | Decouples speech capture from what happens with the text — any command can be wired |
| **SwabbleKit as lightweight cross-platform target** | iOS can use the wake-word gate without pulling in macOS-only speech pipeline code |
