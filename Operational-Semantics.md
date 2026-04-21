# Operational Semantics

VibeAround is built around long-lived sessions and multiple entry points. In practice, this means:

- Sessions can outlive any single UI view
- Desktop, web, and IM surfaces all reach the same underlying runtime
- Onboarding and configuration decide which agents and channels are active
- Channel behavior depends on the capabilities declared by each plugin

## Session lifecycle

1. A user sends a message from any surface (web chat, IM channel, desktop chat).
2. The ACP Hub creates or reuses an `ACPPod` for the target agent.
3. The ACPPod spawns the agent subprocess (if not already running) via `StdioAcpProvider`.
4. Prompts are dispatched to the agent. Each `prompt()` call is blocking per the ACP spec.
5. The agent streams its response back with a real `StopReason` (e.g. `end_turn`, `max_tokens`, `cancelled`).
6. The session remains active until the agent process exits or the host shuts down.

Multiple concurrent sessions are supported: each incoming prompt is dispatched via `spawn_local`, so one blocking agent does not prevent other sessions from proceeding.

### Known limitation — sessions not persisted

Agent sessions live in memory. They are lost on VibeAround restart. Persistence is planned but not yet implemented.

## Workspace resolution

When an agent session starts, the host resolves a workspace via `resolve_workspace(agent_kind)`:

1. If `default_workspace` is set in `settings.json`, use it directly.
2. Otherwise, use the auto-generated path: `~/.vibearound/workspaces/{agent_kind}-default`.

The `workspaces` array in `settings.json` holds all configured workspace paths (built-in and user-added). The desktop Workspaces tab writes to this list and to the `default_workspace` field.

### Default workspace paths

| Agent | Default workspace |
|---|---|
| Claude Code | `~/.vibearound/workspaces/claude-default` |
| Gemini CLI | `~/.vibearound/workspaces/gemini-default` |
| Codex CLI | `~/.vibearound/workspaces/codex-default` |
| Cursor CLI | `~/.vibearound/workspaces/cursor-default` |
| Kiro CLI | `~/.vibearound/workspaces/kiro-default` |
| Qwen Code | `~/.vibearound/workspaces/qwen-code-default` |
| OpenCode | `~/.vibearound/workspaces/opencode-default` |

## Agent switching

Switching agents mid-conversation:

1. User runs `/switch <agent>` on any surface.
2. The conversations module terminates the current ACPPod (kills the subprocess cleanly).
3. On the next prompt, a new ACPPod is created for the requested agent and the subprocess is spawned fresh.

`/switch` does **not** transfer context. The new agent starts with no memory of the previous conversation. This is an intentional trade-off — VibeAround doesn't attempt to translate internal agent state across heterogeneous CLIs.

## Session handover

Handover moves a live coding session between a terminal-based agent and a VibeAround-managed surface (IM, web chat, Web Terminal shell):

1. In the terminal, the user runs `/handover` (or `/vibearound handover` as a skill).
2. The Agent calls the VibeAround MCP tool, which allocates a pickup code (valid for 2 minutes, backed by `pickup_codes.rs`).
3. The code is shown to the user: `/pickup <code>`.
4. The user pastes the pickup command into any connected IM channel or into web chat.
5. The new surface resumes the session with full agent context — the originating Agent's own session ID is reused across the bridge.

This works because we don't shuffle internal state around — we reuse the agent's own notion of a session. Supported for agents with a resumable session handle (Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code). OpenCode does not currently expose one.

## Slash commands

VibeAround recognizes two categories of slash commands:

### System commands

Handled entirely by the VibeAround runtime — they never reach the agent:

| Command | Action |
|---|---|
| `/help` | Show available commands for the current surface and agent |
| `/new` | Reset the session and start a fresh conversation with the current agent |
| `/switch <agent>` | Terminate the current agent bridge and switch to another |
| `/profile <name>` | Switch profile |
| `/close` | Close the current conversation |
| `/handover` | Export the current session; get a `/pickup <code>` token |
| `/pickup <code>` | Resume a session handed over from another surface |
| `/pair <code>` | Authorize a browser pairing request (see [Authentication](Authentication)) |

In Slack, the `/` prefix is reserved by the client, so use `/va` or `/vibearound` instead (e.g. `/va switch claude`).

### Agent relay

`/agent <command>` forwards the command verbatim to the underlying agent. This surfaces agent-native slash commands (e.g. Claude Code's `/status`) inside IM chats where the agent's own client isn't present. The list of available agent commands is cached from the agent's `available_commands_update` and can be queried by plugins via `ext_method("channel/list_agent_commands")`.

## Block rendering model

Channel plugins use the `BlockRenderer` class from the SDK to convert agent output into platform messages.

The renderer:

1. Treats the agent's streaming output as a sequence of content events (text, tool calls, thinking).
2. Groups contiguous runs of the same variant into a single block.
3. Flushes the current block when the variant changes or the stream ends.
4. Delivers each flushed block to the IM platform through the plugin's `sendBlock` / `editBlock`.

All `flushBlock` calls are serialized through a promise chain (`sendChain`). This guarantees correct ordering even when multiple blocks complete in rapid succession. Each channel plugin gets its own chain, so delivery across platforms is independent.

## Prompt lifecycle

The host's `PluginAgentHandler::prompt()` calls `handle_prompt()`, which invokes `acp_hub.prompt()` directly. This call is blocking — it does not return until the agent turn completes. The returned `PromptResponse` includes a real `StopReason`, following the ACP spec.

## Tool call field naming

ACP conventions apply: tool calls use `title` (not `name`), and `tool_call_update` fields are flattened (not nested).

## Related pages

- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)
- [Product Surfaces](Product-Surfaces)
- [Channel Plugins](Channel-Plugins)
- [Authentication](Authentication)
