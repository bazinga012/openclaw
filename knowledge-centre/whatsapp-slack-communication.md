# WhatsApp & Slack Communication Internals

> **Date:** 2026-02-14
> **Author:** Vishal (via Antigravity analysis)
> **Scope:** Deep dive into how OpenClaw communicates with WhatsApp and Slack — packages, connection flows, authentication, API methods used, and message handling.

---

## Overview

OpenClaw connects to WhatsApp and Slack using fundamentally different approaches:

| Aspect | WhatsApp | Slack |
|---|---|---|
| **Package** | `@whiskeysockets/baileys` v7.0.0-rc.9 (unofficial) | `@slack/bolt` v4.6.0 + `@slack/web-api` v7.14.0 (official) |
| **Protocol** | WebSocket (WhatsApp Web reverse-engineered) | WebSocket (Socket Mode) or HTTP webhooks |
| **Auth** | QR code scan + stored Signal protocol credentials | Bot token + App token / Signing secret |
| **API style** | Direct method calls on socket object | REST Web API via official client |
| **Inbound messages** | Real-time socket events | Events API (push via socket or webhook) |
| **Outbound messages** | `sock.sendMessage()` | `chat.postMessage()` / `files.uploadV2()` |
| **Official API?** | No (reverse-engineered WhatsApp Web client) | Yes (official Slack SDK) |

---

## Part 1: WhatsApp

### 1.1 Package & Protocol

**Primary library:** `@whiskeysockets/baileys` v7.0.0-rc.9 (`package.json` line 139)

This is a **reverse-engineered WhatsApp Web client**. It does **not** use:
- WhatsApp Cloud API (meta.com)
- WhatsApp Business API
- Twilio WhatsApp channel
- Any HTTP webhook-based incoming messages

Instead, it connects directly to WhatsApp's servers over **WebSocket**, emulating a WhatsApp Web linked device. The project also uses `qrcode-terminal` for rendering QR codes during the login flow.

---

### 1.2 Connection Flow

```
User runs CLI login → QR code generated (Baileys) → User scans with phone
    ↓
Credentials saved to ~/.openclaw/credentials/whatsapp/<accountId>/creds.json
    ↓
useMultiFileAuthState() loads credentials → makeCacheableSignalKeyStore()
    ↓
makeWASocket() opens persistent WebSocket to WhatsApp servers
    ↓
sock.ev.on("messages.upsert", ...) starts receiving messages
    ↓
Reconnect loop with exponential backoff keeps connection alive
```

**Step-by-step:**

1. **Login** — User runs `openclaw channels login --channel whatsapp`. Baileys generates a QR code displayed in the terminal. User scans with WhatsApp mobile (Linked Devices section).

2. **Credential Storage** — Signal protocol credentials are saved to `~/.openclaw/credentials/whatsapp/<accountId>/creds.json` with a backup in `creds.json.bak`.

3. **Socket Creation** (`src/web/session.ts` lines 104-175):
   ```typescript
   const { state, saveCreds } = await useMultiFileAuthState(authDir);
   const sock = makeWASocket({
     auth: {
       creds: state.creds,
       keys: makeCacheableSignalKeyStore(state.keys, logger),
     },
     version,  // from fetchLatestBaileysVersion()
     // ... other options
   });
   ```

4. **Event Listening** (`src/web/inbound/monitor.ts` line 346):
   ```typescript
   sock.ev.on("messages.upsert", handleMessagesUpsert);
   sock.ev.on("connection.update", handleConnectionUpdate);
   sock.ev.on("creds.update", () => enqueueSaveCreds(...));
   ```

5. **Reconnection** — Exponential backoff on disconnect, heartbeat mechanism, status tracking via `ChannelAccountSnapshot`.

---

### 1.3 Authentication Flow

