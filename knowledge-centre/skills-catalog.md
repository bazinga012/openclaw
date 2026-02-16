# OpenClaw Skills Catalog

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** Complete catalog of all 51 agent skills in `skills/` — what each skill does, grouped by domain.

---

## Overview

OpenClaw ships with **51 skills** in the `skills/` directory. Each skill is a self-contained capability that the agent can invoke — typically wrapping a CLI tool, API, or native integration. Skills are defined as Markdown files with embedded instructions and tool configuration.

---

## 1. Messaging & Communication

| Skill | Directory | Description |
|---|---|---|
| **BlueBubbles** | `skills/bluebubbles/` | Send and manage iMessages via the BlueBubbles backend (recommended iMessage integration) |
| **imsg** | `skills/imsg/` | iMessage/SMS CLI for listing chats, reading history, watching for new messages, and sending |
| **Discord** | `skills/discord/` | Control Discord — send messages, react, post stickers, manage threads/pins/channels |
| **Slack** | `skills/slack/` | Control Slack — react to messages, pin/unpin items in channels or DMs |
| **wacli** | `skills/wacli/` | Send WhatsApp messages to other people or search/sync WhatsApp history via wacli CLI |
| **Himalaya** | `skills/himalaya/` | Manage emails via IMAP/SMTP — list, read, write, reply, forward, search, organize |
| **Voice Call** | `skills/voice-call/` | Start voice calls via the OpenClaw voice-call plugin |

---

## 2. Productivity & Notes

| Skill | Directory | Description |
|---|---|---|
| **Apple Notes** | `skills/apple-notes/` | Manage Apple Notes via the memo CLI on macOS (create, view, edit, delete, search, move, export) |
| **Apple Reminders** | `skills/apple-reminders/` | Manage Apple Reminders via remindctl CLI (list, add, edit, complete, delete with date filters) |
| **Bear Notes** | `skills/bear-notes/` | Create, search, and manage Bear notes via grizzly CLI |
| **Notion** | `skills/notion/` | Notion API for creating and managing pages, databases, and blocks |
| **Obsidian** | `skills/obsidian/` | Work with Obsidian vaults (plain Markdown notes) and automate via obsidian-cli |
| **Things 3** | `skills/things-mac/` | Manage Things 3 via CLI on macOS (add/update projects + todos, read/search/list) |
| **Trello** | `skills/trello/` | Manage Trello boards, lists, and cards via the Trello REST API |

---

## 3. Developer Tools

| Skill | Directory | Description |
|---|---|---|
| **GitHub** | `skills/github/` | Interact with GitHub using the gh CLI for issues, PRs, CI runs, and advanced queries |
| **Coding Agent** | `skills/coding-agent/` | Run Codex CLI, Claude Code, OpenCode, or Pi Coding Agent via background process for programmatic control |
| **tmux** | `skills/tmux/` | Remote-control tmux sessions for interactive CLIs by sending keystrokes and scraping pane output |
| **mcporter** | `skills/mcporter/` | List, configure, auth, and call MCP servers/tools directly via mcporter CLI |
| **ClawHub** | `skills/clawhub/` | Search, install, update, and publish agent skills from clawhub.com |
| **Skill Creator** | `skills/skill-creator/` | Create or update AgentSkills with scripts, references, and assets |
| **Session Logs** | `skills/session-logs/` | Search and analyze your own session logs (older/parent conversations) using jq |
| **Model Usage** | `skills/model-usage/` | Summarize per-model cost usage for Codex or Claude via CodexBar CLI |

---

## 4. Google & Workspace

| Skill | Directory | Description |
|---|---|---|
| **gog** | `skills/gog/` | Google Workspace CLI — Gmail, Calendar, Drive, Contacts, Sheets, and Docs |
| **GoPlaces** | `skills/goplaces/` | Query Google Places API (New) via goplaces CLI for text search, place details, and reviews |
| **Gemini** | `skills/gemini/` | Gemini CLI for one-shot Q&A, summaries, and generation |

---

## 5. Media & Audio/Visual

| Skill | Directory | Description |
|---|---|---|
| **Camsnap** | `skills/camsnap/` | Capture frames or clips from RTSP/ONVIF cameras |
| **Canvas** | `skills/canvas/` | Display HTML content on connected OpenClaw nodes (Mac app, iOS, Android) |
| **GifGrep** | `skills/gifgrep/` | Search GIF providers with CLI/TUI, download results, and extract stills/sheets |
| **Video Frames** | `skills/video-frames/` | Extract frames or short clips from videos using ffmpeg |
| **Songsee** | `skills/songsee/` | Generate spectrograms and feature-panel visualizations from audio |
| **Peekaboo** | `skills/peekaboo/` | Capture and automate macOS UI with the Peekaboo CLI |
| **nano-pdf** | `skills/nano-pdf/` | Edit PDFs with natural-language instructions using the nano-pdf CLI |

---

## 6. AI & Image Generation

| Skill | Directory | Description |
|---|---|---|
| **OpenAI Image Gen** | `skills/openai-image-gen/` | Batch-generate images via OpenAI Images API with random prompt sampler |
| **Nano Banana Pro** | `skills/nano-banana-pro/` | Generate or edit images via Gemini 3 Pro Image (Nano Banana Pro) |
| **Oracle** | `skills/oracle/` | Best practices for using the oracle CLI (prompt + file bundling, engines, sessions) |

---

## 7. Speech & TTS

