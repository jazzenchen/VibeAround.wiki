# VibeAround Wiki

VibeAround 让你从熟悉的入口访问本地 AI 编程 Agent（Claude Code、Codex、Cursor、Gemini CLI...）：桌面控制台、带完整终端的浏览器控制台，以及 Telegram、Slack、飞书、Discord、微信、钉钉、企业微信、QQ 频道等 IM。底层是同一个 runtime、同一个 workspace，只是入口不同。

桌面应用是一个基于 Tauri 的轻量应用，负责引导、model profile、凭证、工作空间、隧道、本地 API proxy 路由与服务管理。Agent 和 IM 频道都通过注册表驱动，按需启用。

## 核心能力

- **在任意 IM 里和本地 Agent 对话** — 在 Telegram、Slack、飞书、Discord、微信、钉钉、企业微信、QQ 频道里直接 DM，即可完成写代码、执行命令、启动服务等完整编程流程
- **浏览器 Web 控制台** — `/va/` 下包含 Web Terminal、Web Chat、实时预览、终端标签、带 model profile 的 Agent Launch 与移动端命令面板
- **Agent Launch 与 model profile** — 可直接启动 Agent CLI，也可带 Moonshot/Kimi、DeepSeek、OpenRouter、MiniMax、Z.AI/GLM、Gemini、Azure OpenAI 或自定义 endpoint 的凭证启动
- **兼容客户端的本地 API proxy** — 为 Codex 和其他 OpenAI-compatible 客户端提供按 profile 生成的本地 endpoint，并包含 DeepSeek 等 provider 的特殊转译
- **双向会话接力** — 终端中执行 `/handover`，在 IM 中执行 `/pickup <code>`，上下文随会话一起迁移
- **对话中途切换 Agent** — `/switch claude`、`/switch codex` 等，无需重启 VibeAround
- **实时预览** — 将开发服务器或渲染后的 Markdown/HTML 通过短时效链接分享
- **内置隧道** — ngrok、localtunnel、Cloudflare 三种后端，免额外工具就能让 Web 入口走出 localhost
- **公网 URL 配对码认证** — `localhost` / `127.0.0.1` 本地访问直接信任；隧道 URL 需要配对
- **多 Agent / 多频道并发** — Claude 运行在 Telegram、Codex 运行在 Slack 可同时进行，路由与会话相互独立
- **Skill + MCP 自动注入** — 启动时将 VibeAround 的 Skill 与 MCP 端点写入已启用 Agent 的全局配置

## Wiki 页面

| 页面 | 说明 |
|---|---|
| [安装指南](Setup-Guide-CN) | 环境依赖、构建与首次引导 |
| [产品入口](Product-Surfaces-CN) | 桌面应用、Web 控制台、Web Terminal、IM 频道 |
| [支持的 Agent](Supported-Agents-CN) | Agent 矩阵、ACP 传输方式、会话接力支持情况 |
| [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN) | model profile 字段填写、API type 选择与 Agent Launch 默认项 |
| [频道插件](Channel-Plugins-CN) | 插件架构、SDK、每个频道的实现细节 |
| [频道配置](Channel-Configuration-CN) | 在 settings.json 中配置各频道 |
| [配置模型](Configuration-Model-CN) | settings.json 完整参考 |
| [隧道配置](Tunnel-Configuration-CN) | ngrok、localtunnel、Cloudflare、None |
| [认证与访问控制](Authentication-CN) | 保护隧道暴露 Web 入口的配对码流程 |
| [架构说明](Architecture-CN) | Rust runtime、ACP hub、channels、previews、tunnels、PTY |
| [运行语义](Operational-Semantics-CN) | 会话生命周期、路由、接力、切换 |
| [构建与打包](Build-and-Packaging-CN) | 构建步骤、打包、跨平台状态 |
| [Tmux 指南](Tmux-Guide-CN) | Web Terminal 的可选 tmux 集成 |
| [FAQ 和故障排除](FAQ-and-Troubleshooting-CN) | 常见问题、已知限制、修复方案 |

## 当前分发

最新版本：[VibeAround v0.5.5](https://github.com/jazzenchen/VibeAround/releases/tag/v0.5.5)

| 平台 | 包 |
|---|---|
| macOS Apple Silicon | [DMG](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_arm64.dmg) |
| Windows x64 | [Setup EXE](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64-setup.exe)、[MSI](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64_en-US.msi)、[免安装 ZIP](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround-win-0.5.5-portable.zip) |
| Linux x64 | [AppImage](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.AppImage)、[deb](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.deb) |
| 源码构建 | macOS、Windows、Linux 均可用 Rust、Bun、Node.js 从源码运行 |

## 已知限制

- **macOS Intel 目前需要源码构建** — 公开发布的 macOS DMG 是 Apple Silicon 版本
- **Linux 终端拉起取决于桌面环境** — Agent Launch 会尝试 `xdg-terminal-exec`、`x-terminal-emulator`，以及 GNOME Terminal、Konsole、XFCE Terminal、xterm、Kitty、Alacritty、WezTerm 等常见终端
- **会话不持久化** — Agent 会话保存在内存中，VibeAround 重启后丢失
- **切换 Agent 会重置上下文** — `/switch` 会启动全新的 Agent，旧上下文不会传递
- **公网 Web 访问需要隧道与配对** — 本地 `localhost` / `127.0.0.1` 访问直接信任；公网隧道域名按浏览器配对

## English pages

- [Wiki Home](Home)
- [Setup Guide](Setup-Guide)
- [Product Surfaces](Product-Surfaces)
- [Supported Agents](Supported-Agents)
- [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch)
- [Channel Plugins](Channel-Plugins)
- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Build and Packaging](Build-and-Packaging)
- [Tmux Guide](Tmux-Guide)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