| Step | File | What Happens |
|---|---|---|
| 1. CLI login command | `src/web/login-qr.ts` | QR code generated via Baileys |
| 2. QR scan | WhatsApp mobile app | User scans → Linked Devices protocol |
| 3. Credentials saved | `src/web/auth-store.ts` | Signal keys, account creds, session state stored to disk |
| 4. Reconnection | `src/web/session.ts` | `useMultiFileAuthState()` loads stored credentials on restart |

**Multi-account support** (`src/config/types.whatsapp.ts` lines 19-26):

Each account gets separate credentials:
```
~/.openclaw/credentials/whatsapp/default/creds.json
~/.openclaw/credentials/whatsapp/work/creds.json
~/.openclaw/credentials/whatsapp/personal/creds.json
```

---

### 1.4 API Methods Used (Baileys Socket API)

The project does **not** call any HTTP REST endpoints. All communication happens through Baileys' socket methods:

#### Sending Messages (`src/web/inbound/send-api.ts`)

| Method | Line | Purpose |
|---|---|---|
| `sock.sendMessage(jid, {text})` | 52 | Text messages |
| `sock.sendMessage(jid, {image, caption, mimetype})` | 25-29 | Images |
| `sock.sendMessage(jid, {audio, ptt: true, mimetype})` | 31 | Voice notes (push-to-talk) |
| `sock.sendMessage(jid, {video, caption, mimetype})` | — | Video messages |
| `sock.sendMessage(jid, {document, fileName, caption})` | — | Documents |
| `sock.sendMessage(jid, {poll: {name, values, selectableCount}})` | 70-76 | Polls (up to 12 options) |
| `sock.sendMessage(jid, {react: {text, key}})` | 96-106 | Emoji reactions |

#### Receiving Messages (`src/web/inbound/monitor.ts`)

| Method | Line | Purpose |
|---|---|---|
| `sock.ev.on("messages.upsert", ...)` | 346 | Receive inbound messages |
| `sock.ev.on("connection.update", ...)` | — | Connection state changes |
| `sock.ev.on("creds.update", ...)` | — | Credential updates |

#### Other Operations

| Method | File:Line | Purpose |
|---|---|---|
| `sock.groupMetadata(jid)` | `monitor.ts:131` | Fetch group name, participants |
| `sock.readMessages([...])` | `monitor.ts:222` | Mark messages as read |
| `sock.sendPresenceUpdate("available")` | `monitor.ts:60` | Mark as online |
| `sock.sendPresenceUpdate("composing", chatJid)` | `monitor.ts:283` | Show typing indicator |
| `downloadMediaMessage(msg, "buffer", ...)` | `media.ts:62` | Download received media |

---

### 1.5 Inbound Message Handling

**File:** `src/web/inbound/monitor.ts` (lines 154-345)

```
Baileys socket event ("messages.upsert")
    ↓
Filter: ignore @status, @broadcast, duplicates, history messages
    ↓
Extract: text, media placeholders, mentions, reply context, location
    (src/web/inbound/extract.ts)
    ↓
Debounce: configurable (default 0ms), batch rapid messages
    ↓
Access control: check DM/group policies, allowlists
    ↓
Read receipt: sock.readMessages() (enabled by default)
    ↓
Normalize to MsgContext → route to auto-reply engine
```

**Message types extracted** (`src/web/inbound/extract.ts`):
- Text from `conversation`, `extendedTextMessage`, captions
- Media placeholders: `<media:image>`, `<media:video>`, `<media:audio>`, `<media:document>`, `<media:sticker>`
- Mentions via `mentionedJid` array
- Reply context (quoted messages)
- Location and contact data

---

### 1.6 Outbound Message Handling

**File:** `src/web/outbound.ts` (lines 15-181)

```
Agent produces response text/media
    ↓
Check: active WebSocket listener required
    ↓
Send composing indicator: sock.sendPresenceUpdate("composing", chatJid)
    ↓
Chunk text (default 4000 chars, mode: "length" or "newline")
    ↓
For media: download from URL/file, normalize audio to ogg/opus
    ↓
sock.sendMessage(jid, payload) → returns message ID
```

