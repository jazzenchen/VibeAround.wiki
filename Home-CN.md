# VibeAround Wiki

VibeAround 将真正的编程智能体——Claude Code、Gemini CLI、Codex 和 OpenCode——接入你日常使用的工具中：桌面端、浏览器、终端，以及 Telegram、飞书、Discord、微信等聊天应用。

它不是一个封装层，而是一个统一的 Rust 运行时，让每个入口都能以原生体验访问同一套智能体系统，真正支持流式输出、工具调用和思维展示。所有智能体通过 [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) 经由 stdio 通信。

## 功能亮点

- **Web 仪表盘**：访问 `localhost:12358`，内置终端、tmux 会话和智能体聊天
- **桌面应用**（Tauri 2）：提供引导向导、服务监控和工作区管理
- **IM 频道插件**：支持 Telegram、飞书、Discord、微信和 WhatsApp——每个插件都基于 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 构建
- **智能体切换**：支持在 Claude Code、Gemini CLI、Codex 和 OpenCode 之间按会话切换
- **多工作区系统**：管理项目文件夹、设置默认值、添加自定义路径
- **隧道访问**：支持 Cloudflare Tunnel、Ngrok、Localtunnel，也可以不使用隧道
- **重复实例检测**：防止同时运行多个副本

## Wiki 页面

| 页面 | 说明 |
|---|---|
| [安装指南](Setup-Guide) | 安装前置依赖、构建和首次运行 |
| [产品入口](Product-Surfaces) | 桌面应用、Web 仪表盘和 IM 频道 |
| [频道插件](Channel-Plugins) | 插件架构、SDK 和各频道详情 |
| [频道配置](Channel-Configuration) | 如何在 settings.json 中配置各频道 |
| [配置模型](Configuration-Model) | settings.json 完整参考 |
| [支持的智能体](Supported-Agents) | Claude Code、Gemini CLI、Codex、OpenCode |
| [隧道配置](Tunnel-Configuration) | Cloudflare、Ngrok、Localtunnel 和无隧道 |
| [架构说明](Architecture) | 运行时、ACP Hub、智能体工厂、PTY 管理器 |
| [运行语义](Operational-Semantics) | 会话生命周期、路由和状态 |
| [构建与打包](Build-and-Packaging) | 构建步骤和打包详情 |
| [Tmux 指南](Tmux-Guide) | 终端复用器集成 |
| [FAQ 和故障排除](FAQ-and-Troubleshooting) | 常见问题、已知限制和修复方法 |

## 已知问题

- **WhatsApp 插件**——Baileys v7 的设备绑定在上游存在 bug（[WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)）；插件代码已就绪，但配对无法完成
- **隧道认证**——通过隧道暴露的仪表盘没有认证层；任何拥有 URL 的人都可以访问
- **插件发现**——频道插件路径是硬编码的；目前没有动态下载或安装机制
- **没有发布二进制文件**——必须从源码构建
- **工作区切换命令**——工作区设置通过桌面 UI 保存，但 `/workspaces` 聊天命令尚未实现
- **会话持久化**——智能体会话存储在内存中，重启后丢失
- **斜杠命令有限**——目前仅支持 `/help`；更多命令正在计划中

## 中文页面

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
