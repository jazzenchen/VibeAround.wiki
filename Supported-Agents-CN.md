# 支持的 Agent

VibeAround 支持四种编程 Agent。所有 Agent 都有可用的 Provider 实现。

## Agent 列表

| Agent | CLI 命令 | 状态 |
|---|---|---|
| Claude Code | `npx @agentclientprotocol/claude-agent-acp` | 可用 |
| Gemini CLI | `gemini --experimental-acp` | 可用 |
| OpenCode | `opencode acp` | 可用 |
| Codex | `npx codex-acp` | 可用 |

## Agent 的启动方式

所有 Agent 通过 [ACP（Agent Client Protocol）](https://agentclientprotocol.com/) 在 stdio 上通信。

每个 Agent 通过 `StdioAcpProvider` 启动，其过程如下：

1. 为 Agent 类型解析对应的 CLI 命令（见上表）。
2. 使用 `resolve_workspace()` 解析工作区目录。
3. 将 Agent 作为子进程启动，stdin/stdout 连接用于 JSON-RPC 2.0 通信。
4. 创建 `ACPPod` 来保存 Agent 的会话级状态，包括缓存的 `available_commands_update` 列表。

`prompt()` 调用按照 ACP 规范是阻塞的。返回的 `PromptResponse` 包含真实的 `StopReason`（例如 `end_turn`、`max_tokens`、`cancelled`）。

支持多个并发会话：每个传入的 prompt 通过 `spawn_local` 分发，因此一个阻塞的 Agent 调用不会阻塞其他调用。

## Agent 切换

活跃 Agent 可以按会话切换。在引导过程中，你可以选择要启用哪些 Agent 以及哪个是默认的。在运行时：

- Web 仪表盘允许为聊天会话切换活跃 Agent。
- IM Channel 使用 `settings.json` 中配置的默认 Agent。

## 默认 Agent 配置

在 `~/.vibearound/settings.json` 中：

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex"]
}
```

- `default_agent` -- 未指定特定 Agent 时使用的 Agent。
- `enabled_agents` -- 可供选择的 Agent 列表。只有在此列表中的 Agent 才可被启动。

## Agent 命令

每个 Agent 都会暴露一组命令（斜杠命令），当 Agent 发送 `available_commands_update` 时，这些命令会被其 ACPPod 缓存。Channel 插件可以通过扩展方法 `ext_method("channel/list_agent_commands")` 查询这些命令。

## 相关页面

- [架构](Architecture)
- [运行语义](Operational-Semantics)
- [安装指南](Setup-Guide)
