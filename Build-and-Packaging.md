# Build and Packaging

## Prerequisites

| Dependency | Minimum version |
|---|---|
| Rust | 1.82+ |
| Node.js | 20+ |
| Bun | 1.3+ |

## Build from source

```bash
cd src
bun install
bun run prebuild
bun run dev
```

This performs the following steps:

1. `bun install` -- installs all Node.js dependencies for the web UI and plugins.
2. `bun run prebuild` -- runs code generation and pre-build tasks (e.g. compiling Tailwind, generating types).
3. `bun run dev` -- compiles the Rust core, builds the web UI, and launches the Tauri desktop app in development mode.

## Plugin builds

Each channel plugin has its own build step. To build a plugin during development:

```bash
cd src/plugins/<name>
bun install
bun run build
```

This produces the `dist/main.js` entry point that the host loads at runtime.

The shared SDK ([@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)) is published to npm and used as a dependency by each plugin. Each plugin has its own GitHub repository under `jazzenchen/`.

Bundled plugins (Telegram, Feishu, Discord, Slack, DingTalk, WeCom, QQ Bot, WeChat, WhatsApp) are built as part of the main prebuild step.

## Release builds

Pre-built release DMGs for Apple Silicon (aarch64) are available on the [GitHub Releases](https://github.com/jazzenchen/VibeAround/releases) page. Each release is Developer ID signed, notarized, and stapled by Apple.

To build a release DMG from source:

```bash
cd src
./build.sh
```

The `build.sh` script runs `cargo tauri build`, then signs, notarizes, and staples the DMG. The output is at `src/target/release/bundle/dmg/VibeAround_<version>_aarch64.dmg`.

Prerequisites for release builds:
- Apple Developer ID certificate installed in Keychain
- `apple-sign.config` with notarization credentials (Apple ID, team ID, app-specific password)

## Development workflow

The typical development cycle:

1. Run `bun run dev` from the `src/` directory to start the full stack.
2. The Tauri desktop app opens with hot-reload for the web UI.
3. Changes to Rust code require a restart; web UI changes reload automatically.
4. Plugin changes require rebuilding the plugin (`bun run build` in the plugin directory) and restarting the host.

### Plugin development

When developing a new channel plugin:

1. Create a new directory under `src/plugins/<name>/` or `~/.vibearound/plugins/<name>/`.
2. Install the SDK: `npm install @vibearound/plugin-channel-sdk`.
3. Create a `plugin.json` manifest declaring the plugin's id, name, runtime, entry point, capabilities, and config schema.
4. Implement the plugin using the SDK's base classes and `BlockRenderer`.
5. Build with `bun run build` and restart the host.

See the [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk) for the full guide.

## Related pages

- [Setup Guide](Setup-Guide)
- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
