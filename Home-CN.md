# VibeAround Wiki

VibeAround 是 AI 编程代理的统一运行时。在电脑上用 Claude Code 开始一段编程会话，在飞书上用手机接着聊，中途切换到 Codex，再回到终端——全程同一个会话。

它将 7 个真正的编程代理（Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code、OpenCode）接入你日常使用的每个界面——桌面应用、浏览器，以及 8 个 IM 频道（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ Bot）。所有智能体通过 [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) 经由 stdio 通信。

## 功能亮点

- **会话接力** — 将编程会话一键移交到任意 IM 频道，手机上继续对话 *（支持 Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code）*
- **智能体切换** — 在任何频道中 `/switch claude`、`/switch codex`、`/switch gemini` 随时切换
- **实时预览** — `preview` 和 `md_preview` MCP 工具让智能体在会话中直接启动和检查实时网页预览和渲染后的 Markdown
- **技能 + MCP 自动集成** — 技能和 MCP 服务器配置每次启动时自动同步，带版本追踪；智能体自动获得新工具
- **Bearer-token 认证** — 通过 bearer-token 认证保护隧道暴露的仪表盘
- **Web 仪表盘** — 访问 `localhost:12358`，内置终端、tmux 会话和智能体聊天
- **桌面应用**（Tauri 2）— 引导向导、服务监控和工作区管理
- **8 个 IM 频道插件** — Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ Bot，每个插件基于 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 构建
- **多技能部署** — 在单个会话中同时部署和运行多个技能
- **多工作区系统** — 管理项目文件夹、设置默认值、添加自定义路径
- **隧道访问** — 支持 Cloudflare Tunnel、Ngrok、Localtunnel
- **端口拒绝列表** — 防止智能体绑定到保留端口
- **IPv4/IPv6 代理回退** — 代理连接时自动在 IPv4 和 IPv6 之间回退
- **自动安装** — 基于 npm 的 ACP 代理首次使用时自动安装
- **环境探测** — 从登录 shell 探测 API 密钥和 PATH（NVM、volta、homebrew 等）

## Wiki 页面

| 页面 | 说明 |
|---|---|
| [安装指南](Setup-Guide-CN) | 安装前置依赖、构建和首次运行 |
| [产品入口](Product-Surfaces-CN) | 桌面应用、Web 仪表盘和 IM 频道 |
| [频道插件](Channel-Plugins-CN) | 插件架构、SDK 和各频道详情 |
| [频道配置](Channel-Configuration-CN) | 如何在 settings.json 中配置各频道 |
| [配置模型](Configuration-Model-CN) | settings.json 完整参考 |
| [支持的智能体](Supported-Agents-CN) | Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code、OpenCode |
| [隧道配置](Tunnel-Configuration-CN) | Cloudflare、Ngrok、Localtunnel 和无隧道 |
| [架构说明](Architecture-CN) | 运行时、ACP Hub、智能体工厂、PTY 管理器 |
| [运行语义](Operational-Semantics-CN) | 会话生命周期、路由和状态 |
| [构建与打包](Build-and-Packaging-CN) | 构建步骤和打包详情 |
| [Tmux 指南](Tmux-Guide-CN) | 终端复用器集成 |
| [FAQ 和故障排除](FAQ-and-Troubleshooting-CN) | 常见问题、已知限制和修复方法 |

## 已知问题

- **WhatsApp 插件** — Baileys v7 的设备绑定在上游存在 bug（[WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)）；插件代码已就绪，但配对无法完成
- **隧道认证** — bearer-token 认证已可用，但需要显式启用
- **仅 Apple Silicon** — 发布的 DMG 仅支持 aarch64；Intel Mac 需从源码构建
- **会话持久化** — 智能体会话存储在内存中，重启后丢失
- **守护进程重启** — 重启时进行中的 prompt 可能丢失（例如重新运行引导向导后）

## English pages

- [Setup Guide](Setup-Guide)
- [Product Surfaces](Product-Surfaces)
- [Channel Plugins](Channel-Plugins)
- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Supported Agents](Supported-Agents)
- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Build and Packaging](Build-and-Packaging)
- [Tmux Guide](Tmux-Guide)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
- [Tunnel Configuration](Tunnel-Configuration)
