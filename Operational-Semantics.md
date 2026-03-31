# Operational Semantics

VibeAround is built around long-lived sessions and multiple entry points. In practice, that means:

- Sessions can outlive a single UI view
- Web, desktop, and channel surfaces can reach the same underlying runtime
- Onboarding and configuration decide which agents and channels are active
- Channel behavior depends on the capabilities declared by each plugin

## Session lifecycle

1. A user initiates a session from any surface (web dashboard, IM channel, desktop).
2. The ACP Hub creates or reuses an ACPPod for the target agent.
3. The ACPPod spawns the agent subprocess (if not already running) via `StdioAcpProvider`.
4. Prompts are dispatched to the agent. Each `prompt()` call is blocking per the ACP spec.
5. The agent streams its response back. The response includes a real `StopReason` (e.g. `end_turn`, `max_tokens`, `cancelled`).
6. The session remains active until the agent process exits or the host shuts down.

Multiple concurrent sessions are supported: each incoming prompt is dispatched via `spawn_local`, so one blocking agent does not prevent other sessions from proceeding.

### Known issue: sessions not persisted

Agent sessions are held in memory. They are lost on restart. Session persistence is planned but not yet implemented.

## Workspace resolution

When an agent session starts, the host resolves a workspace directory using `resolve_workspace(agent_kind)`:

1. If the user has set a `default_workspace` in `settings.json`, use it directly.
2. Otherwise, use the auto-generated path: `~/.vibearound/workspaces/{agent_kind}-default`.

For example, if `default_workspace` is not set and the agent is `claude`, the workspace resolves to `~/.vibearound/workspaces/claude-default`.

The `workspaces` array in `settings.json` holds all configured workspace paths (both built-in and user-added). The desktop app's Workspaces tab provides a UI for managing this list and setting the default.

### Default workspace paths

| Agent | Default workspace |
|---|---|
| Claude Code | `~/.vibearound/workspaces/claude-default` |
| Gemini CLI | `~/.vibearound/workspaces/gemini-default` |
| OpenCode | `~/.vibearound/workspaces/opencode-default` |
| Codex | `~/.vibearound/workspaces/codex-default` |

## Block rendering model

Channel plugins use the `BlockRenderer` class from [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) to convert agent output into platform messages.

The renderer works as follows:

1. Agent output arrives as a stream of content events (text, tool calls, thinking blocks).
2. The `BlockRenderer` groups contiguous runs of the same content variant into a single block.
3. When the variant changes or the stream ends, the current block is flushed.
4. Each flushed block is delivered to the IM platform through the plugin's send method.

All `flushBlock` calls are serialized through a promise chain (`sendChain`). This ensures messages are delivered to the IM platform in the correct order, even when multiple blocks complete in rapid succession.

## Prompt lifecycle

The host's `PluginAgentHandler::prompt()` calls `handle_prompt()`, which invokes `acp_hub.prompt()` directly. This call is blocking -- it does not return until the agent turn completes. The returned `PromptResponse` includes a real `StopReason`, following the ACP spec.

## Message ordering with sendChain

All plugin `flushBlock` calls are serialized through a promise chain (`sendChain`). This guarantees correct ordering even when multiple blocks complete in rapid succession. Each channel plugin gets its own chain, so delivery to different platforms is independent.

## Tool call field naming

ACP spec conventions apply: tool calls use `title` (not `name`), and `tool_call_update` fields are flattened (not nested).

## Related pages

- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)
- [Product Surfaces](Product-Surfaces)
- [Channel Plugins](Channel-Plugins)
