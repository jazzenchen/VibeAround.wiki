# Product Surfaces

VibeAround is intentionally multi-surface. The same Rust runtime is reachable from:

- A **desktop app** (Tauri) for setup and service management
- A **web dashboard** that hosts the Web Terminal, Live Preview, and Web Chat
- **IM channel plugins** (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot)

The two surfaces that matter most in day-to-day use are **any IM app** and the **Web Terminal** — both give you full access to the same local agent and the same workspace. Pick the one that fits the moment.

## Desktop app (Tauri)

Primary control surface for setup and runtime management. It does not replace the daily-work surfaces; it's the place you install plugins, manage credentials, and watch services.

### Onboarding tab

Shown on first launch. Walks through:

- Enabling agents and picking a default (Claude Code, Codex CLI, Cursor CLI, Gemini CLI, Kiro CLI, Qwen Code, OpenCode)
- Configuring channel plugins (each has its own auth flow: bot tokens, app credentials, QR login)
- Picking a tunnel provider (ngrok, localtunnel, Cloudflare) or choosing "None"
- Reviewing workspace configuration

### Services tab

Default view after onboarding. Shows the running state of all services: agents, channel plugins, tunnel, preview. Each service displays status and can be started/stopped/monitored from here.

### Workspaces tab

Manage workspace directories used by agents:

- View all configured workspaces (built-in and user-added)
- Add new workspace paths
- Remove workspaces
- Set the default workspace

The `workspaces` array and `default_workspace` field in `settings.json` are written through this tab.

### System tray

The desktop app places an icon in the system tray for quick actions (open dashboard, toggle tunnel, etc.) without opening the full window.

## Web dashboard

Served at `http://127.0.0.1:12358`. When a tunnel is configured, also reachable from a public URL (see [Tunnel Configuration](Tunnel-Configuration)) behind the pairing-code auth layer ([Authentication](Authentication)).

### Web Terminal

A full shell in the browser with:

- Standard xterm-compatible rendering
- An on-screen command pad on mobile for one-tap `ESC`, `Ctrl`, arrow keys, tab, etc. — useful when working from a phone
- Optional tmux integration — pair with tmux and your sessions stay alive after you close the browser

See [Tmux Guide](Tmux-Guide) for the tmux side of things.

### Live Preview

Dev servers and rendered Markdown/HTML get short-lived shareable URLs. Agents start previews through the MCP endpoint; the runtime proxies traffic through a signed URL, so the link opens on your phone or any browser.

### Web Chat

An interactive chat surface for the active agent, with streaming output, thinking blocks, and tool-use display. Useful as a desktop-side alternative to DMing the agent from IM.

## IM channels

Each IM channel is a standalone Node.js plugin built with [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk).

### Plugin model

Each plugin:

- Lives in its own GitHub repo under `jazzenchen/`
- Communicates with the Rust host via ACP over stdio
- Uses `BlockRenderer` from the SDK to convert agent output into platform-appropriate messages
- Serializes delivery through `sendChain` for correct ordering
- Declares its capabilities (message editing, interactive cards, reactions, media) in `plugin.json`

### Channel matrix

| Channel | Auth | DM | File/Image | Streaming edits | Status |
|---|---|---|---|---|---|
| Telegram | Bot token | ✅ | ✅ | ✅ | Working |
| Feishu / Lark | App credentials | ✅ | ✅ | ✅ (card updates) | Working |
| Discord | Bot token | ✅ | ✅ | ✅ | Working |
| Slack | Bot + App token | ✅ | ✅ | ✅ | Working |
| WeChat | QR code login | ✅ | ✅ | ❌ (send-only) | Working |
| DingTalk | AppKey + Secret | ✅ | ✅ | ✅ | Working |
| WeCom | Bot ID + Secret | ✅ | ✅ | ✅ | Working |
| QQ Bot | App ID + Token | ✅ | ✅ | ❌ (send-only) | Working |
| WhatsApp | Pairing code | ✅ | ✅ | ❌ | Blocked upstream |

### Capabilities

Different platforms surface different capabilities:

- **Streaming edits** — Telegram, Discord, Slack, DingTalk, WeCom update messages in place as the agent streams
- **Interactive cards** — Feishu uses V2 card messages that update in place for richer display
- **Send-only** — WeChat and QQ Bot send complete messages without in-place edits

## Mobile

The web dashboard is responsive and works on mobile browsers. When accessed via a tunnel URL (with pairing-code auth), it's a mobile-friendly interface for Web Terminal, Live Preview, and Web Chat. There is no separate native mobile app — the browser surface covers the use case, and IM apps handle the chat-style flow.

## Related pages

- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Tmux Guide](Tmux-Guide)
