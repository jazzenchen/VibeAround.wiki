# Supported Agents

VibeAround supports four coding agents. All have working provider implementations.

## Agent table

| Agent | CLI command | Status |
|---|---|---|
| Claude Code | `npx @agentclientprotocol/claude-agent-acp` | Working |
| Gemini CLI | `gemini --experimental-acp` | Working |
| OpenCode | `opencode acp` | Working |
| Codex | `npx codex-acp` | Working |

## How agents are spawned

All agents communicate via the [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) over stdio.

Each agent is started through `StdioAcpProvider`, which:

1. Resolves the CLI command for the agent kind (see table above).
2. Resolves the workspace directory using `resolve_workspace()`.
3. Spawns the agent as a subprocess with stdin/stdout connected for JSON-RPC 2.0 communication.
4. Creates an `ACPPod` to hold the agent's per-session state, including cached `available_commands_update` lists.

The `prompt()` call is blocking per the ACP spec. The returned `PromptResponse` includes a real `StopReason` (e.g. `end_turn`, `max_tokens`, `cancelled`).

Multiple concurrent sessions are supported: each incoming prompt is dispatched via `spawn_local`, so one blocking agent call does not block others.

## Agent switching

The active agent can be switched per session. During onboarding, you choose which agents to enable and which is the default. At runtime:

- The web dashboard allows switching the active agent for a chat session.
- IM channels use the default agent configured in `settings.json`.

## Default agent configuration

In `~/.vibearound/settings.json`:

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex"]
}
```

- `default_agent` -- the agent used when no specific agent is requested.
- `enabled_agents` -- the list of agents available for selection. Only agents in this list will be spawnable.

## Agent commands

Each agent exposes a set of commands (slash commands) that are cached by its ACPPod when the agent sends an `available_commands_update`. Channel plugins can query these via the extension method `ext_method("channel/list_agent_commands")`.

## Related pages

- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Setup Guide](Setup-Guide)
