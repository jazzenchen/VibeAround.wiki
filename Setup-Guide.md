# Setup Guide

## Prerequisites

| Dependency | Minimum version | Notes |
|---|---|---|
| Rust | 1.82+ | Compiles the core server and desktop shell |
| Node.js | 20+ | Runs channel plugins and provides `npm` for plugin installs |
| Bun | 1.3+ | Web UI build and plugin dev scripts |

On macOS, also run `xcode-select --install` once.

If you don't have them yet, follow the official install guides: [Rust](https://rust-lang.org/tools/install/), [Bun](https://bun.com/), [Node.js](https://nodejs.org/en/download/).

Each agent you enable also needs its own CLI installed. npm-distributed agents (Claude Code, Codex, Qwen Code, Kiro CLI) are auto-installed on first use. See [Supported Agents](Supported-Agents) for the full list and invocations.

## Install

### From a prebuilt DMG (macOS)

Download the latest DMG from the [Releases page](https://github.com/jazzenchen/VibeAround/releases) and drag the app into `/Applications`. First launch opens the onboarding wizard.

### Build from source (macOS / Linux / Windows)

```bash
cd src
bun install
bun run prebuild
bun run dev
```

This compiles the Rust core, builds the web UI, builds bundled channel plugins, and launches the Tauri desktop app in dev mode.

Prebuilt binaries currently ship only for macOS. Linux and Windows users can still build from source — contributions for cross-platform CI are very welcome.

See [Build and Packaging](Build-and-Packaging) for packaging, release, and plugin build detail.

## First-run onboarding

On first launch the desktop app runs an onboarding wizard:

1. **Agents** — choose which agents to enable and pick a default. Options: Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, OpenCode.
2. **Channels** — configure IM channel plugins you want active (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot). Each channel has its own auth flow (bot tokens, app credentials, QR login).
3. **Tunnel** — select a tunnel provider (ngrok, localtunnel, Cloudflare) to expose the web terminal and live preview to your phone or any browser, or choose "None" to keep everything on localhost.
4. **Workspace** — the default workspace is created automatically at `~/.vibearound/workspaces/{agent}-default`. You can add custom paths later from the Workspaces tab.

After onboarding, the desktop app switches to the Services tab and starts all configured services.

## Securing public URLs

If you enable a tunnel, the web terminal and live preview URLs are gated by a pairing code. On first visit, the browser shows a 6-digit code; send `/pair <code>` to any connected IM to authorize the browser. See [Authentication](Authentication) for the full flow.

## Post-setup configuration

All runtime config lives in `~/.vibearound/settings.json`. The desktop app writes to this file; you can also edit it directly.

### Channels

Channel plugins are discovered from two locations:

1. **Bundled plugins** — `src/plugins/<name>/` (shipped with the repo)
2. **User plugins** — `~/.vibearound/plugins/<name>/` (user-installed or onboarded)

Each plugin directory contains a `plugin.json` manifest and a `dist/main.js` entry point. Plugins communicate with the host via ACP (JSON-RPC 2.0 over stdio).

Channel plugin source repos live under the `jazzenchen/` GitHub org. The shared SDK is published to npm as [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk).

### Workspaces

The `workspaces` array holds project paths; `default_workspace` (if set) overrides per-agent resolution. Manage them through the desktop app's **Workspaces** tab.

### Tunnels

Set `tunnel.provider` in `settings.json`. Valid values: `"none"`, `"localtunnel"`, `"ngrok"`, `"cloudflare"`. See [Tunnel Configuration](Tunnel-Configuration).

### Example settings.json

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "workspaces": ["/path/to/your/project"],
  "default_workspace": "",
  "channels": {
    "telegram": { "bot_token": "..." },
    "feishu": { "app_id": "...", "app_secret": "..." },
    "discord": { "bot_token": "..." },
    "slack": { "bot_token": "...", "app_token": "..." }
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
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Build and Packaging](Build-and-Packaging)
