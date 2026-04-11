# Setup Guide

## Prerequisites

| Dependency | Minimum version | Notes |
|---|---|---|
| Rust | 1.82+ | Needed to compile the core server and desktop shell |
| Node.js | 20+ | Required by channel plugins |
| Bun | 1.3+ | Used for the web UI build and plugin dev scripts |

You also need the CLI for whichever agents you plan to enable (e.g. `claude`, `gemini`, `opencode`, `codex`, `cursor`, `kiro`, `qwen`). npm-based agents (Claude Code, Gemini CLI, Codex CLI) are auto-installed on first use. See [Supported Agents](Supported-Agents) for details.

## Build from source

```bash
cd src
bun install
bun run prebuild
bun run dev
```

This compiles the Rust core, builds the web UI, builds bundled channel plugins, and launches the Tauri desktop app in development mode.

Pre-built release DMGs for Apple Silicon are available on the [GitHub Releases](https://github.com/jazzenchen/VibeAround/releases) page. See [Build and Packaging](Build-and-Packaging) for building from source.

## First-run onboarding

When you launch the desktop app for the first time, the onboarding wizard walks you through initial setup:

1. **Agents** -- choose which agents to enable and pick a default. All seven agents are available: Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, and OpenCode.
2. **Channels** -- configure IM channel plugins you want to activate (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot). Each channel has its own auth flow (bot tokens, app credentials, QR login).
3. **Tunnel** -- optionally select a tunnel provider to expose the web dashboard publicly. You can also choose "None" to disable tunneling entirely.
4. **Workspaces** -- the default workspace is created automatically at `~/.vibearound/workspaces/{agent}-default`. You can add custom workspace paths later.

After onboarding completes, the desktop app switches to the Services tab and starts all configured services.

## Post-setup configuration

### Channels

Channel plugins are discovered from two locations:

1. **Bundled plugins** -- `src/plugins/<name>/` (shipped with the repo)
2. **User plugins** -- `~/.vibearound/plugins/<name>/` (user-installed)

Each plugin directory must contain a `plugin.json` manifest and a `dist/main.js` entry point. Plugins communicate with the host via ACP (JSON-RPC 2.0 over stdio). The host discovers all plugins at startup and starts those whose channel is configured in `settings.json`.

Channel plugin source repos live under the `jazzenchen/` GitHub org. The shared SDK is published to npm:

```bash
npm install @vibearound/plugin-channel-sdk
```

### Workspaces

The `workspaces` array in `~/.vibearound/settings.json` holds the list of workspace paths. The `default_workspace` field, if set, overrides automatic workspace resolution.

You can manage workspaces from the desktop app's **Workspaces** tab, which lets you add, remove, and set the default workspace.

### Tunnels

Set `tunnel.provider` in `settings.json`. Valid values are `"none"`, `"localtunnel"`, `"ngrok"`, and `"cloudflare"`. See [Tunnel Configuration](Tunnel-Configuration) for details.

### Settings file

All runtime config lives in `~/.vibearound/settings.json`. Example:

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex", "cursor", "kiro", "qwen"],
  "workspaces": ["/path/to/your/project"],
  "default_workspace": "",
  "channels": {
    "telegram": { "bot_token": "..." },
    "feishu": { "app_id": "...", "app_secret": "..." },
    "discord": { "bot_token": "..." }
  },
  "tunnel": {
    "provider": "cloudflare",
    "cloudflare": { "tunnel_token": "...", "hostname": "..." }
  }
}
```

## Related pages

- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)
- [Tunnel Configuration](Tunnel-Configuration)
- [Channel Plugins](Channel-Plugins)
- [Build and Packaging](Build-and-Packaging)
