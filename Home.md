# VibeAround Wiki

VibeAround is a unified runtime for AI coding agents. Start a session with Claude Code on your laptop, hand it off to Feishu from your phone, switch to Codex mid-conversation, and come back to the terminal -- all on the same session.

It connects 7 real agents (Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, OpenCode) to every surface you use -- desktop, browser, and 8 IM channels (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot). All agents communicate via [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) over stdio.

## Feature highlights

- **Session handover** -- hand off a coding session to any IM channel and continue on your phone *(supports Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code)*
- **Agent switching** -- `/switch claude`, `/switch codex`, `/switch gemini` mid-conversation from any channel
- **Live preview** -- `preview` and `md_preview` MCP tools let agents launch and inspect live web previews and rendered Markdown directly from the session
- **Skills + MCP auto-integration** -- skills and MCP server configs are synced on every startup with version tracking; agents gain new tools automatically
- **Bearer-token auth** -- secure tunnel-exposed dashboards with bearer-token authentication
- **Web dashboard** at `localhost:12358` with terminals, tmux sessions, and agent chat
- **Desktop app** (Tauri 2) with onboarding wizard, service monitoring, and workspace management
- **8 IM channel plugins** -- Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot -- each built with the [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)
- **Multi-skill deployment** -- deploy and run multiple skills side by side in a single session
- **Multi-workspace system** to manage project folders, set defaults, and add custom paths
- **Tunnel access** via Cloudflare Tunnel, Ngrok, Localtunnel, or no tunnel at all
- **Port deny-list** -- prevent agents from binding to reserved ports
- **IPv4/IPv6 proxy fallback** -- automatic fallback between IPv4 and IPv6 for proxy connections
- **Auto-install** -- npm-based ACP agents are installed automatically on first use
- **Environment probe** -- probes your login shell for API keys and PATH (NVM, volta, homebrew, etc.)

## Wiki pages

| Page | Description |
|---|---|
| [Setup Guide](Setup-Guide) | Install prerequisites, build, and first run |
| [Product Surfaces](Product-Surfaces) | Desktop app, web dashboard, and IM channels |
| [Channel Plugins](Channel-Plugins) | Plugin architecture, SDK, and per-channel details |
| [Channel Configuration](Channel-Configuration) | How to configure each channel in settings.json |
| [Configuration Model](Configuration-Model) | Full settings.json reference |
| [Supported Agents](Supported-Agents) | Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, OpenCode |
| [Tunnel Configuration](Tunnel-Configuration) | Cloudflare, Ngrok, Localtunnel, and None |
| [Architecture](Architecture) | Runtime, ACP hub, agent factory, PTY manager |
| [Operational Semantics](Operational-Semantics) | Session lifecycle, routing, and state |
| [Build and Packaging](Build-and-Packaging) | Build steps and packaging details |
| [Tmux Guide](Tmux-Guide) | Terminal multiplexer integration |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common issues, known limitations, and fixes |

## Known issues

- **WhatsApp plugin** -- Baileys v7 device linking is broken upstream ([WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)); the plugin code is ready but pairing does not work
- **Tunnel authentication** -- bearer-token auth is available but must be explicitly enabled
- **Apple Silicon only** -- release DMGs are aarch64 only; Intel Macs must build from source
- **Session persistence** -- agent sessions are in-memory and lost on restart
- **Daemon restart** -- in-flight prompts may be dropped when the daemon restarts (e.g. after re-running onboarding)

## Chinese pages

- [安装与运行指南](Setup-Guide-CN)
- [产品入口说明](Product-Surfaces-CN)
- [频道插件](Channel-Plugins-CN)
- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [支持的智能体](Supported-Agents-CN)
- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [构建与打包](Build-and-Packaging-CN)
- [Tmux 指南](Tmux-Guide-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
- [隧道配置](Tunnel-Configuration-CN)