| Skill | Directory | Description |
|---|---|---|
| **OpenAI Whisper** | `skills/openai-whisper/` | Local speech-to-text with the Whisper CLI (no API key required) |
| **OpenAI Whisper API** | `skills/openai-whisper-api/` | Transcribe audio via OpenAI Audio Transcriptions API (cloud Whisper) |
| **sag** | `skills/sag/` | ElevenLabs text-to-speech with mac-style say UX |
| **sherpa-onnx-tts** | `skills/sherpa-onnx-tts/` | Local text-to-speech via sherpa-onnx (fully offline, no cloud dependency) |

---

## 8. Smart Home & IoT

| Skill | Directory | Description |
|---|---|---|
| **OpenHue** | `skills/openhue/` | Control Philips Hue lights and scenes via the OpenHue CLI |
| **blucli** | `skills/blucli/` | BluOS CLI for discovery, playback, grouping, and volume control of Bluesound/NAD players |
| **Sonos CLI** | `skills/sonoscli/` | Control Sonos speakers (discover, status, play, volume, group) |
| **Eight Sleep** | `skills/eightctl/` | Control Eight Sleep pods (status, temperature, alarms, schedules) |
| **Spotify Player** | `skills/spotify-player/` | Terminal Spotify playback and search via spogo (preferred) or spotify_player |

---

## 9. Web & Content

| Skill | Directory | Description |
|---|---|---|
| **Blog Watcher** | `skills/blogwatcher/` | Monitor blogs and RSS/Atom feeds for updates using the blogwatcher CLI |
| **Summarize** | `skills/summarize/` | Summarize or extract text/transcripts from URLs, podcasts, and local files |
| **Weather** | `skills/weather/` | Get current weather and forecasts (no API key required) |

---

## 10. Security & Ops

| Skill | Directory | Description |
|---|---|---|
| **1Password** | `skills/1password/` | Set up and use 1Password CLI (op) for installing, signing in, reading/injecting/running secrets |
| **Healthcheck** | `skills/healthcheck/` | Host security hardening and risk-tolerance configuration for OpenClaw deployments |

---

## 11. Food & Delivery

| Skill | Directory | Description |
|---|---|---|
| **Food Order** | `skills/food-order/` | Reorder Foodora orders and track ETA/status with ordercli |
| **ordercli** | `skills/ordercli/` | Foodora-only CLI for checking past orders and active order status |

---

## Quick Reference (Alphabetical)

| # | Skill | One-liner |
|---|---|---|
| 1 | 1password | 1Password CLI for secrets management |
| 2 | apple-notes | Apple Notes via memo CLI |
| 3 | apple-reminders | Apple Reminders via remindctl CLI |
| 4 | bear-notes | Bear notes via grizzly CLI |
| 5 | blogwatcher | Monitor blogs and RSS/Atom feeds |
| 6 | blucli | BluOS/Bluesound player control |
| 7 | bluebubbles | iMessage via BlueBubbles backend |
| 8 | camsnap | RTSP/ONVIF camera frame capture |
| 9 | canvas | Display HTML on OpenClaw nodes |
| 10 | clawhub | Skill marketplace CLI |
| 11 | coding-agent | Run Codex/Claude Code/OpenCode as background agent |
| 12 | discord | Discord message and channel control |
| 13 | eightctl | Eight Sleep pod control |
| 14 | food-order | Foodora reorder and tracking |
| 15 | gemini | Gemini CLI for Q&A and generation |
| 16 | gifgrep | GIF search and download |
| 17 | github | GitHub CLI for issues, PRs, CI |
| 18 | gog | Google Workspace (Gmail, Calendar, Drive, etc.) |
| 19 | goplaces | Google Places API search |
| 20 | healthcheck | Host security hardening |
| 21 | himalaya | Email via IMAP/SMTP |
| 22 | imsg | iMessage/SMS CLI |
| 23 | mcporter | MCP server/tool management |
| 24 | model-usage | Per-model cost tracking |
| 25 | nano-banana-pro | Gemini 3 Pro image generation |
| 26 | nano-pdf | PDF editing with natural language |
| 27 | notion | Notion pages, databases, blocks |
| 28 | obsidian | Obsidian vault management |
| 29 | openai-image-gen | OpenAI image generation |
| 30 | openai-whisper | Local Whisper speech-to-text |
| 31 | openai-whisper-api | Cloud Whisper transcription |
| 32 | openhue | Philips Hue light control |
| 33 | oracle | Oracle CLI prompt bundling |
| 34 | ordercli | Foodora order status |
| 35 | peekaboo | macOS UI capture and automation |
| 36 | sag | ElevenLabs TTS |
| 37 | session-logs | Session log search and analysis |
| 38 | sherpa-onnx-tts | Local offline TTS |
| 39 | skill-creator | Create/update agent skills |
| 40 | slack | Slack reactions and pins |
| 41 | songsee | Audio spectrogram visualization |
| 42 | sonoscli | Sonos speaker control |
| 43 | spotify-player | Spotify playback and search |
| 44 | summarize | URL/podcast/file summarization |
| 45 | things-mac | Things 3 task management |
| 46 | tmux | tmux session remote control |
| 47 | trello | Trello board management |
| 48 | video-frames | Video frame extraction via ffmpeg |
| 49 | voice-call | Voice call via OpenClaw plugin |
| 50 | wacli | WhatsApp messaging via wacli CLI |
| 51 | weather | Weather forecasts (no API key) |
