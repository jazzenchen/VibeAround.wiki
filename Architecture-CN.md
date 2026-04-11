# 架构

## 系统概览

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Desktop    │  │    Web      │  │  IM Channel │
│  (Tauri)    │  │  Dashboard  │  │  Plugins    │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
              ┌─────────┴─────────┐
              │   Rust Runtime    │
              │  ┌─────────────┐  │
              │  │  ACP Hub    │  │   ← routes prompts to agents
              │  │  (per-route │  │
              │  │   ACPPod)   │  │
              │  └──────┬──────┘  │
              │         │         │
              │  ┌──────┴──────┐  │
              │  │Agent Factory│  │   ← 生成 7 种 Agent（见下文）
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │Skills + MCP │  │   ← 自动同步技能与 MCP 到 Agent
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │Live Preview │  │   ← preview 与 md_preview MCP 工具
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │ PTY Manager │  │   ← terminal sessions + tmux
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │   Tunnels   │  │   ← None / Localtunnel / Ngrok / Cloudflare
              │  └─────────────┘  │
              └───────────────────┘
```

三个界面（桌面端、Web 端、IM 端）均连接到同一个 Rust 运行时。运行时是 Agent 会话、工作区状态和配置的唯一数据源。

## 核心组件

### ACP Hub

中心化的 prompt 路由器。每个 Agent 路由由一个 **ACPPod** 表示，其中保存了每个 Agent 的状态，包括已生成的进程句柄、会话信息，以及缓存的 `available_commands_update` 命令列表。

`prompt()` 调用按照 ACP 规范是阻塞的。来自不同界面的并发聊天通过 `spawn_local` 进行多路复用，因此一个阻塞的 prompt 不会阻止其他会话的执行。

### Agent Factory

负责生成 Agent 进程。所有七种 Agent（Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code、OpenCode）均通过 `StdioAcpProvider` 启动，该 Provider 通过 stdio 上的 ACP（JSON-RPC 2.0）协议进行通信。Factory 为每种 Agent 类型解析正确的 CLI 命令，并在已解析的工作区目录中启动子进程。

### Skills + MCP 自动集成

启动时，VibeAround 会将其内置技能（`vibearound`、`va-preview`、`va-md-preview`）和 MCP 服务器端点自动同步到每个已启用 Agent 的配置中。这确保每个 Agent 无需手动配置即可访问 VibeAround 的 MCP 工具。

所有 HTTP、WebSocket 和 MCP 端点均通过 Bearer Token 认证保护。Token 存储在 `~/.vibearound/auth.json` 中，并自动注入到 Agent 配置中。

### Live Preview 服务

提供两个 MCP 工具，让 Agent 能够在浏览器中预览工作成果：

- **`preview`** -- 服务器预览。将 Agent 的本地开发服务器包装在 iframe 中，并将请求反向代理到 `localhost:<port>`。端口拒绝列表阻止代理到敏感端口（如数据库、VibeAround 运行时自身）。代理器优先尝试 IPv4，失败后回退到 IPv6 回环地址。
- **`md_preview`** -- Markdown 预览。在服务端读取 Markdown 文件，然后在客户端使用 `marked.js` 渲染。

两个工具均使用临时预览存储（`preview_entries.rs`），生成具有 5 分钟 TTL 的短期 slug。slug 本身即作为认证凭证——访问预览 URL 无需额外的 Bearer Token。TTL 过期后，slug 会被自动清理，预览不再可达。

### Channel Manager

负责发现和启动 Channel 插件。目前支持 8 个 Channel 插件。插件从以下两个位置加载：

1. `src/plugins/<name>/`（内置插件）
2. `~/.vibearound/plugins/<name>/`（用户安装的插件）

每个插件是一个通过 ACP stdio 与宿主通信的 Node.js 进程。Channel Manager 会启动在 `settings.json` 中已配置的 Channel 对应的插件，并管理其生命周期。

### PTY Manager

为 Web 仪表盘管理终端会话和类似 tmux 的多路复用功能。提供 Web UI 所展示的终端和会话基础设施。

### Tunnels

可选的访问层，用于将 Web 仪表盘暴露到公网 URL。支持四种模式：None（禁用）、Localtunnel、Ngrok 和 Cloudflare Tunnel。隧道不会改变 Agent 或会话的语义——它只影响仪表盘的访问方式。

## 插件架构

### Plugin Channel SDK

[@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 是一个 npm 包，为构建 Channel 插件提供基础框架。它负责：

- 通过 stdio 的 ACP JSON-RPC 通信
- `BlockRenderer` 类，用于将 Agent 输出转换为平台消息
- 通过 `sendChain` 保证有序消息投递
- 插件生命周期管理（启动、停止、健康检查）

每个 Channel 插件在 `jazzenchen/` 下都有自己的 GitHub 仓库。

### BlockRenderer

`BlockRenderer`（来自 SDK）将连续的相同内容类型（文本、工具调用、思考过程）分组为单条平台消息。刷新时，每个区块通过 `sendChain` 投递以保证顺序。这种设计使插件能够独立地将 Agent 输出映射到各 IM 平台的能力。

### ACP over stdio

插件使用 JSON-RPC 2.0 通过标准 I/O 与 Rust 宿主通信。这同时适用于 Agent 进程和 Channel 插件。该协议遵循 ACP（Agent Client Protocol）规范。

插件可以通过扩展方法查询宿主的 Agent 能力，例如 `ext_method("channel/list_agent_commands")`。

## 界面

### 桌面端（Tauri）

基于 Tauri 的桌面应用提供三个标签页：

- **引导页** -- 首次运行的设置向导，用于配置 Agent、Channel、隧道和工作区
- **服务页** -- 运行时监控所有正在运行的服务（Agent、Channel、隧道）
- **工作区页** -- 管理工作区路径、设置默认工作区

桌面应用还提供系统托盘操作以便快速访问。

### Web 仪表盘

在 `http://127.0.0.1:12358` 上提供服务。提供终端、tmux 会话和 Agent 聊天功能。Web UI 是响应式的，同时也用作移动端界面。

### IM Channel

Channel 插件提供从 Telegram、飞书、Discord、微信和 WhatsApp（目前因上游 bug 被阻塞）远程访问 Agent 的能力。每个插件都会将 Agent 输出适配到其平台的能力（流式编辑、交互式卡片、媒体等）。

## 数据流

1. 用户从任一界面（Web 聊天、IM Channel、桌面端）发送消息。
2. 消息被路由到 ACP Hub，Hub 为目标 Agent 识别或创建一个 ACPPod。
3. ACPPod 在 Agent 的 `StdioAcpProvider` 上调用 `prompt()`，该调用通过 stdio 将请求转发给 Agent 子进程。
4. Agent 流式返回响应。对于 IM Channel，`BlockRenderer` 将输出分组为区块并通过 `sendChain` 投递。
5. 响应被转发到发起请求的界面。对于 Web 客户端，更新通过 WebSocket 流式传输。对于 IM Channel，消息通过平台 API 发送。

## 相关页面

- [支持的 Agent](Supported-Agents)
- [产品界面](Product-Surfaces)
- [运行语义](Operational-Semantics)
- [隧道配置](Tunnel-Configuration)
