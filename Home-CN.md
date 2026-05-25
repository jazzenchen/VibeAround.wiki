# VibeAround Wiki

让你的 AI 编程 Agent 一直在身边。

从一个地方启动 Claude Code、Codex CLI、Gemini CLI、Pi Agent 等工具：并排运行，保持连接，随处可达，并且随时可以在 Web、移动端和消息平台继续工作。VibeAround 把 Provider Profile、Workspace、Session、Web 入口和 IM 频道都组织在同一个本地运行环境里。

最新版本：[v0.6.5](https://github.com/jazzenchen/VibeAround/releases/tag/v0.6.5)

## 从这里开始

| 页面 | 用途 |
|---|---|
| [安装指南](Setup-Guide-CN) | 安装 VibeAround、完成首次引导、启动第一个 Agent |
| [产品入口](Product-Surfaces-CN) | 理解桌面 Launch、Web Chat、Web Terminal、Previews 和 IM 频道 |
| [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN) | 配置 provider profile、模型列表、fake ID、API bridge、workspace、session 和 terminal |
| [支持的 Agent](Supported-Agents-CN) | 查看哪些 Agent 支持直连启动、resume、profile 和 handover |
| [频道插件](Channel-Plugins-CN) | 安装和运行 Telegram、飞书/Lark、Discord、Slack、微信、钉钉、企业微信、QQ Bot |
| [配置模型](Configuration-Model-CN) | 了解 settings、profiles、workspaces、channels、tunnels、本地 auth 存在哪里 |
| [FAQ 与故障排除](FAQ-and-Troubleshooting-CN) | 处理常见的启动、bridge、频道、tunnel 和打包问题 |

## VibeAround 做什么

- 用选定的 profile、terminal、workspace、session 启动本地编程 Agent。
- 通过保存好的 profile、模型列表、自定义模型名和本地 bridge route 连接第三方 provider API。
- 当 Agent 和 Provider 的 API 形态不一致时，通过本地 API bridge profile 做转换。
- 提供 Web Chat、Web Terminal 和 Preview URL。
- 让 IM 频道连接同一个本地 runtime。
- 不依赖厂商订阅远程能力，也能从 Web、移动端和消息平台访问同一个本地 session。
- 默认把 provider 凭证和 agent 执行都留在本机。

## 产品截图

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-launch-cn.webp" width="88%" alt="VibeAround 桌面 Launch 页面" />
</p>

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/screenshots/web-chat.webp" width="49%" alt="VibeAround Web Chat 与浏览器 Dashboard" />
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/screenshots/model-bridge-terminals.webp" width="49%" alt="通过模型 Bridge Profile 启动的 Codex 终端" />
</p>

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-provider-catalog-cn.webp" width="49%" alt="Provider catalog 与支持的 API 形态" />
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-workspace-selector-cn.webp" width="49%" alt="Workspace selector 与固定的新建 workspace 操作" />
</p>

## 核心概念

| 概念 | 含义 |
|---|---|
| Agent | Claude Code、Codex CLI 等本地编程 CLI |
| Profile | 保存好的 provider 连接、模型列表、API 类型和可选 bridge route |
| Workspace | 用作启动上下文的本地项目目录 |
| Session | 新建或恢复的 agent 对话/终端运行 |
| API bridge | 在 OpenAI Responses、OpenAI Chat、Anthropic Messages、Gemini Generate Content 之间转换的本地服务 |
| Channel | 把 IM 消息转发到本地 runtime 的插件 |
| Tunnel | 给 Web Chat、Web Terminal、Preview 使用的公网 URL，使用 pairing 保护 |

## 中文页面

- [安装指南](Setup-Guide-CN)
- [产品入口](Product-Surfaces-CN)
- [支持的 Agent](Supported-Agents-CN)
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
- [频道插件](Channel-Plugins-CN)
- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [Tunnel 配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [构建与打包](Build-and-Packaging-CN)
- [Tmux 指南](Tmux-Guide-CN)
- [FAQ 与故障排除](FAQ-and-Troubleshooting-CN)

## English Pages

- [Home](Home)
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
