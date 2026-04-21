# 架构

## 系统概览

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  桌面端     │  │    Web      │  │   IM 频道   │
│  (Tauri)    │  │  控制台     │  │   插件      │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
      ┌─────────────────┴───────────────────┐
      │           Rust Runtime              │
      │                                     │
      │  ┌─────────────┐  ┌──────────────┐  │
      │  │  ACP Hub    │  │  会话层      │  │
      │  │ (per-route  │  │ (sessions,   │  │
      │  │   ACPPod)   │  │  handover)   │  │
      │  └──────┬──────┘  └──────────────┘  │
      │         │                           │
      │  ┌──────┴──────┐  ┌──────────────┐  │
      │  │  Agent 层   │  │  频道层      │  │
      │  │ (factory,   │  │ (SDK 插件，  │  │
      │  │  skills)    │  │  走 stdio)   │  │
      │  └─────────────┘  └──────────────┘  │
      │                                     │
      │  ┌─────────────┐  ┌──────────────┐  │
      │  │     PTY     │  │  预览层      │  │
      │  │ (terminal,  │  │ (dev server  │  │
      │  │   tmux)     │  │  代理)       │  │
      │  └─────────────┘  └──────────────┘  │
      │                                     │
      │  ┌─────────────┐  ┌──────────────┐  │
      │  │  Tunnels    │  │   Auth       │  │
      │  │ (ngrok, lt, │  │ (配对码)     │  │
      │  │ cloudflare) │  │              │  │
      │  └─────────────┘  └──────────────┘  │
      └─────────────────────────────────────┘
```

桌面端、Web、IM 三种入口都连到同一个 Rust Runtime。Runtime 是 Agent 会话、工作空间状态与配置的唯一真实来源。

## 核心模块

### ACP Hub（`core/src/lib.rs` + routing）

中央 Prompt 路由器。每个 Agent 路由由一个 **ACPPod** 表示，持有该 Agent 的状态：子进程句柄、会话信息、缓存的 `available_commands_update` 列表。

`prompt()` 按 ACP 规范是阻塞调用。不同入口的并发 Prompt 通过 `spawn_local` 多路复用，因此单个阻塞 Prompt 不会阻塞其他会话。

### Agent 层（`core/src/agent`）

负责启动 Agent 进程的工厂模块。所有支持的 Agent（Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code、OpenCode）都通过 `StdioAcpProvider` 启动，经由 stdio 上的 ACP（JSON-RPC 2.0）通信。同时负责 Agent 级别的 Skill 与 MCP 注入（详见 [支持的 Agent](Supported-Agents-CN)）。

### 会话层（`core/src/conversations`）

管理会话生命周期、斜杠命令分发，以及 handover / pickup 机制。系统命令（`/new`、`/switch`、`/handover`、`/pickup`、`/profile`、`/close`、`/agent`）都由此模块处理。

### 频道层（`core/src/channels`）

发现并启动 IM 频道插件。插件从两个位置加载：

1. `src/plugins/<name>/`（内置）
2. `~/.vibearound/plugins/<name>/`（用户安装或引导安装）

每个插件是一个 Node.js 子进程，通过 stdio 上的 ACP 与宿主通信。模块处理插件生命周期、传输（`transport_stdio`、`transport_websocket`），以及基于 `BlockRenderer` 的 Prompt / 系统文本路由。

### PTY（`core/src/pty`）

提供浏览器可访问的终端会话，可选搭配 tmux。Web Terminal 即由此暴露。

### 预览层（`core/src/previews`）

为开发服务器与渲染后的 Markdown/HTML 提供短时效 URL。Agent 通过 MCP 端点触发预览，Runtime 将流量代理并下发可分享的链接。

### Tunnels（`core/src/tunnels`）

可插拔的出站隧道层，把 Web 控制台、Web Terminal 与 Preview URL 从 localhost 暴露出去。后端：None、Localtunnel、Ngrok、Cloudflare Tunnel。

### Auth（`core/src/auth` + `server/src/web_server/pair.rs`）

保护隧道访问的配对码门控。浏览器拿到 6 位配对码后，用户在任意已连接的 IM 发送 `/pair <code>` 即可授权，之后通过长期 auth token（由 `va_owner` cookie 承载）访问 API。详见 [认证与访问控制](Authentication-CN)。

## 插件架构

### Channel SDK

[@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 是构建频道插件的基础 npm 包，提供：

- stdio 上的 ACP JSON-RPC 通信
- 将 Agent 输出转成平台消息的 `BlockRenderer`
- 通过 `sendChain` 保证消息有序
- 插件生命周期（启动、停止、健康检查）
- 扩展通知 `channel/system_text`（用于状态消息）

每个频道插件都有自己独立的 GitHub 仓库，位于 `jazzenchen/` 下。

### BlockRenderer

`BlockRenderer` 把连续同类型的内容（文本、工具调用、thinking）聚合成平台上的单条消息。刷新时通过 `sendChain` 保证顺序。这让插件可以独立地把 Agent 输出映射到各平台能力（流式编辑、交互卡片、仅发送等）。

### stdio 上的 ACP

插件与 Rust 宿主之间使用 JSON-RPC 2.0 over stdio。Agent 进程和频道插件都遵循这一协议，符合 ACP 规范。

插件可通过 `ext_method("channel/list_agent_commands")` 等扩展方法向宿主查询 Agent 能力。

## 入口

### 桌面端（Tauri）

三个页签：

- **引导** — 首次启动向导：Agent、频道、隧道、工作空间
- **Services** — 所有运行服务（Agent、频道、隧道、预览）的监控
- **工作空间** — 工作空间路径管理与默认设置

系统托盘图标提供快捷操作，无需打开主窗口。

### Web 控制台

默认地址 `http://127.0.0.1:12358`，提供：

- **Web Terminal** — 浏览器里的完整 shell，移动端内置命令面板，可选搭配 tmux
- **实时预览** — 查看 Agent 打开的任意 Preview URL
- **Web Chat** — 与当前 Agent 的交互式聊天，支持流式输出、thinking、tool-use 块

启用隧道后，控制台及其内部入口都可通过公网隧道 URL 访问，由配对码 Auth 层守卫。

### IM 频道

频道插件（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ 频道）提供 IM 平台的 Agent 远程访问能力。每个插件会将 Agent 输出适配到该平台的能力（流式编辑、交互卡片、媒体等）。

## 数据流

1. 用户从任意入口（Web Chat、IM 频道、桌面端）发送消息。
2. 消息被路由到 ACP Hub，识别或创建目标 Agent 的 ACPPod。
3. ACPPod 调用 `StdioAcpProvider.prompt()`，通过 stdio 转发给 Agent 子进程。
4. Agent 流式返回响应。IM 频道由 `BlockRenderer` 聚合并通过 `sendChain` 下发。
5. 响应最终回到原入口。Web 客户端通过 WebSocket 接收更新，IM 频道通过各自平台的 API 发送。

## 相关页面

- [支持的 Agent](Supported-Agents-CN)
- [产品入口](Product-Surfaces-CN)
- [频道插件](Channel-Plugins-CN)
- [运行语义](Operational-Semantics-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
