# Configuration Model

VibeAround stores runtime configuration in the user home directory. Project repositories do not need to contain VibeAround settings.

## Main Paths

| Path | Purpose |
|---|---|
| `~/.vibearound/settings.json` | Main app settings |
| `~/.vibearound/profiles/*.json` | Provider profile definitions and credentials |
| `~/.vibearound/workspaces/` | Default workspace area |
| `~/.vibearound/plugins/` | Installed channel plugins |
| `~/.vibearound/auth/` | Local auth token and browser pairing state |
| `~/.vibearound/logs/` | Runtime logs when enabled |

## Settings Sections

| Section | Meaning |
|---|---|
| `agents` | Enabled agents and agent preferences |
| `channels` | Messaging channel plugin credentials |
| `tunnel` | Public tunnel provider and options |
| `proxy` | HTTP proxy for API bridge traffic that opts in |
| `launcher` | Selected agent, terminal, workspace, session, and default profiles |
| `ui` | Language and desktop UI preferences |
| `updates` | Update check preferences |

## Profiles

Profiles live as JSON files so provider routes can evolve independently of main settings. A profile may include:

- provider id
- display label
- credentials
- supported API types
- model list
- context metadata
- bridge connections
- provider options

Secrets should stay local.

## Workspaces

A workspace is a local folder. Launch stores recently used workspaces and can mark one as default. Workspace paths are not copied into project files.

## Sessions

Sessions come from the agent and from VibeAround runtime metadata. **New session** is always available. Existing sessions appear when resume is supported and discoverable.

## Manual Edits

Prefer the desktop Settings and Launch pages. If you manually edit JSON:

1. Stop VibeAround or use Settings to restart services.
2. Keep valid JSON.
3. Do not commit files containing credentials.
4. Restart VibeAround if the section is only read at startup.
