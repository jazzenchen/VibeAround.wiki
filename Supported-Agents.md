# Supported Agents

VibeAround currently supports four agents, all with working provider implementations:

| Agent | Provider | Invocation |
|---|---|---|
| Claude Code | `StdioAcpProvider` | `npx @agentclientprotocol/claude-agent-acp` |
| Gemini CLI | `StdioAcpProvider` | `gemini --experimental-acp` |
| OpenCode | `StdioAcpProvider` | `opencode acp` |
| Codex | `StdioAcpProvider` | `npx codex-acp` |

All agents communicate via the ACP (Agent Client Protocol) over stdio. The previous `UnimplementedProvider` placeholder has been removed — every agent now has a real provider.

Enabled agents and the default agent are chosen during onboarding.
