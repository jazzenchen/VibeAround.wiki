# Product Surfaces

VibeAround is intentionally multi-surface. The same Rust runtime is reachable from:

- A **desktop app** (Tauri) for setup and service management
- A **web dashboard** that hosts the Web Terminal, Web Chat, Live Preview, and agent launches with model profiles
- **IM channel plugins** (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot)

The two surfaces that matter most in day-to-day use are **any IM app** and the **Web Terminal** — both give you full access to the same local agent and the same workspace. Pick the one that fits the moment.

## Desktop app (Tauri)

Primary control surface for setup and runtime management. It does not replace the daily-work surfaces; it is where you create profiles, launch CLIs, manage credentials, and watch services.

### Onboarding

Shown on first launch. Walks through:

- Choosing which goals to configure first: coding agent launch, IM integration, tunnel, or any combination. Skipped flows can be configured later from the desktop app.
- Enabling agents and picking a default (Claude Code, Codex CLI, Cursor CLI, Gemini CLI, Kiro CLI, Qwen Code, OpenCode)
- Creating optional model profiles for Agent Launch
- Configuring channel plugins (each has its own auth flow: bot tokens, app credentials, QR login)
- Picking a tunnel provider (ngrok, localtunnel, Cloudflare) or choosing "None"
- Reviewing workspace configuration

### Launch tab

Day-to-day desktop launch surface:

- Directly launch supported CLIs from the configured workspace
- Save model profiles for providers such as Moonshot/Kimi, DeepSeek, OpenRouter, MiniMax, Z.AI/GLM, Gemini, Azure OpenAI, or custom endpoints
- Pick which model profile should be the Agent Launch default for each supported agent
- Choose the terminal app used for launch where supported (Terminal.app / iTerm2 on macOS, PowerShell on Windows, and common Linux terminals)
- Copy local API proxy settings for manually configured clients

Model-profile agent launch targets currently cover Claude Code, Codex, Gemini CLI, and OpenCode, depending on the provider API shape. Proxy-backed profile routes currently focus on Claude Code and Codex.

See [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch) for model profile fields, provider compatibility, and manual JSON examples.

### Status tab

Shows the running state of agents, channel plugins, and tunnel services. Use it to monitor connection state and refresh runtime status.

### Previews tab

Lists active Live Preview sessions created by agents or MCP tools, so you can reopen or inspect preview URLs from the desktop app.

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

The packaged app serves the dashboard at `http://127.0.0.1:12358/va/`. When editing the web frontend in development, Vite serves the same dashboard at `http://127.0.0.1:5180/va/` and proxies to the backend on `12358`.

When a tunnel is configured, the dashboard is also reachable from a public URL (see [Tunnel Configuration](Tunnel-Configuration)) behind the pairing-code auth layer ([Authentication](Authentication)). Localhost, `127.0.0.1`, and `::1` are trusted without pairing.

### Web Terminal

A full shell in the browser with:

- Standard xterm-compatible rendering
- An on-screen command pad on mobile for one-tap `ESC`, `Ctrl`, arrow keys, tab, etc. — useful when working from a phone
- Optional tmux integration — pair with tmux and your sessions stay alive after you close the browser
- Direct agent launch with configured CLIs and saved model profiles into browser PTY sessions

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

### Capabilities

Different platforms surface different capabilities:

- **Streaming edits** — Telegram, Discord, Slack, DingTalk, WeCom update messages in place as the agent streams
- **Interactive cards** — Feishu uses V2 card messages that update in place for richer display
- **Send-only** — WeChat and QQ Bot send complete messages without in-place edits

## Mobile

The web dashboard is responsive and works on mobile browsers. When accessed via a tunnel URL (with pairing-code auth), it is a mobile-friendly interface for Web Terminal, Live Preview, and Web Chat. There is no separate native mobile app — the browser surface covers the terminal/preview use case, and IM apps handle the chat-style flow.

## Related pages

- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
- [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Tmux Guide](Tmux-Guide)