**JID format:** Phone numbers are converted to WhatsApp JID format:
```
"+1234567890" → "1234567890@s.whatsapp.net"  (DM)
"120363012345@g.us"                           (group)
```

---

### 1.7 Configuration Options

**File:** `src/config/zod-schema.providers-whatsapp.ts`

| Option | Type | Default | Description |
|---|---|---|---|
| `dmPolicy` | `"pairing" \| "allowlist" \| "open" \| "disabled"` | `"pairing"` | DM access control |
| `allowFrom` | `string[]` | — | E.164 phone numbers allowed to DM |
| `groupPolicy` | `"open" \| "allowlist" \| "disabled"` | `"disabled"` | Group access control |
| `groupAllowFrom` | `string[]` | — | Phones allowed to trigger in groups |
| `textChunkLimit` | `number` | `4000` | Max chars per message |
| `chunkMode` | `"length" \| "newline"` | `"length"` | How to split long messages |
| `mediaMaxMb` | `number` | `50` | Max inbound media size (MB) |
| `sendReadReceipts` | `boolean` | `true` | Send read receipts |
| `ackReaction` | `{emoji, direct, group}` | — | Acknowledgment emoji config |
| `debounceMs` | `number` | `0` | Batch rapid messages from same sender |
| `historyLimit` | `number` | `50` | Group history context limit |
| `selfChatMode` | `boolean` | `false` | Personal phone setup mode |

---

### 1.8 Key File Locations

| Function | File |
|---|---|
| Configuration schema | `src/config/types.whatsapp.ts` |
| Zod validation | `src/config/zod-schema.providers-whatsapp.ts` |
| Socket creation | `src/web/session.ts` |
| QR login | `src/web/login-qr.ts` |
| Auth store | `src/web/auth-store.ts` |
| Inbound monitoring | `src/web/inbound/monitor.ts` |
| Message extraction | `src/web/inbound/extract.ts` |
| Media download | `src/web/inbound/media.ts` |
| Send API | `src/web/inbound/send-api.ts` |
| Outbound messages | `src/web/outbound.ts` |
| Active listener | `src/web/active-listener.ts` |
| Channel monitoring | `src/web/auto-reply/monitor.ts` |
| Extension registration | `extensions/whatsapp/index.ts` |
| Channel plugin | `extensions/whatsapp/src/channel.ts` |

---

### 1.9 Baileys vs wacli — Gateway Layer vs Agent Skill Layer

OpenClaw uses **two separate tools** for WhatsApp, each at a different layer of the architecture:

```
┌──────────────────────────────────────────────────┐
│  Gateway (always running)                        │
│                                                  │
│  Baileys WebSocket ↔ WhatsApp servers            │
│  User sends msg → Agent receives in real-time    │
│  Agent replies  → Baileys sends back             │
│                                                  │
│  This is the CHANNEL — how you talk TO the agent │
└──────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────┐
│  Agent (during a session)                        │
│                                                  │
│  Agent decides to message someone on WhatsApp    │
│  → Calls wacli skill                             │
│  → Executes: wacli send text --to ...            │
│  → Returns result                                │
│                                                  │
│  This is a TOOL — how the agent acts ON WhatsApp │
└──────────────────────────────────────────────────┘
```

#### Baileys (`@whiskeysockets/baileys`) — The Gateway

- **Type:** NPM library (v7.0.0-rc.9, bundled with `npm install`)
- **Role:** Core WhatsApp channel plugin — real-time, always-on messaging
- **Connection:** Persistent WebSocket to WhatsApp servers
- **Direction:** Bidirectional (user ↔ agent)
- **Use case:** "User chats with agent via WhatsApp"
- **Code:** `src/web/`, `extensions/whatsapp/`
- **Credentials:** `~/.openclaw/credentials/whatsapp/<accountId>/creds.json`

When someone sends a WhatsApp message, Baileys receives it instantly via the socket event system and routes it to the agent. When the agent replies, Baileys sends it back through `sock.sendMessage()`.

#### wacli — The Agent Skill

