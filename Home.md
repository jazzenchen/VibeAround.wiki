# VibeAround Wiki

VibeAround lets you reach your local AI coding agent (Claude Code, Codex, Cursor, Gemini CLI...) from the surfaces you already use: a desktop control app, a browser dashboard with a full terminal, and IM channels such as Telegram, Slack, Feishu, Discord, WeChat, DingTalk, WeCom, and QQ Bot. Same runtime, same workspace, different doors into it.

The desktop app is a lightweight Tauri build that handles onboarding, model profiles, credentials, workspaces, tunnels, local API proxy routes, and service management through a GUI. Agents and IM channels are registry-driven integrations you enable on demand.

## Feature highlights

- **Chat with your local agent from any IM** — full coding flow (write code, run commands, spin up servers) through a chat bubble in Telegram, Slack, Feishu, Discord, WeChat, DingTalk, WeCom, or QQ
- **Browser-based web dashboard** — Web Terminal, Web Chat, Live Preview, terminal tabs, agent launches with model profiles, and mobile command controls under `/va/`
- **Agent Launch and model profiles** — launch supported agent CLIs directly or with provider credentials from Moonshot/Kimi, DeepSeek, OpenRouter, MiniMax, Z.AI/GLM, Gemini, Azure OpenAI, or a custom endpoint
- **Local API proxy for compatible clients** — expose profile-specific local endpoints for Codex and other OpenAI-compatible clients, including provider-specific translation for DeepSeek
- **Bidirectional session handover** — `/handover` in terminal, `/pickup <code>` in IM — context carries across
- **Agent switching mid-conversation** — `/switch claude`, `/switch codex`, etc. No VibeAround restart needed
- **Live preview** — share dev servers and rendered Markdown/HTML through short-lived tunnel URLs
- **Built-in tunnels** — ngrok, localtunnel, and Cloudflare backends get your web surfaces off localhost without extra tooling
- **Pairing-code auth for public URLs** — localhost and `127.0.0.1` are trusted; tunneled URLs require pairing
- **Multi-agent, multi-channel concurrency** — Claude on Telegram and Codex on Slack at the same time, independent routes and sessions
- **Skill + MCP auto-injection** — each enabled agent gets VibeAround's skills and MCP endpoint written into its global config on startup

## Wiki pages

| Page | Description |
|---|---|
| [Setup Guide](Setup-Guide) | Install prerequisites, build, and first-run onboarding |
| [Product Surfaces](Product-Surfaces) | Desktop app, web dashboard, web terminal, and IM channels |
| [Supported Agents](Supported-Agents) | Agent matrix, ACP transport, handover support |
| [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch) | How to fill model profile fields, choose API types, and set Agent Launch defaults |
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

## Current distribution

Latest release: [VibeAround v0.5.5](https://github.com/jazzenchen/VibeAround/releases/tag/v0.5.5)

| Platform | Package |
|---|---|
| macOS Apple Silicon | [DMG](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_arm64.dmg) |
| Windows x64 | [Setup EXE](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64-setup.exe), [MSI](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64_en-US.msi), [portable ZIP](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround-win-0.5.5-portable.zip) |
| Linux x64 | [AppImage](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.AppImage), [deb](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.deb) |
| Source builds | Supported on macOS, Windows, and Linux with Rust, Bun, and Node.js |

## Known limitations

- **macOS Intel is source-build only for now** — the published macOS DMG is Apple Silicon
- **Linux terminal launch depends on the desktop environment** — Agent Launch tries `xdg-terminal-exec`, `x-terminal-emulator`, and common terminals such as GNOME Terminal, Konsole, XFCE Terminal, xterm, Kitty, Alacritty, and WezTerm
- **Session persistence** — agent sessions live in memory and are lost on VibeAround restart
- **Agent switch resets context** — `/switch` spawns a fresh agent, prior context is not transferred
- **Public web access needs a tunnel and pairing** — local `localhost` / `127.0.0.1` access is trusted; public tunnel hostnames are paired per browser

## Chinese pages

- [Wiki 首页](Home-CN)
- [安装与运行指南](Setup-Guide-CN)
- [产品入口说明](Product-Surfaces-CN)
- [支持的 Agent](Supported-Agents-CN)
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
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
