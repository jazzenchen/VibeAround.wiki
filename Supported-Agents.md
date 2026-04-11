# Supported Agents

VibeAround supports seven coding agents. All communicate via [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) over stdio.

## Agent table

| Agent | Install method | Session Handover | Status |
|---|---|---|---|
| Claude Code | npm (auto-installed) | Supported | Working |
| Gemini CLI | npm (auto-installed) | Supported | Working |
| Codex CLI | npm (auto-installed) | Supported | Working |
| Cursor CLI | User installs | Supported | Working |
| Kiro CLI | User installs | Supported | Working |
| Qwen Code | User installs | Supported | Working |
| OpenCode | User installs | Not supported | Working |

## How agents are spawned

npm-based agents (Claude Code, Gemini CLI, Codex CLI) are installed automatically into `~/.vibearound/plugins/` on first use. At runtime, the entry point is resolved from `node_modules/.bin/` and executed via `node`. CLI-based agents (Cursor CLI, Kiro CLI, Qwen Code, OpenCode) must be installed by the user and are invoked directly from `PATH`.

All child processes receive an enriched environment probed from your login shell, ensuring API keys, NVM paths, and other shell-profile variables are available even when the app is launched from Finder or Start Menu.

Each agent is started through `StdioAcpProvider`, which:

1. Resolves the agent configuration from `agents.json`.
2. For npm-based agents: checks `~/.vibearound/plugins/node_modules/.bin/` for the installed binary; auto-installs via `npm install` if missing.
3. Resolves the workspace directory.
4. Spawns the agent as a subprocess with stdin/stdout connected for JSON-RPC 2.0 communication.
5. Creates an `ACPPod` to hold the agent's per-route state.

## Agent switching

The active agent can be switched per session from any surface:

- **IM channels**: `/switch claude`, `/switch codex`, `/switch gemini`, `/switch cursor`, `/switch kiro`, `/switch qwen`, `/switch opencode`
- **Web dashboard**: agent selector in chat view
- **Default agent**: configured in `settings.json`

Switching kills the current agent bridge and spawns the new agent on the next prompt.

## Session handover

Session handover lets you move a coding session from an agent CLI to any IM channel:

1. In the agent CLI, invoke the `vibearound` skill (e.g. say `/vibearound handover` in Claude Code)
2. The agent reads your session ID and calls the VibeAround MCP tool `prepare_handover`
3. You get a `/pickup <agent> <session-id>` command to send in any IM chat
4. The IM channel resumes the session with full context

> Session handover works with **Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, and Qwen Code**. OpenCode does not support session handover.

## Skills and MCP auto-integration (v0.3.0)

On startup, VibeAround syncs its MCP server endpoint into each enabled agent's configuration. Three skills are deployed per agent:

| Skill | Purpose |
|---|---|
| `vibearound` | Session handover and workspace commands |
| `va-preview` | Start live preview for a dev server (returns shareable URL) |
| `va-md-preview` | Start markdown file preview (returns shareable URL) |

### MCP tools available to agents

| Tool | Description |
|---|---|
| `prepare_handover` | Export session for pickup in IM |
| `register_workspace` | Register a workspace directory |
| `preview` | Start live preview for a dev server (returns shareable URL) |
| `md_preview` | Start markdown file preview (returns shareable URL) |

### Per-agent integration paths

| Agent | MCP config location | Skill files |
|---|---|---|
| Claude Code | `~/.claude/settings.json` | `~/.claude/skills/{skill_name}/SKILL.md` |
| Gemini CLI | `~/.gemini/settings.json` | -- |
| Cursor CLI | `.cursor/rules/*.mdc` | -- |
| Kiro CLI | `.kiro/rules/*.md` | -- |

The integration logic lives in `src/core/src/agent_integrations.rs`.

### Authentication

MCP URLs include a bearer token as a query parameter (`?token=<hex>`) because MCP clients cannot inject HTTP headers.

### Lifecycle

Integrations carry a `metadata: vibearound` field for version tracking. They are:
- **Installed** on every app startup for enabled agents
- **Removed** when an agent is disabled in onboarding
- **Updated** automatically when the app version changes

## Default agent configuration

In `~/.vibearound/settings.json`:

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "codex", "cursor", "kiro", "qwen", "opencode"]
}
```

- `default_agent` -- the agent used when no specific agent is requested.
- `enabled_agents` -- the list of agents available for selection.

## Related pages

- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Setup Guide](Setup-Guide)