- **Type:** Standalone Go CLI binary (`github.com/steipete/wacli`, separate install)
- **Role:** Agent skill for on-demand WhatsApp operations
- **Connection:** CLI calls (not persistent, not real-time)
- **Direction:** Agent → third party
- **Use case:** "Agent sends a message to someone on WhatsApp on your behalf"
- **Code:** `skills/wacli/SKILL.md` only (no source code in the repo)
- **Credentials:** `~/.wacli/` (completely separate from Baileys)
- **Install:** `brew install steipete/tap/wacli` or `go install github.com/steipete/wacli/cmd/wacli@latest`

Key wacli commands the agent can invoke:

```bash
wacli send text --to "+14155551212" --message "Hello!"    # send a message
wacli send file --to "+14155551212" --file /path/doc.pdf  # send a file
wacli chats list --limit 20 --query "name"                # find chats
wacli messages search "invoice" --after 2025-01-01        # search history
wacli history backfill --chat <jid> --requests 2          # pull old messages
```

#### Comparison Table

| | Baileys | wacli |
|---|---|---|
| **Type** | NPM library (bundled) | Go CLI binary (separate install) |
| **Role** | Gateway channel plugin | Agent skill/tool |
| **Connection** | Persistent WebSocket | On-demand CLI calls |
| **Real-time** | Yes | No |
| **Direction** | Bidirectional (user ↔ agent) | Agent → third party |
| **Use case** | User chats with agent via WhatsApp | Agent sends messages to others on your behalf |
| **Credentials** | `~/.openclaw/credentials/whatsapp/` | `~/.wacli/` |
| **Code location** | `src/web/`, `extensions/whatsapp/` | `skills/wacli/SKILL.md` |

**In short:** Baileys is how you talk **to** the agent. wacli is how the agent talks **to other people** on your behalf.

---

## Part 2: Slack

### 2.1 Packages & Protocol

**Primary libraries** (`package.json` lines 132-133):
- `@slack/bolt` v4.6.0 — Official Slack app framework (handles events, commands, Socket Mode)
- `@slack/web-api` v7.14.0 — Official Slack Web API client (REST calls)

These are Slack's **official SDKs**. The app supports two connection modes:

| Mode | Transport | Tokens Required | Public URL Needed? |
|---|---|---|---|
| **Socket Mode** (default) | WebSocket (outbound connection) | Bot token + App token | No |
| **HTTP Mode** | HTTP POST webhooks | Bot token + Signing secret | Yes |

---

### 2.2 Connection Flow — Socket Mode (Default)

```
Load botToken (xoxb-*) + appToken (xapp-*) from config/env
    ↓
new App({ token: botToken, appToken, socketMode: true })
    ↓
app.client.auth.test() → validate tokens, get bot user ID, team ID
    ↓
Register event handlers: app.event(), app.command()
    ↓
app.start() → opens WebSocket to Slack (outbound, no public URL needed)
    ↓
Slack pushes events via WebSocket → handlers process them
```

**File:** `src/slack/monitor/provider.ts` (lines 131-138)

```typescript
const app = new App({
  token: botToken,
  appToken,
  socketMode: true,
  clientOptions,
});
```

### 2.3 Connection Flow — HTTP Webhook Mode

```
Load botToken (xoxb-*) + signingSecret from config/env
    ↓
new HTTPReceiver({ signingSecret, endpoints: slackWebhookPath })
    ↓
new App({ token: botToken, receiver })
    ↓
app.client.auth.test() → validate tokens
    ↓
Register event handlers + HTTP routes
    ↓
Slack sends HTTP POST to webhook URL → receiver validates signature → handlers process
```

**File:** `src/slack/monitor/provider.ts` (lines 139-143)

```typescript
const receiver = new HTTPReceiver({
  signingSecret,
  endpoints: slackWebhookPath,
});
const app = new App({ token: botToken, receiver, clientOptions });
```

---

### 2.4 Authentication Flow

**Three token types:**

