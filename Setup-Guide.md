# Setup Guide

## Installation options

Pick the path that matches what you are doing:

- **Desktop user** — download the prebuilt app for your OS from the [Releases page](https://github.com/jazzenchen/VibeAround/releases).
- **Source developer** — install Rust, Bun, and Node.js, then run the Tauri dev stack from `src/`.
- **Plugin developer** — also work with the channel plugin repositories and the npm SDK.

Prebuilt packages currently cover:

| OS | Package | Notes |
|---|---|---|
| macOS | DMG | Apple Silicon build, signed and notarized |
| Windows | x64 setup / MSI / portable ZIP | Installers register the desktop app; the ZIP can run without installation |
| Linux / Ubuntu | x64 AppImage / deb | AppImage can be run directly; deb installs through the system package manager |

Each agent still needs its own CLI credentials or login. VibeAround can install some ACP adapters on first use, but it does not replace vendor authentication.

## Runtime prerequisites

For the prebuilt app:

- **Node.js 24 LTS recommended** — used for channel plugins and npm-installed ACP adapters; Node 20+ may work, but 24 is the current documented target.
- **Agent CLIs / logins** — install or log in to the agent providers you plan to use. See [Supported Agents](Supported-Agents).
- **Channel credentials** — bot tokens, app credentials, or QR login depending on the IM channel.

For source development:

| Dependency | Version | Notes |
|---|---|---|
| Rust | 1.82+ | Compiles `core`, `server`, and the Tauri shell |
| Bun | 1.3+ | Runs the JS workspace and Vite builds |
| Node.js | 24 LTS recommended | Provides `node` and `npm` for plugin and ACP installs |

On macOS, also run `xcode-select --install` once. On Linux, install the WebKitGTK/Tauri system dependencies required by your distro.

## Install prebuilt packages

### macOS

Download the latest DMG from the Releases page, open it, and drag VibeAround into `/Applications`. First launch opens the onboarding wizard.

### Windows

Download the setup executable or MSI from the Releases page and run it. If you prefer not to install, download the portable ZIP, extract it, and run `VibeAround.exe` from the extracted directory. The portable ZIP also includes the `vibearound-hook.exe` sidecar used by terminal launch and handover flows.

### Linux / Ubuntu

Use either package:

```bash
chmod +x VibeAround_*_amd64.AppImage
./VibeAround_*_amd64.AppImage
```

or:

```bash
sudo apt install ./VibeAround_*_amd64.deb
```

### Direct v0.5.5 downloads

| Platform | Asset |
|---|---|
| macOS Apple Silicon | [VibeAround_0.5.5_arm64.dmg](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_arm64.dmg) |
| Windows x64 setup | [VibeAround_0.5.5_x64-setup.exe](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64-setup.exe) |
| Windows x64 MSI | [VibeAround_0.5.5_x64_en-US.msi](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64_en-US.msi) |
| Windows portable ZIP | [VibeAround-win-0.5.5-portable.zip](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround-win-0.5.5-portable.zip) |
| Linux AppImage | [VibeAround_0.5.5_amd64.AppImage](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.AppImage) |
| Linux deb | [VibeAround_0.5.5_amd64.deb](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.deb) |

## Run from source

```bash
cd src
bun install
bun run dev
```

`bun run dev` starts the Tauri desktop app in development mode. The desktop UI runs on Vite, and the Rust daemon listens on `http://127.0.0.1:12358`.

When you are editing the browser dashboard specifically, run its Vite server too:

```bash
cd src
bun run web:dev
```

Then open `http://127.0.0.1:5180/va/`. Port `5180` is only the web dev server; it proxies API and WebSocket calls to the backend on `12358`.

See [Build and Packaging](Build-and-Packaging) for source build and packaging details.

## Server-only setup

You can run VibeAround without the Tauri desktop app. This is useful for headless machines, SSH boxes, or users who prefer to manage configuration files directly.

From source:

```bash
cd src
bun install
bun run web:build
bun run server:dev
```

The standalone server uses the same runtime as the desktop app. It reads `~/.vibearound/settings.json`, serves the dashboard at `http://127.0.0.1:12358/va/`, starts configured channel plugins, and starts the configured tunnel provider.

Manual setup responsibilities:

1. Create or edit `~/.vibearound/settings.json`.
2. Install any channel plugins you enable under `~/.vibearound/plugins/<channel>/`.
3. Install or authenticate the agent CLIs you plan to use.
4. Add MCP/skill integration to agent configs manually if you want agents to call VibeAround tools such as preview, markdown preview, workspace registration, or handover.
5. Create model profile JSON files manually if you want Agent Launch with a model profile without using the Agent Launch UI.

### Minimal server-only settings

```json
{
  "default_agent": "codex",
  "enabled_agents": ["codex", "claude"],
  "workspaces": ["/path/to/project"],
  "default_workspace": "/path/to/project",
  "channels": {},
  "tunnel": {
    "provider": "none"
  }
}
```

Add channel credentials under `channels` only for the plugins you actually installed. See [Channel Configuration](Channel-Configuration) for exact fields.

### Manual channel plugin install

Example for Telegram:

```bash
mkdir -p ~/.vibearound/plugins
git clone https://github.com/jazzenchen/vibearound-plugin-telegram ~/.vibearound/plugins/telegram
cd ~/.vibearound/plugins/telegram
npm install
npm run build
```

Then add the channel config:

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### Manual MCP / skill integration

The desktop onboarding flow normally writes MCP config and skills into each enabled agent. In server-only mode, either run desktop onboarding once, or add the MCP endpoint manually.

For local agents running on the same machine, the endpoint is:

```text
http://127.0.0.1:12358/va/mcp
```

For non-loopback access, use the current token from `~/.vibearound/auth.json` after the server starts:

```text
http://127.0.0.1:12358/va/mcp?token=<token>
```

Agent config formats differ. See [Supported Agents](Supported-Agents#per-agent-integration-paths) for the config paths. Two common examples:

```json
{
  "mcpServers": {
    "vibearound": {
      "type": "http",
      "url": "http://127.0.0.1:12358/va/mcp"
    }
  }
}
```

```toml
[mcp_servers.vibearound]
url = "http://127.0.0.1:12358/va/mcp"
```

### Manual model profiles

Saved model profiles live at `~/.vibearound/profiles/<id>.json`. See [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch) for the full field reference, provider matrix, and examples for Claude Code, Codex, Gemini CLI, and OpenCode. A minimal OpenRouter profile looks like:

```json
{
  "id": "openrouter-main",
  "label": "OpenRouter",
  "provider": "openrouter",
  "auth_mode": "api_key",
  "api_types": ["openai-chat"],
  "credentials": {
    "api_key": "YOUR_API_KEY"
  },
  "overrides": {
    "openai-chat": {
      "model": "openai/gpt-4.1"
    }
  }
}
```

Then point an agent at it from `settings.json`:

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main"
  }
}
```

## First-run onboarding

On first launch the desktop app runs an onboarding wizard:

1. **Agent Launch** — choose enabled agents, pick a default agent, and optionally create model profiles for provider-backed launches.
2. **Channels** — configure IM plugins you want active: Telegram, Feishu/Lark, Discord, Slack, WeChat, DingTalk, WeCom, or QQ Bot.
3. **Tunnel** — select ngrok, localtunnel, Cloudflare, or "None". Tunnels expose the web dashboard and previews beyond localhost.
4. **Confirm** — install required integrations, channel plugins, MCP entries, and skills.

After onboarding, the desktop app starts the configured services. Use **Launch** for Agent Launch and model profiles, **Status** for runtime state, **Previews** for active preview links, and **Workspaces** for project paths.

## Securing public URLs

Local browser access on `localhost`, `127.0.0.1`, and `::1` does not require pairing. If you enable a tunnel, public dashboard and preview URLs are gated by a pairing code. On first public visit, the browser shows a 6-digit code; send `/pair <code>` to any connected IM to authorize that browser. See [Authentication](Authentication) for the full flow.

## Post-setup configuration

All runtime config lives in `~/.vibearound/settings.json`. The desktop app writes to this file; you can also edit it directly.

### Channels

Channel plugins are discovered from two locations:

1. **Development plugins** — `src/plugins/<name>/` when you have plugin repositories checked out locally
2. **User plugins** — `~/.vibearound/plugins/<name>/` installed by onboarding or added manually

Each plugin directory contains a `plugin.json` manifest and a `dist/main.js` entry point. Plugins communicate with the host via ACP (JSON-RPC 2.0 over stdio).

Channel plugin source repos live under the `jazzenchen/` GitHub org. The shared SDK is published to npm as [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk).

### Model profiles for Agent Launch

Saved model profiles live in `~/.vibearound/profiles/<id>.json`. A model profile stores provider metadata, auth mode, credentials, API type support, and model/base URL overrides. Launch preferences live in `~/.vibearound/launcher.json`; rendered profile state is written under `~/.vibearound/profile-state/`. The model profile format and common provider examples are covered in [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch).

### Workspaces

The `workspaces` array holds project paths; `default_workspace` (if set) becomes the launch/session working directory. When it is empty, VibeAround uses `~/.vibearound/workspaces/`. Manage paths through the desktop app's **Workspaces** tab.

### Tunnels

Set `tunnel.provider` in `settings.json`. Valid values: `"none"`, `"localtunnel"`, `"ngrok"`, `"cloudflare"`. See [Tunnel Configuration](Tunnel-Configuration).

### Example settings.json

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "default_profiles": {
    "codex": "openrouter-main"
  },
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
- [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch)
- [Channel Plugins](Channel-Plugins)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Build and Packaging](Build-and-Packaging)
