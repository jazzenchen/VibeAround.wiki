# Setup Guide

This page explains how to install, configure, and launch VibeAround on a local machine.

## Prerequisites

Install the following first:

- Rust 1.78 or newer
- Bun 1.3 or newer
- Node.js 18 or newer
- `tmux` (recommended for persistent sessions)

## Repository layout

Most runtime and build work happens inside `src/`.

```bash
cd src
```

## Install dependencies

```bash
bun install
```

## Prepare frontend assets

```bash
bun run prebuild
```

This prepares the frontend assets used by the desktop and server runtime.

## Start the development environment

```bash
bun run dev
```

Typical development startup includes:

- desktop tray frontend
- web frontend
- Rust server
- desktop app shell

## First-run flow

After startup:

1. open the desktop app
2. finish onboarding
3. choose enabled agents and the default agent
4. open the web dashboard from the tray or desktop UI

## Configuration path

The active runtime configuration lives at:

- `~/.vibearound/settings.json`

This is the main source of truth at runtime. Files inside the repository are not the user-facing configuration source.

## Runtime directories

Common runtime paths:

- configuration: `~/.vibearound/settings.json`
- channel plugins: `~/.vibearound/plugins/<channel>/dist/main.js`
- user data and app state: under `~/.vibearound/`

## Installing channel plugins

Channel plugins are separate runtime components. Official plugin repositories:

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

A plugin must be built and placed under:

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

See [Channel Configuration](Channel-Configuration) for details.

## Tunnel setup

If you want to access the dashboard outside the local network, configure a tunnel provider.

Supported providers:

- Localtunnel
- Ngrok
- Cloudflare Tunnel

See [Tunnel Configuration](Tunnel-Configuration).

## Recommended verification checklist

After installation, verify these items:

- the desktop app opens successfully
- the web dashboard loads
- terminal sessions can be created
- at least one enabled agent is available
- if configured, channel plugins start successfully
- if configured, the tunnel exposes the dashboard URL

## Related pages

- [Product Surfaces](Product-Surfaces)
- [Architecture](Architecture)
- [Configuration Model](Configuration-Model)
- [Build and Packaging](Build-and-Packaging)
