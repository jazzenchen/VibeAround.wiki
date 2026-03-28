# 支持的智能体

VibeAround 当前支持四个智能体，全部已实现真实的 provider：

| 智能体 | Provider | 调用方式 |
|---|---|---|
| Claude Code | `StdioAcpProvider` | `npx @agentclientprotocol/claude-agent-acp` |
| Gemini CLI | `StdioAcpProvider` | `gemini --experimental-acp` |
| OpenCode | `StdioAcpProvider` | `opencode acp` |
| Codex | `StdioAcpProvider` | `npx codex-acp` |

所有智能体均通过 ACP（Agent Client Protocol）经 stdio 通信。之前的 `UnimplementedProvider` 占位已移除，每个智能体都有真实的 provider 实现。

启用列表和默认 agent 在 onboarding 中配置。
