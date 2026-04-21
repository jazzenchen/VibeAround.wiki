# VibeAround Wiki

VibeAround 为本地 AI 编程 Agent（Claude Code、Codex、Cursor、Gemini CLI…）提供两种远程访问方式：在常用 IM（Telegram、Slack、飞书、Discord…）中直接对话，或通过浏览器打开 Web Terminal（可搭配 tmux）。访问的始终是同一个 Agent、同一个 workspace — 按场景选择最合适的方式。

桌面应用是一个基于 Tauri 的轻量单体应用，提供图形化的安装、凭证管理与服务管理。Agent 和 IM 频道均以插件形式按需启用。

## 核心能力

- **在任意 IM 里和本地 Agent 对话** — 在 Telegram、Slack、飞书、Discord、微信、钉钉、企业微信、QQ 频道里直接 DM，即可完成写代码、执行命令、启动服务等完整编程流程
- **浏览器 Web Terminal** — 完整的 shell 能力，移动端内置命令面板，可选搭配 tmux 让会话在关闭浏览器后依然保留
- **双向会话接力** — 终端中执行 `/handover`，在 IM 中执行 `/pickup <code>`，上下文随会话一起迁移
- **对话中途切换 Agent** — `/switch claude`、`/switch codex` 等，无需重启 VibeAround
- **实时预览** — 将开发服务器或渲染后的 Markdown/HTML 通过短时效链接分享
- **内置隧道** — ngrok、localtunnel、Cloudflare 三种后端，免额外工具就能让 Web 入口走出 localhost
- **配对码认证** — 通过隧道暴露的 Web Terminal 和实时预览均由配对码保护，公网 URL 仍然只属于你
- **多 Agent / 多频道并发** — Claude 运行在 Telegram、Codex 运行在 Slack 可同时进行，路由与会话相互独立
- **Skill + MCP 自动注入** — 启动时将 VibeAround 的 Skill 与 MCP 端点写入已启用 Agent 的全局配置

## Wiki 页面

| 页面 | 说明 |
|---|---|
| [安装指南](Setup-Guide-CN) | 环境依赖、构建与首次引导 |
| [产品入口](Product-Surfaces-CN) | 桌面应用、Web 控制台、Web Terminal、IM 频道 |
| [支持的 Agent](Supported-Agents-CN) | Agent 矩阵、ACP 传输方式、会话接力支持情况 |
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

## 已知限制

- **预编译版本仅 macOS** — 代码库支持在 Linux 和 Windows 上构建，但目前只发布 macOS DMG。欢迎贡献跨平台 CI
- **WhatsApp 插件被上游阻塞** — Baileys v7 设备配对存在上游 Bug（[WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)），插件代码已完成但无法完成配对
- **会话不持久化** — Agent 会话保存在内存中，VibeAround 重启后丢失
- **切换 Agent 会重置上下文** — `/switch` 会启动全新的 Agent，旧上下文不会传递

## English pages

- [Wiki Home](Home)
- [Setup Guide](Setup-Guide)
- [Product Surfaces](Product-Surfaces)
- [Supported Agents](Supported-Agents)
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
