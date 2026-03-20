# Setup Guide

This page documents installation, configuration, and runtime setup for the current VibeAround architecture.

## Prerequisites

- Rust 1.78+
- Bun 1.3+
- Node.js 18+ (for channel plugins)
- `tmux` (recommended for multi-device persistent sessions)

## Build and Run

```bash
cd src
bun install
bun run prebuild
bun run dev
```

After startup, open the web dashboard from the tray menu. Tunnel URL and password are printed in terminal logs.

## Configuration Location

Current versions load config from:

- `~/.vibearound/settings.json`

Not from repository path `src/settings.json`. The in-repo file is only a seed for development.

## Channel Plugins (IM Bots)

VibeAround runs each IM channel as a separate Node.js channel plugin process, connected to host by stdio JSON-RPC 2.0.

### Plugin loading path

For each enabled channel in `~/.vibearound/settings.json`, host tries to load plugin entry:

- `~/.vibearound/plugins/<channel_name>/dist/main.js`

Examples:

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

### Official plugin sources (git repositories)

Official channel plugin source code is maintained in separate repositories:

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

Build from source:

```bash
# Telegram
git clone https://github.com/jazzenchen/vibearound-plugin-telegram.git
cd vibearound-plugin-telegram
npm install
npm run build

# Feishu
git clone https://github.com/jazzenchen/vibearound-plugin-feishu.git
cd vibearound-plugin-feishu
npm install
npm run build
```

Install to runtime plugin directory:

- copy `vibearound-plugin-telegram` to `~/.vibearound/plugins/telegram`
- copy `vibearound-plugin-feishu` to `~/.vibearound/plugins/feishu`

Validate that both target directories contain `dist/main.js`.

### Configure credentials

Edit `~/.vibearound/settings.json`:

```json
{
  "channels": {
    "telegram": {
      "bot_token": "PASTE_BOT_TOKEN_HERE"
    },
    "feishu": {
      "app_id": "PASTE_APP_ID_HERE",
      "app_secret": "PASTE_APP_SECRET_HERE"
    }
  }
}
```

## Tunnel Setup

Configure tunnel provider in `~/.vibearound/settings.json`:

- `cloudflare`
- `ngrok`
- `localtunnel` (if enabled in your runtime)

See dedicated tunnel wiki page for full provider-specific setup.

## Roadmap Note

The next major architecture step is CLI pluginization: making agent CLI adapters loadable as plugins, similar to current channel plugins.