| Token | Format | Purpose |
|---|---|---|
| **Bot Token** | `xoxb-*` | API calls (send messages, read channels, etc.) |
| **App Token** | `xapp-*` | Socket Mode WebSocket connection |
| **User Token** (optional) | `xoxp-*` | User-like operations (elevated reads) |

**Token resolution strategy** (`extensions/slack/src/channel.ts` lines 37-52):

```typescript
function getTokenForOperation(account, operation: "read" | "write") {
  const userToken = account.config.userToken;
  const botToken = account.botToken;

  if (operation === "read") return userToken ?? botToken;   // Prefer user token
  if (!allowUserWrites)    return botToken;                  // Bot-only writes
  return botToken ?? userToken;                              // Fallback
}
```

**Validation** (`src/slack/monitor/provider.ts` lines 173-186):
1. Call `auth.test()` to validate bot token
2. Extract `user_id`, `team_id`, `api_app_id` from response
3. Validate app token's embedded API app ID matches bot token's API app ID

**Token sources:**
- Environment variables: `SLACK_BOT_TOKEN`, `SLACK_APP_TOKEN`
- Config file: `channels.slack.botToken`, `channels.slack.appToken`
- Multi-account: `channels.slack.accounts[accountId].botToken`, etc.

---

### 2.5 Slack Web API Methods Used

The codebase calls **20 distinct Slack Web API methods**:

#### Authentication

| Method | File:Line | Purpose |
|---|---|---|
| `auth.test()` | `provider.ts:174` | Validate token, get bot identity |

#### Messaging

| Method | File:Line | Purpose |
|---|---|---|
| `chat.postMessage()` | `send.ts:185-197` | Send messages to channels/DMs |
| `chat.update()` | `actions.ts:168-170` | Edit existing messages |
| `chat.delete()` | `actions.ts:181-183` | Delete messages |
| `chat.postEphemeral()` | `slash.ts:574` | Send ephemeral messages (visible to one user) |

#### File Uploads

| Method | File:Line | Purpose |
|---|---|---|
| `files.uploadV2()` | `send.ts:113` | Upload media files with optional caption |

#### Conversations

| Method | File:Line | Purpose |
|---|---|---|
| `conversations.open()` | `send.ts:82` | Open a DM channel with a user |
| `conversations.info()` | `monitor/context.ts:215` | Get channel metadata |
| `conversations.list()` | `resolve-channels.ts:52` | List workspace channels (paginated) |
| `conversations.history()` | `actions.ts:216` | Fetch channel message history |
| `conversations.replies()` | `actions.ts:200` | Get thread replies |

#### Users

| Method | File:Line | Purpose |
|---|---|---|
| `users.info()` | `actions.ts:230` | Get user profile |
| `users.list()` | `resolve-users.ts:67` | List workspace users (paginated) |

#### Reactions

| Method | File:Line | Purpose |
|---|---|---|
| `reactions.add()` | `actions.ts:77-81` | Add emoji reaction to a message |
| `reactions.remove()` | `actions.ts:91-95` | Remove emoji reaction |
| `reactions.get()` | `actions.ts:138-140` | Get reactions on a message |

#### Pins

| Method | File:Line | Purpose |
|---|---|---|
| `pins.add()` | `actions.ts:244` | Pin a message |
| `pins.remove()` | `actions.ts:253` | Unpin a message |
| `pins.list()` | `actions.ts:261` | List pinned items in a channel |

#### Emoji

| Method | File:Line | Purpose |
|---|---|---|
| `emoji.list()` | `actions.ts:235` | Get workspace custom emoji list |

---

### 2.6 Events API — Subscribed Events

Registered via Bolt's `app.event()` in `src/slack/monitor/events/`:

#### Message Events (`events/messages.ts`)
- `message` — New messages (includes subtypes: changed, deleted)
- `app_mention` — When the bot is @mentioned

#### Reaction Events (`events/reactions.ts`)
- `reaction_added` — Emoji reaction added to a message
- `reaction_removed` — Emoji reaction removed

