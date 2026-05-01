# Configuration Model

All runtime configuration lives in a single file:

```
~/.vibearound/settings.json
```

The desktop app's onboarding wizard and Workspaces tab write to this file. You can also edit it directly.

## Full reference

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "default_profiles": {
    "codex": "openrouter-main"
  },
  "workspaces": ["/path/to/project-a", "/path/to/project-b"],
  "default_workspace": "/path/to/project-a",
  "channels": {
    "ws": {
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "telegram": {
      "bot_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "feishu": {
      "app_id": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "discord": {
      "bot_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "slack": {
      "bot_token": "...",
      "app_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    },
    "dingtalk": {
      "app_key": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "wecom": {
      "bot_id": "...",
      "bot_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "qqbot": {
      "app_id": "...",
      "app_token": "...",
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  },
  "tunnel": {
    "provider": "cloudflare",
    "ngrok": {
      "auth_token": "...",
      "domain": "your-subdomain.ngrok-free.app"
    },
    "cloudflare": {
      "tunnel_token": "...",
      "hostname": "your-hostname.example.com"
    }
  },
  "preview_base_url": "",
  "tmux": {
    "detach_others": true
  }
}
```

## Sections

### Agents

| Field | Type | Default | Description |
|---|---|---|---|
| `default_agent` | string | `"claude"` | Agent used when starting new sessions |
| `enabled_agents` | string[] | all registered agents | List of agent kinds available for selection. Valid values: `claude`, `codex`, `cursor`, `gemini`, `kiro`, `qwen-code`, `opencode` |
| `default_profiles` | object | `{}` | Optional map of agent id to saved model profile id for Agent Launch and sessions that use a model profile |

### Workspaces

| Field | Type | Default | Description |
|---|---|---|---|
| `workspaces` | string[] | `[]` | User-added project folder paths |
| `default_workspace` | string | `""` (empty) | Override for the default workspace. When empty, each agent uses `~/.vibearound/workspaces/<agent-kind>-default/` |

**How workspace resolution works:**

1. If `default_workspace` is set and non-empty, sessions and launches use that directory.
2. Otherwise, VibeAround uses the built-in workspace root at `~/.vibearound/workspaces/`.

The built-in workspaces directory (`~/.vibearound/workspaces/`) is always included in the list of available workspaces, in addition to any user-added paths.

**Desktop UI**: the Workspaces tab lets you add project folders, remove them, and set the default.

**Backward compatibility**: if the old `working_dir` field is present and the new `workspaces` / `default_workspace` fields are absent, `working_dir` is treated as `default_workspace`.

### Channels

The `channels` object is a map of plugin name to plugin-specific configuration. Each entry is passed to the corresponding plugin process during initialization.

See [Channel Configuration](Channel-Configuration) for per-channel setup details.

| Channel key | Required fields | Notes |
|---|---|---|
| `ws` | (none) | Built-in WebSocket channel for Web Chat |
| `telegram` | `bot_token` | BotFather token |
| `feishu` | `app_id`, `app_secret` | Feishu Open Platform credentials |
| `discord` | `bot_token` | Discord Developer Portal token |
| `slack` | `bot_token`, `app_token` | Bot token + App-Level Token (Socket Mode) |
| `weixin-openclaw-bridge` | (none) | Auth via QR code at runtime |
| `dingtalk` | `app_key`, `app_secret` | DingTalk app with Stream mode enabled |
| `wecom` | `bot_id`, `bot_secret` | WeCom custom bot |
| `qqbot` | `app_id`, `app_token` | QQ Open Platform credentials |

**Verbose options** (available on all channels):

| Field | Type | Default | Description |
|---|---|---|---|
| `verbose.show_thinking` | boolean | `false` | Show agent thinking blocks in channel output |
| `verbose.show_tool_use` | boolean | `false` | Show tool-use blocks in channel output |

### Tunnel

The tunnel section controls how the web dashboard, Web Terminal, and Live Preview URLs are exposed to the internet.

```json
{
  "tunnel": {
    "provider": "cloudflare"
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `tunnel.provider` | string | `"none"` | Tunnel backend. Valid values: `none`, `localtunnel`, `ngrok`, `cloudflare` |

Setting `provider` to `"none"` disables the tunnel entirely. No tunnel process is spawned; web surfaces are only accessible on localhost.

**Ngrok settings** (under `tunnel.ngrok`):

| Field | Type | Description |
|---|---|---|
| `auth_token` | string | Ngrok auth token from the ngrok dashboard |
| `domain` | string | Custom ngrok domain (optional) |

**Cloudflare settings** (under `tunnel.cloudflare`):

| Field | Type | Description |
|---|---|---|
| `tunnel_token` | string | Cloudflare Tunnel token |
| `hostname` | string | Custom hostname for the tunnel |

**Localtunnel**: no additional configuration. The runtime spawns `npx localtunnel --port 12358` automatically.

See [Tunnel Configuration](Tunnel-Configuration) for detailed setup guides per backend.

### Model profiles and launcher preferences

Saved model profiles are not embedded directly in `settings.json`. They live as individual files under `~/.vibearound/profiles/`.

Use [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch) for the model profile JSON field reference, provider/API type matrix, and manual examples.

`settings.json` only stores the defaults:

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main",
    "claude": "kimi-main"
  }
}
```

Related files:

| Path | Purpose |
|---|---|
| `~/.vibearound/profiles/<id>.json` | Saved model profile definition and credentials |
| `~/.vibearound/profile-state/<id>/` | Rendered config files used for an agent launch with a model profile |
| `~/.vibearound/launcher.json` | Preferred terminal app and launch workspace |

The built-in provider catalog currently includes Moonshot/Kimi, DeepSeek, OpenRouter, MiniMax, Z.AI/GLM, Google Gemini, Azure OpenAI, and Custom.

### Tmux

| Field | Type | Default | Description |
|---|---|---|---|
| `tmux.detach_others` | boolean | `true` | Detach other tmux clients when a new session is created |

### Other

| Field | Type | Default | Description |
|---|---|---|---|
| `preview_base_url` | string | `""` | Override base URL used when the runtime constructs shareable Preview / Web Terminal URLs. Leave empty to let the runtime pick a tunnel URL automatically. |

## Auth data

Authentication state for web/MCP access is not in `settings.json`. The current daemon token is written to `~/.vibearound/auth.json` on every server start, and public browser pairing uses that token when issuing the `va_owner` cookie. Pairing sessions themselves are short-lived and in-memory. See [Authentication](Authentication).

## File layout

```
~/.vibearound/
  settings.json          # main config
  auth.json              # current daemon auth token + port
  launcher.json          # terminal + launch workspace preferences
  profiles/              # saved model profiles
    openrouter-main.json
  profile-state/         # rendered config/env files for agent launches with model profiles
  workspaces/            # built-in workspace directory
  plugins/               # channel plugin binaries + npm-based agents
    telegram/
    feishu/
    discord/
    slack/
    weixin-openclaw-bridge/
    dingtalk/
    wecom/
    qqbot/
    node_modules/        # auto-installed npm ACP adapters
  logs/
    onboarding/          # onboarding install logs
```

## Related pages

- [Channel Configuration](Channel-Configuration)
- [Channel Plugins](Channel-Plugins)
- [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Supported Agents](Supported-Agents)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
