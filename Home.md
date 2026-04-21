# VibeAround Wiki

VibeAround gives you two ways to reach your local AI coding agent (Claude Code, Codex, Cursor, Gemini CLI…) from anywhere: chat with it from your daily IM (Telegram, Slack, Feishu, Discord…), or open a browser-based web terminal compatible with tmux. Same agent, same workspace — whichever surface fits the moment.

The desktop app is a lightweight all-in-one Tauri build that handles setup, credentials, and service management through a GUI. Agents and IM channels are both plugins you can enable on demand.

## Feature highlights

- **Chat with your local agent from any IM** — full coding flow (write code, run commands, spin up servers) through a chat bubble in Telegram, Slack, Feishu, Discord, WeChat, DingTalk, WeCom, or QQ
- **Browser-based web terminal** — full shell with an on-screen command pad for mobile and optional tmux integration for sessions that outlive the browser
- **Bidirectional session handover** — `/handover` in terminal, `/pickup <code>` in IM — context carries across
- **Agent switching mid-conversation** — `/switch claude`, `/switch codex`, etc. No VibeAround restart needed
- **Live preview** — share dev servers and rendered Markdown/HTML through short-lived tunnel URLs
- **Built-in tunnels** — ngrok, localtunnel, and Cloudflare backends get your web surfaces off localhost without extra tooling
- **Pairing-code auth** — tunneled web terminal and preview URLs are gated by a pairing code, so public URLs stay yours
- **Multi-agent, multi-channel concurrency** — Claude on Telegram and Codex on Slack at the same time, independent routes and sessions
- **Skill + MCP auto-injection** — each enabled agent gets VibeAround's skills and MCP endpoint written into its global config on startup

## Wiki pages

| Page | Description |
|---|---|
| [Setup Guide](Setup-Guide) | Install prerequisites, build, and first-run onboarding |
| [Product Surfaces](Product-Surfaces) | Desktop app, web dashboard, web terminal, and IM channels |
| [Supported Agents](Supported-Agents) | Agent matrix, ACP transport, handover support |
| [Channel Plugins](Channel-Plugins) | Plugin architecture, SDK, per-channel details |
| [Channel Configuration](Channel-Configuration) | How to configure each channel in settings.json |
| [Configuration Model](Configuration-Model) | Full settings.json reference |
| [Tunnel Configuration](Tunnel-Configuration) | ngrok, localtunnel, Cloudflare, and None |
| [Authentication](Authentication) | Pairing-code flow that protects tunneled web surfaces |
| [Architecture](Architecture) | Rust runtime, ACP hub, channels, previews, tunnels, PTY |
| [Operational Semantics](Operational-Semantics) | Session lifecycle, routing, handover, switch |
| [Build and Packaging](Build-and-Packaging) | Build steps, packaging, cross-platform status |
| [Tmux Guide](Tmux-Guide) | Optional tmux integration for the web terminal |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common issues, known limitations, fixes |

## Known limitations

- **macOS-only prebuilt binaries** — the codebase builds on Linux and Windows, but only macOS DMGs ship today. Contributions for cross-platform CI are welcome
- **WhatsApp plugin blocked upstream** — Baileys v7 device linking is broken ([WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)); plugin code is ready, pairing does not complete
- **Session persistence** — agent sessions live in memory and are lost on VibeAround restart
- **Agent switch resets context** — `/switch` spawns a fresh agent, prior context is not transferred

## Chinese pages

- [Wiki 首页](Home-CN)
- [安装与运行指南](Setup-Guide-CN)
- [产品入口说明](Product-Surfaces-CN)
- [支持的 Agent](Supported-Agents-CN)
- [频道插件](Channel-Plugins-CN)
- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [构建与打包](Build-and-Packaging-CN)
- [Tmux 指南](Tmux-Guide-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
