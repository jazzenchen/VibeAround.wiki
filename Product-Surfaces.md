# Product Surfaces

VibeAround is intentionally multi-surface. The same Rust runtime is accessible from a desktop app, a web dashboard, and IM channel plugins. Each surface is designed for a different usage context.

## Desktop app (Tauri)

The desktop app is the primary control surface for setup and runtime management. It has three main tabs:

### Onboarding tab

Shown on first launch. Walks through:

- Selecting which agents to enable and choosing a default
- Configuring channel plugins (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot) with their respective auth flows
- Choosing a tunnel provider or selecting "None" to disable tunneling
- Reviewing workspace configuration

### Services tab

After onboarding, this is the default view. It shows the running state of all services: agents, channel plugins, and the tunnel. Each service displays its status and can be monitored from here.

### Workspaces tab

Manage workspace directories used by agents:

- View all configured workspaces (built-in and user-added)
- Add new workspace paths
- Remove workspaces
- Set the default workspace

The `workspaces` array and `default_workspace` field in `settings.json` are updated through this tab.

### System tray

The desktop app places an icon in the system tray for quick actions without opening the full window.

## Web dashboard

The main daily workspace, served at `http://127.0.0.1:12358`.

Features:

- **Terminals** -- full terminal sessions in the browser
- **Tmux sessions** -- tmux-style session management (see [Tmux Guide](Tmux-Guide))
- **Agent chat** -- interactive chat with the active agent, with streaming output, tool use display, and thinking blocks
- **Agent switching** -- switch between all 7 available agents per session
- **Live Preview** -- agents can generate preview pages accessible from the dashboard:
  - *Server preview*: agents call the `preview` MCP tool to expose a local dev server. The dashboard wraps it in an iframe page with a toolbar showing the page title, port number, a countdown timer, and a refresh button. A reverse proxy routes traffic to `localhost`.
  - *Markdown preview*: agents call the `md_preview` MCP tool to render a GitHub-style markdown page with a toolbar showing the title, workspace and filename, and a countdown timer.
  - Preview URLs expire after 5 minutes.
  - When a tunnel is configured, preview URLs are accessible remotely, including from mobile devices.
  - Agents proactively offer a preview after building a web app or creating markdown content.

The web dashboard is the surface exposed by tunnel providers when remote access is configured.

## IM channels

IM channels provide remote access to agents from messaging platforms. Each channel is implemented as a standalone Node.js plugin built with [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk).

### Plugin model

Each plugin:

- Lives in its own GitHub repo under `jazzenchen/`
- Communicates with the Rust host via ACP over stdio
- Uses `BlockRenderer` from the SDK to convert agent output into platform-appropriate messages
- Serializes message delivery through `sendChain` for correct ordering
- Declares its capabilities (message editing, interactive cards, reactions, media) in `plugin.json`

### Available channels

| Channel | Auth | Message editing | Notes | Status |
|---|---|---|---|---|
| Telegram | Bot token | Yes (streaming edits) | | Working |
| Feishu / Lark | App credentials | Yes (interactive cards) | | Working |
| Discord | Bot token | Yes (streaming edits) | | Working |
| Slack | Bot token | Yes (streaming via Block Kit) | Uses `/va` command prefix | Working |
| WeChat | QR code login | No (send-only) | | Working |
| DingTalk | App credentials | Yes (streaming markdown) | Supports image input | Working |
| WeCom | App credentials | Yes (streaming markdown) | | Working |
| QQ Bot | Bot credentials | No (basic text) | No streaming | Working |

### Capabilities

Different platforms expose different capabilities:

- **Streaming edits** -- Telegram and Discord update messages in place as the agent streams output
- **Interactive cards** -- Feishu uses card-based message formats for richer display
- **Streaming via Block Kit** -- Slack uses Block Kit for structured streaming output
- **Streaming markdown** -- DingTalk and WeCom stream markdown-formatted messages
- **Send-only** -- WeChat sends complete messages without in-place editing
- **Basic text** -- QQ Bot sends plain text messages without streaming

## Mobile

The web dashboard is responsive and works on mobile browsers. When accessed via a tunnel URL, it provides a mobile-friendly interface for agent chat and terminal sessions. There is no separate native mobile app.

## Related pages

- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Tmux Guide](Tmux-Guide)
