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
| `enabled_agents` | string[] | `["claude"]` | List of agent kinds available for selection. Valid values: `claude`, `codex`, `cursor`, `gemini`, `kiro`, `qwen-code`, `opencode` |

### Workspaces

| Field | Type | Default | Description |
|---|---|---|---|
| `workspaces` | string[] | `[]` | User-added project folder paths |
| `default_workspace` | string | `""` (empty) | Override for the default workspace. When empty, each agent uses `~/.vibearound/workspaces/<agent-kind>-default/` |

**How workspace resolution works:**

1. If `default_workspace` is set and non-empty, all agents use that directory.
2. Otherwise, each agent gets its own default directory at `~/.vibearound/workspaces/<agent-kind>-default/`.

The built-in workspaces directory (`~/.vibearound/workspaces/`) is always included in the list of available workspaces, in addition to any user-added paths.

**Desktop UI**: the Workspaces tab (toggled via "VibeAround | Workspaces" at the top of the UI) lets you add project folders, remove them, and set the default.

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
| `whatsapp` | (none) | Auth via pairing code at runtime; currently non-functional |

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

### Tmux

| Field | Type | Default | Description |
|---|---|---|---|
| `tmux.detach_others` | boolean | `true` | Detach other tmux clients when a new session is created |

### Other

| Field | Type | Default | Description |
|---|---|---|---|
| `preview_base_url` | string | `""` | Override base URL used when the runtime constructs shareable Preview / Web Terminal URLs. Leave empty to let the runtime pick a tunnel URL automatically. |

## Auth data

Authentication state for tunneled access is not in `settings.json`. It lives under `~/.vibearound/auth/` and is managed by the pairing-code flow — see [Authentication](Authentication).

## File layout

```
~/.vibearound/
  settings.json          # main config
  auth/                  # pairing-code + owner-token data
  workspaces/            # built-in workspace directory
    claude-default/      # per-agent default workspaces
    gemini-default/
    ...
  plugins/               # channel plugin binaries + npm-based agents
    telegram/
    feishu/
    discord/
    slack/
    weixin-openclaw-bridge/
    dingtalk/
    wecom/
    qqbot/
    whatsapp/
    node_modules/        # auto-installed npm agents (claude, gemini, codex)
```

## Related pages

- [Channel Configuration](Channel-Configuration)
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Supported Agents](Supported-Agents)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
