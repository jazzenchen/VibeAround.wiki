# Setup Guide

## Development

```bash
cd src
bun install
bun run prebuild
bun run dev
```

## First run

1. Open the desktop app.
2. Complete onboarding.
3. Choose enabled agents and the default agent.
4. Configure tunnel and channels if needed.
5. Open the web dashboard and start working.

## Runtime configuration

Main settings file:

- `~/.vibearound/settings.json`

## Channel plugins

Channel plugins are discovered automatically from two locations:

1. **Project plugins** — `src/plugins/<name>/` (built-in, shipped with the repo)
2. **User plugins** — `~/.vibearound/plugins/<name>/` (user-installed)

Each plugin directory must contain:

- `plugin.json` — manifest declaring id, name, runtime, entry point, capabilities, and config schema
- `dist/main.js` — built entry point (Node.js, spawned as child process)

Plugins communicate with the host via ACP (JSON-RPC 2.0 over stdio). The host discovers all plugins at startup and starts those whose channel is configured in `settings.json`.

To build a plugin during development:

```bash
cd src/plugins/<name>
bun install
bun run build
```

## Notes

- Channel setup depends on the plugin you enable.
- Some channels use static credentials (bot tokens, app credentials).
- Some channels expose QR-based login during onboarding.
- Plugin capabilities (interactive cards, reactions, media, etc.) are declared in `plugin.json` and surfaced during onboarding.
