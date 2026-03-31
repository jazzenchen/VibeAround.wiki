# Configuration Model

All runtime configuration lives in a single file:

```
~/.vibearound/settings.json
```

The desktop app's onboarding wizard and settings UI write to this file. You can also edit it directly.

## Full reference

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex"],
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
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    },
    "whatsapp": {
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
| `enabled_agents` | string[] | `["claude"]` | List of agent kinds available for selection. Valid values: `claude`, `gemini`, `opencode`, `codex` |

### Workspaces

The workspace system replaced the old `working_dir` field. Workspaces are project folders where agents operate.

| Field | Type | Default | Description |
|---|---|---|---|
| `workspaces` | string[] | `[]` | User-added project folder paths |
| `default_workspace` | string | `""` (empty) | Override for the default workspace. When empty, the runtime uses `~/.vibearound/workspaces/<agent>-default/` |

**How workspace resolution works:**

1. If `default_workspace` is set and non-empty, all agents use that directory
2. If `default_workspace` is empty or absent, each agent gets its own default directory at `~/.vibearound/workspaces/<agent-kind>-default/`

The built-in workspaces directory (`~/.vibearound/workspaces/`) is always included in the list of available workspaces, in addition to any user-added paths.

**Desktop UI**: The desktop app has a Workspaces tab (toggled via "VibeAround | Workspaces" at the top of the UI) where you can add project folders, remove them, and set the default workspace.

**Backward compatibility**: If the old `working_dir` field is present and the new `workspaces` / `default_workspace` fields are absent, `working_dir` is treated as `default_workspace`.

**Known limitation**: Workspace settings are saved via the desktop UI, but the `/workspaces` chat command for switching workspaces at runtime is not yet implemented.

### Channels

The `channels` object is a map of plugin name to plugin-specific configuration. Each entry is passed to the corresponding plugin process during initialization.

```json
{
  "channels": {
    "<plugin-name>": {
      "<plugin-specific-fields>": "...",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

See [Channel Configuration](Channel-Configuration) for per-channel setup details.

| Channel key | Required fields | Notes |
|---|---|---|
| `ws` | (none) | Built-in WebSocket channel for the web dashboard |
| `telegram` | `bot_token` | BotFather token |
| `feishu` | `app_id`, `app_secret` | Feishu Open Platform credentials |
| `discord` | `bot_token` | Discord Developer Portal token |
| `weixin-openclaw-bridge` | (none) | Auth via QR code at runtime |
| `whatsapp` | (none) | Auth via pairing code at runtime; currently non-functional |

**Verbose options** (available on all channels):

| Field | Type | Default | Description |
|---|---|---|---|
| `verbose.show_thinking` | boolean | `false` | Show agent thinking blocks in channel output |
| `verbose.show_tool_use` | boolean | `false` | Show tool-use blocks in channel output |

### Tunnel

The tunnel section controls how the web dashboard is exposed to the internet.

```json
{
  "tunnel": {
    "provider": "cloudflare"
  }
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `tunnel.provider` | string | `"localtunnel"` | Tunnel provider. Valid values: `localtunnel`, `ngrok`, `cloudflare`, `none` |

Setting `provider` to `"none"` disables the tunnel entirely. No tunnel process is spawned and the dashboard is only accessible on localhost.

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

**Localtunnel**: No additional configuration needed. The runtime spawns `npx localtunnel --port 12358` automatically. The onboarding UI includes a Local Tunnel option for easy setup.

See [Tunnel Configuration](Tunnel-Configuration) for detailed setup guides for each provider.

### Tmux

| Field | Type | Default | Description |
|---|---|---|---|
| `tmux.detach_others` | boolean | `true` | Detach other tmux clients when a new session is created |

### Other

| Field | Type | Default | Description |
|---|---|---|---|
| `preview_base_url` | string | `""` | Override base URL for preview/static file serving |

## File location

The settings file and all runtime data live under the VibeAround data directory:

```
~/.vibearound/
  settings.json          # main config
  workspaces/            # built-in workspace directory
    claude-default/      # per-agent default workspace
    gemini-default/
    ...
  plugins/               # channel plugin binaries
    telegram/
    feishu/
    discord/
    weixin-openclaw-bridge/
    whatsapp/
```

## Related pages

- [Channel Configuration](Channel-Configuration)
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Supported Agents](Supported-Agents)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
