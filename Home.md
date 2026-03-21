# VibeAround Wiki

This wiki is the primary technical manual for VibeAround. It is organized for two reading modes:

- product understanding
- system setup and operations

If you are new to the project, start with the overview pages first and then move into setup, architecture, and operations.

## Recommended reading order

### English

- [Setup Guide](Setup-Guide) — install, configure, and launch the system
- [Product Surfaces](Product-Surfaces) — understand the desktop app, web dashboard, and IM channels
- [Architecture](Architecture) — understand the hub-based runtime model
- [Configuration Model](Configuration-Model) — understand `settings.json`, plugin paths, and configuration domains
- [Supported Agents](Supported-Agents) — understand agent availability, defaults, switching, and selection semantics
- [Operational Semantics](Operational-Semantics) — understand session behavior, busy state, agent switching, and channel behavior
- [Channel Configuration](Channel-Configuration) — configure Telegram and Feishu plugins
- [Tunnel Configuration](Tunnel-Configuration) — configure public access to the web dashboard
- [tmux Guide](Tmux-Guide) — use persistent terminal sessions across devices
- [Build and Packaging](Build-and-Packaging) — build desktop, web, server, and tray targets
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting) — common questions and first-pass debugging

### 简体中文

- [安装与运行指南](Setup-Guide-CN)
- [产品入口说明](Product-Surfaces-CN)
- [架构说明](Architecture-CN)
- [配置模型](Configuration-Model-CN)
- [支持的智能体](Supported-Agents-CN)
- [运行语义](Operational-Semantics-CN)
- [Channel 配置指南](Channel-Configuration-CN)
- [Tunnel 配置指南](Tunnel-Configuration-CN)
- [tmux 使用指南](Tmux-Guide-CN)
- [构建与打包](Build-and-Packaging-CN)
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting-CN)

## Runtime conventions

Core runtime conventions used across the project:

- active user configuration: `~/.vibearound/settings.json`
- channel plugin location: `~/.vibearound/plugins/<channel>/dist/main.js`
- product surfaces share one runtime model

## Official channel plugin repositories

- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)
- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
