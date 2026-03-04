# Setup Guide

## Requirements

- Bun 1.3+
- Rust 1.78+ (update with `rustup update stable` if needed)

## Install Path

Clone the repo, then use `src/` as your working directory:

```
VibeAround/src/
```

## Configuration

All runtime config (tunnel, Telegram, Feishu, working dir) is read from `src/settings.json`. This file is gitignored. Copy `src/settings.json.example` to `src/settings.json` and fill in the values you need.

See [Channel Configuration](Channel-Configuration) and [Tunnel Configuration](Tunnel-Configuration) for detailed setup guides.

### settings.json Structure

| Path | Description |
|------|-------------|
| `tunnel.provider` | `"localtunnel"` (default), `"ngrok"`, or `"cloudflare"` |
| `tunnel.ngrok.auth_token` | Ngrok auth token (required if provider is ngrok) |
| `tunnel.ngrok.domain` | Optional reserved ngrok domain (e.g. `myapp.ngrok.io`) |
| `tunnel.cloudflared.tunnel_token` | Cloudflare tunnel token |
| `tunnel.cloudflared.hostname` | Cloudflare public hostname (e.g. `vibe.yourdomain.com`) |
| `preview_base_url` | Optional base URL for preview links (overrides tunnel URL) |
| `channels.telegram.bot_token` | Telegram bot token from [@BotFather](https://t.me/BotFather); omit to disable |
| `channels.telegram.streaming.enable` | Enable streaming output via message editing (default: `false`) |
| `channels.telegram.streaming.edit_interval_ms` | Min ms between edit_message calls when streaming (default: `100`) |
| `channels.telegram.verbose.show_thinking` | Show agent thinking blocks (default: `false`) |
| `channels.telegram.verbose.show_tool_use` | Show tool calls/results (default: `false`) |
| `channels.feishu.app_id` | Feishu app ID (from open platform); omit to disable |
| `channels.feishu.app_secret` | Feishu app secret |
| `channels.feishu.streaming.enable` | Enable streaming output via message editing (default: `false`) |
| `channels.feishu.streaming.edit_interval_ms` | Min ms between edit_message calls when streaming (default: `200`) |
| `channels.feishu.verbose.show_thinking` | Show agent thinking blocks (default: `false`) |
| `channels.feishu.verbose.show_tool_use` | Show tool calls/results (default: `false`) |
| `tmux.detach_others` | Detach other clients when attaching to tmux session (default: `true`) |
| `working_dir` | Root for job workspaces, absolute path. Default: `~/VibeAround` |
| `default_agent` | Default agent: `claude`, `gemini`, `opencode`, `codex` (default: `claude`) |

### Minimal Example (Telegram + Localtunnel)

```json
{
  "tunnel": { "provider": "localtunnel" },
  "channels": {
    "telegram": { "bot_token": "YOUR_TELEGRAM_BOT_TOKEN" }
  }
}
```

### Full Example (Feishu + Ngrok + Streaming)

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-reserved.ngrok.io"
    }
  },
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN",
      "streaming": { "enable": true, "edit_interval_ms": 100 }
    },
    "feishu": {
      "app_id": "YOUR_FEISHU_APP_ID",
      "app_secret": "YOUR_FEISHU_APP_SECRET",
      "streaming": { "enable": true, "edit_interval_ms": 200 }
    }
  }
}
```

## Steps (First-Time or After Pulling Changes)

### 1. Install Dependencies

```bash
cd src
bun install
```

### 2. Build Web Dashboard and Tray UI

```bash
bun run prebuild
```

This runs `desktop-tray:build` then `web:build`, producing `web/dist` and `desktop-tray/dist`.

### 3. Run the App

```bash
bun run dev
```

This starts the Tauri desktop process (tray, web server, tunnel, IM bots).

After the app is running:

- Tray menu → **Open Web Dashboard** opens the browser at `http://127.0.0.1:5182`
- Tunnel URL and password are printed in the terminal
- Tray menu → **Open tunnel URL** opens the public dashboard link

If you use Feishu, you need the tunnel URL from this step to configure the webhook.

### After First Run

- Day-to-day: just `bun run dev`
- If you changed `web/` or `desktop-tray/` code: run `bun run prebuild` first
- For a full desktop app bundle: `bun run build`

## Run Without Desktop (Standalone Server)

No tray, no tunnel — local-only HTTP server:

```bash
cd src
bun run prebuild   # ensure web/dist exists
bun run server:dev
```

Dashboard at `http://127.0.0.1:5182`. Does not start tunnel or IM bots.