#### Channel Events (`events/channels.ts`)
- `channel_created` — New channel created
- `channel_rename` — Channel renamed
- `channel_id_changed` — Channel ID migration

#### Member Events (`events/members.ts`)
- `member_joined_channel` — User joined a channel
- `member_left_channel` — User left a channel

#### Pin Events (`events/pins.ts`)
- `pin_added` — Message pinned
- `pin_removed` — Message unpinned

#### Slash Commands (`monitor/slash.ts`)
- Registered via `app.command()` — default command name: `/claw`
- Supports argument menus (interactive button-based selection)
- Responds with ephemeral or channel messages based on config

---

### 2.7 Inbound Message Handling

**File:** `src/slack/monitor/message-handler.ts`

```
Slack event received (via Socket Mode WebSocket or HTTP webhook)
    ↓
Deduplication: track seen message timestamps
    ↓
Thread resolver: fill in missing thread context
    ↓
Debouncer: group related messages by sender/channel/thread
    ↓
Prepare: extract sender info, channel info, text, files, mentions
    (src/slack/monitor/message-handler/prepare.ts)
    ↓
Access control: DM pairing, channel allowlists
    ↓
Normalize to MsgContext → route to auto-reply engine
```

**Debouncing:**
- Groups rapid messages from same sender in same channel/thread
- Skips debounce for control commands and file attachments
- Combines multiple messages with newlines

---

### 2.8 Outbound Message Handling

**File:** `src/slack/send.ts`

```
Agent produces response text/media
    ↓
Parse recipient: channel ID or user ID
    ↓
If user ID → conversations.open() to get DM channel
    ↓
Chunk text to Slack limit (default 4000 chars)
    ↓
If media → files.uploadV2() with initial_comment as caption
    ↓
For text chunks → chat.postMessage() with optional thread_ts
    ↓
Returns message timestamp(s)
```

**Threading:** All messages support optional `thread_ts` parameter for threaded replies.

---

### 2.9 Retry Strategy

**File:** `src/slack/client.ts` (lines 3-16)

| Setting | Value |
|---|---|
| Max retries | 2 |
| Base timeout | 500ms |
| Multiplier | 2x (exponential backoff) |
| Max timeout | 3000ms |
| Randomization | Enabled |

---

### 2.10 Socket Mode vs HTTP Mode Comparison

| Aspect | Socket Mode | HTTP Mode |
|---|---|---|
| **Tokens required** | Bot token + App token | Bot token + Signing secret |
| **Connection type** | WebSocket (push) | HTTP POST (pull) |
| **Network requirement** | Outbound only | Publicly accessible |
| **Webhook URL** | Not needed | Required |
| **Default** | Yes (`mode: "socket"`) | No (`mode: "http"`) |
| **Config key** | `channels.slack.appToken` | `channels.slack.signingSecret` |
| **Best for** | Closed networks, local dev | Cloud, public servers |
| **Connection initiated by** | App | Slack |

---

### 2.11 Key File Locations

| Function | File |
|---|---|
| Extension registration | `extensions/slack/src/channel.ts` |
| Monitor/provider | `src/slack/monitor/provider.ts` |
| Client setup | `src/slack/client.ts` |
| Message handler | `src/slack/monitor/message-handler.ts` |
| Message preparation | `src/slack/monitor/message-handler/prepare.ts` |
| Event registration | `src/slack/monitor/events.ts` |
| Slash commands | `src/slack/monitor/slash.ts` |
| HTTP webhook routes | `src/slack/http/index.ts` |
| Outbound messaging | `src/slack/send.ts` |
| User resolution | `src/slack/resolve-users.ts` |
| Channel resolution | `src/slack/resolve-channels.ts` |
| Message actions | `src/slack/actions.ts` |
| Media handling | `src/slack/monitor/media.ts` |
| Threading context | `src/slack/threading-tool-context.ts` |
| Directory (live) | `src/slack/directory-live.ts` |
