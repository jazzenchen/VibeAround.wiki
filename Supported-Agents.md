# Supported Agents

VibeAround supports four coding agents. All communicate via [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) over stdio.

## Agent table

| Agent | ACP transport | Session Handover | Status |
|---|---|---|---|
| Claude Code | `node` (pre-installed npm package) | Supported | Working |
| Gemini CLI | `gemini --experimental-acp` | Coming soon | Working |
| OpenCode | `opencode acp` | Coming soon | Working |
| Codex | `node` (pre-installed npm package) | Coming soon | Working |

## How agents are spawned

npm-based agents (Claude Code, Codex) are installed automatically into `~/.vibearound/plugins/` on first use. At runtime, the entry point is resolved from `node_modules/.bin/` and executed via `node`. Native agents (Gemini, OpenCode) are invoked directly.

All child processes receive an enriched environment probed from your login shell, ensuring API keys, NVM paths, and other shell-profile variables are available even when the app is launched from Finder or Start Menu.

Each agent is started through `StdioAcpProvider`, which:

1. Resolves the agent configuration from `agents.json`.
2. For npm-based agents: checks `~/.vibearound/plugins/node_modules/.bin/` for the installed binary; auto-installs via `npm install` if missing.
3. Resolves the workspace directory.
4. Spawns the agent as a subprocess with stdin/stdout connected for JSON-RPC 2.0 communication.
5. Creates an `ACPPod` to hold the agent's per-route state.

## Agent switching

The active agent can be switched per session from any surface:

- **IM channels**: `/switch claude`, `/switch codex`, `/switch gemini`, `/switch opencode`
- **Web dashboard**: agent selector in chat view
- **Default agent**: configured in `settings.json`

Switching kills the current agent bridge and spawns the new agent on the next prompt.

## Session handover

Session handover lets you move a coding session from Claude Code CLI to any IM channel:

1. In Claude Code, say `/vibearound handover`
2. Claude Code reads your session ID and calls the VibeAround MCP tool
3. You get a `/pickup claude <session-id>` command to send in any IM chat
4. The IM channel resumes the session with full context

> Session handover currently works with **Claude Code** only. The handover skill is installed as `~/.claude/skills/vibearound/SKILL.md` and the MCP server config is managed automatically.

## Agent integrations

When an agent is enabled in onboarding, VibeAround installs integrations into the agent's global settings:

| Agent | MCP config | Skill file |
|---|---|---|
| Claude Code | `~/.claude/settings.json` | `~/.claude/skills/vibearound/SKILL.md` |
| Gemini CLI | `~/.gemini/settings.json` | -- |

Integrations carry a `metadata: vibearound` field for version tracking. They are:
- **Installed** on every app startup for enabled agents
- **Removed** when an agent is disabled in onboarding
- **Updated** automatically when the app version changes

## Default agent configuration

In `~/.vibearound/settings.json`:

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex"]
}
```

- `default_agent` -- the agent used when no specific agent is requested.
- `enabled_agents` -- the list of agents available for selection.

## Related pages

- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Setup Guide](Setup-Guide)
