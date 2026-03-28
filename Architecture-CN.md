# 架构说明

从整体上看，VibeAround 由这些部分组成：

- **Agent runtimes** — 四个智能体（Claude、Gemini、OpenCode、Codex）均通过 `StdioAcpProvider` 运行，经 ACP stdio 通信。宿主管理智能体生命周期、prompt 分发和 session 多路复用。
- **ACP Hub** — 中心 prompt 路由。`prompt()` 按 ACP 规范阻塞；并发聊天通过 `spawn_local` 多路复用。
- **ACPPod** — 每个智能体的状态容器。缓存智能体的 `available_commands_update` 命令列表，插件可通过 `ext_method("channel/list_agent_commands")` 查询。
- **PTY 与 tmux 风格 session 管理**
- **Web surfaces**
- **Desktop control surfaces**
- **Channel plugin integrations** — 插件使用基于 block 的渲染（同一变体的连续 token 合并为一条消息）和 `sendChain` 保证有序投递。

它的架构目标，是让同一套底层运行时同时被本地 UI 和远程聊天入口访问。
