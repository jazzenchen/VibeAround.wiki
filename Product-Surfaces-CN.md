# 产品入口

VibeAround 有意设计为多入口。同一个 Rust Runtime 可以通过以下入口访问：

- **桌面应用**（Tauri）— 安装配置与服务管理
- **Web 控制台** — Web Terminal、Web Chat、实时预览、可带 model profile 的 Agent Launch
- **IM 频道插件**（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ 频道）

日常使用中最常用的两条入口是 **任意 IM** 和 **Web Terminal**，两者访问的都是同一个本地 Agent、同一个 workspace。按场景选择即可。

## 桌面应用（Tauri）

主要的安装与运行时控制入口。它不取代日常工作入口，而是用来创建 profile、启动 CLI、管理凭证、监控服务的地方。

### 引导

首次启动时显示。流程：

- 选择本次优先配置的目标：Coding Agent 启动、IM 对接、Tunnel，或任意组合。跳过的流程之后仍可在桌面应用里随时配置。
- 启用 Agent 并设置默认 Agent（Claude Code、Codex CLI、Cursor CLI、Gemini CLI、Kiro CLI、Qwen Code、OpenCode）
- 可选创建 Agent Launch 使用的 model profile
- 配置频道插件（每个频道有各自的鉴权方式：Bot Token、应用凭证、二维码登录）
- 选择隧道后端（ngrok、localtunnel、Cloudflare），或选择 "None"
- 复核工作空间配置

### Launch 页签

桌面端的日常启动入口：

- 从配置好的 workspace 直接启动支持的 CLI
- 为 Moonshot/Kimi、DeepSeek、OpenRouter、MiniMax、Z.AI/GLM、Gemini、Azure OpenAI 或自定义 endpoint 保存 model profile
- 为每个支持的 Agent 选择默认 Agent Launch model profile
- 在支持的平台选择拉起的终端应用（macOS 的 Terminal.app / iTerm2、Windows 的 PowerShell，以及常见 Linux 终端）
- 复制用于手动配置客户端的本地 API proxy 设置

带 model profile 的 Agent Launch 目标目前覆盖 Claude Code、Codex、Gemini CLI 与 OpenCode，具体取决于 provider 支持的 API 类型。proxy-backed profile 路由目前主要面向 Claude Code 和 Codex。

model profile 字段、provider 兼容性与手动 JSON 示例见 [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)。

### Status 页签

展示 Agent、频道插件、隧道等运行状态。可在这里查看连接状态并刷新 runtime 状态。

### Previews 页签

列出由 Agent 或 MCP 工具创建的实时预览会话，方便从桌面端重新打开或检查预览 URL。

### 工作空间页签

管理 Agent 使用的工作空间目录：

- 查看所有配置好的工作空间（内置与用户添加）
- 添加新的工作空间路径
- 移除工作空间
- 设置默认工作空间

该页签写入 `settings.json` 的 `workspaces` 数组和 `default_workspace` 字段。

### 系统托盘

桌面应用在系统托盘放一个图标，提供快捷操作（打开控制台、切换隧道等），无需打开主窗口。

## Web 控制台

打包应用默认在 `http://127.0.0.1:12358/va/` 提供 Web 控制台。开发 Web 前端时，Vite 会在 `http://127.0.0.1:5180/va/` 提供同一个控制台，并把 API 与 WebSocket 代理到 `12358` 后端。

启用隧道后同时可通过公网 URL 访问（详见 [隧道配置](Tunnel-Configuration-CN)），并由配对码 Auth 层守卫（详见 [认证与访问控制](Authentication-CN)）。`localhost`、`127.0.0.1`、`::1` 本地访问不需要配对。

### Web Terminal

浏览器里的完整 shell：

- 标准 xterm 兼容渲染
- 移动端内置命令面板，`ESC`、`Ctrl`、方向键、Tab 等特殊按键一键输入 — 手机上也能流畅使用
- 可选搭配 tmux — 关闭浏览器后会话依然保留
- 可直接在浏览器 PTY 中启动配置好的 CLI 和已保存 model profile

tmux 部分详见 [Tmux 指南](Tmux-Guide-CN)。

### 实时预览

开发服务器与渲染后的 Markdown/HTML 会得到短时效的可分享 URL。Agent 通过 MCP 端点触发预览，Runtime 经签名 URL 代理流量，链接可以在手机或任意浏览器里直接打开。

### Web Chat

与当前 Agent 的交互式聊天入口，支持流式输出、thinking 块与 tool-use 展示。适合在桌面端作为 IM 对话的替代。

## IM 频道

每个 IM 频道都是独立的 Node.js 插件，基于 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 构建。

### 插件模型

每个插件：

- 在 GitHub `jazzenchen/` 下有独立仓库
- 通过 stdio 上的 ACP 与 Rust 宿主通信
- 使用 SDK 提供的 `BlockRenderer` 把 Agent 输出转成平台消息
- 通过 `sendChain` 保证消息有序
- 在 `plugin.json` 中声明能力（消息编辑、交互卡片、Reaction、媒体等）

### 频道矩阵

| 频道 | 认证方式 | 私聊 | 文件/图片 | 流式编辑 | 状态 |
|---|---|---|---|---|---|
| Telegram | Bot Token | ✅ | ✅ | ✅ | 可用 |
| 飞书 / Lark | 应用凭证 | ✅ | ✅ | ✅（卡片更新） | 可用 |
| Discord | Bot Token | ✅ | ✅ | ✅ | 可用 |
| Slack | Bot + App Token | ✅ | ✅ | ✅ | 可用 |
| 微信 | 二维码登录 | ✅ | ✅ | ❌（仅发送） | 可用 |
| 钉钉 | AppKey + Secret | ✅ | ✅ | ✅ | 可用 |
| 企业微信 | Bot ID + Secret | ✅ | ✅ | ✅ | 可用 |
| QQ 频道 | App ID + Token | ✅ | ✅ | ❌（仅发送） | 可用 |

### 能力差异

不同平台暴露的能力不同：

- **流式编辑** — Telegram、Discord、Slack、钉钉、企业微信支持消息原地更新
- **交互卡片** — 飞书使用 V2 卡片消息，通过卡片更新实现更丰富的展示
- **仅发送** — 微信与 QQ 频道发送完整消息，不支持原地编辑

## 移动端

Web 控制台是响应式的，可以在手机浏览器上正常工作。配合隧道 URL（配对码鉴权保护）时，就是一套移动端友好的 Web Terminal、实时预览与 Web Chat 入口。VibeAround 没有独立的原生 App — 浏览器入口覆盖终端/预览场景，IM 入口承担聊天式交流。

## 相关页面

- [架构说明](Architecture-CN)
- [频道插件](Channel-Plugins-CN)
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [Tmux 指南](Tmux-Guide-CN)
