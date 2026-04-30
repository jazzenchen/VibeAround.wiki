# Supported Agents

VibeAround supports 7 coding agents. All communicate via [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) over stdio.

## Agent matrix

| Agent | ACP transport | Session handover | Install behavior | Status |
|---|---|---|---|---|
| Claude Code | npm ACP adapter `@agentclientprotocol/claude-agent-acp` | ✅ | ACP adapter auto-installed; Claude login still required | Working |
| Gemini CLI | `gemini --experimental-acp` | ✅ | Install Gemini CLI separately | Working |
| Codex CLI | npm ACP adapter `@zed-industries/codex-acp` | ✅ | ACP adapter auto-installed; Codex login still required | Working |
| Cursor CLI | `cursor-agent acp` | ✅ | Installer command can run if missing | Working |
| Kiro CLI | `kiro-cli acp` | ✅ | Installer command can run if missing | Working |
| Qwen Code | `qwen --acp` | ✅ | Install Qwen Code separately | Working |
| OpenCode | `opencode acp` | ❌ | Install OpenCode separately | Working |

**Install behavior** — VibeAround can install ACP adapters or run registered installer commands when needed, but each agent's own account/login/token still belongs to that agent.

**Session handover** — whether the agent's session ID can be exported and resumed in another surface. See [Operational Semantics](Operational-Semantics) for the mechanism.

## How agents are spawned

All agents are started through `StdioAcpProvider`, which:

1. Resolves the agent configuration from the agent registry.
2. For npm-based ACP adapters, checks `~/.vibearound/plugins/node_modules/.bin/` and auto-runs `npm install` if missing.
3. Resolves the workspace directory via `resolve_workspace(agent_kind)`.
4. Spawns the agent as a subprocess with stdin/stdout wired for ACP (JSON-RPC 2.0).
5. Creates an `ACPPod` in the ACP hub to hold per-route state.

All child processes receive an enriched environment probed from your login shell, so API keys, NVM paths, and other shell-profile variables are available even when the app is launched from Finder or the Start Menu.

## Agent switching

The active agent can be switched per session from any surface:

- **IM channels / web chat**: `/switch claude`, `/switch codex`, `/switch cursor`, `/switch gemini`, `/switch kiro`, `/switch qwen-code`, `/switch opencode`
- **Default agent**: configured in `settings.json`

`/switch` terminates the current agent bridge and spawns the new agent on the next prompt. The new agent starts with a fresh context — prior conversation history is not transferred.

## Session handover

Session handover lets you move a live coding session between a terminal-based agent and an IM channel (and back):

1. In the terminal, run `/handover` (or `/vibearound handover` as a skill-level command for agents that support slash-command skills).
2. The Agent prints a `/pickup <code>` token that is valid for 2 minutes.
3. Paste `/pickup <code>` into any connected IM channel to resume the session with full context.
4. Run `/handover` again from IM to bring the session back to the terminal.

Supported for Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, and Qwen Code. OpenCode does not currently expose a resumable session handle.

## Skill and MCP auto-integration

When an agent is enabled in onboarding, VibeAround installs two kinds of integrations into the agent's global settings:

| Integration | Purpose |
|---|---|
| MCP endpoint | Exposes VibeAround tools to the agent |
| Skill files | Adds VibeAround skills (for agents that load `SKILL.md` files) |

Integrations are written on every startup for enabled agents, removed when an agent is disabled, and updated automatically when the VibeAround version changes. Integration records carry a `metadata: vibearound` field for version tracking.

### Skills installed

| Skill | Purpose |
|---|---|
| `vibearound` | Session handover and workspace commands |
| `va-session` | Resolve the current session ID for preview/handover helpers |
| `va-preview` | Start live preview for a dev server (returns shareable URL) |
| `va-md-preview` | Start markdown file preview (returns shareable URL) |

### MCP tools available to agents

| Tool | Description |
|---|---|
| `get_session_id` | Resolve the current VibeAround session ID from channel/chat metadata |
| `prepare_handover` | Export session for pickup in IM |
| `register_workspace` | Register a workspace directory |
| `preview` | Start live preview for a dev server (returns shareable URL) |
| `md_preview` | Start markdown file preview (returns shareable URL) |

### Per-agent integration paths

| Agent | MCP config location | Skill files |
|---|---|---|
| Claude Code | `~/.claude.json` and legacy `~/.claude/settings.json` | `~/.claude/skills/vibearound/SKILL.md` |
| Gemini CLI | `~/.gemini/settings.json` | `~/.gemini/skills/vibearound/SKILL.md` |
| Codex CLI | `~/.codex/config.toml` | `~/.codex/skills/vibearound/SKILL.md` |
| Cursor CLI | `~/.cursor/mcp.json` | `~/.cursor/rules/vibearound.mdc` |
| Kiro CLI | `~/.kiro/settings/mcp.json` | `~/.kiro/steering/vibearound.md` |
| Qwen Code | `~/.qwen/settings.json` | `~/.qwen/skills/vibearound/SKILL.md` |
| OpenCode | — | — |

## Default agent configuration

In `~/.vibearound/settings.json`:

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"]
}
```

- `default_agent` — the agent used when a surface doesn't specify one.
- `enabled_agents` — the list of agents available for `/switch` and selection. Valid values: `claude`, `codex`, `cursor`, `gemini`, `kiro`, `qwen-code`, `opencode`.

## Related pages

- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Setup Guide](Setup-Guide)
