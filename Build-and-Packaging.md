# Build and Packaging

## Prerequisites

| Dependency | Minimum version |
|---|---|
| Rust | 1.82+ |
| Node.js | 20+ |
| Bun | 1.3+ |

On macOS, also run `xcode-select --install` once.

## Build from source

```bash
cd src
bun install
bun run prebuild
bun run dev
```

Steps:

1. `bun install` — installs Node.js dependencies for the web UI and bundled plugins.
2. `bun run prebuild` — runs code generation and pre-build tasks (Tailwind, type generation, plugin builds).
3. `bun run dev` — compiles the Rust core, builds the web UI, and launches the Tauri desktop app in dev mode.

For a release build:

```bash
cd src
bun run build
```

This produces a Tauri bundle at `src/target/release/bundle/`. On macOS you get a DMG; on Linux an AppImage / deb; on Windows an MSI.

## Release distribution

Prebuilt DMGs for macOS are published on the [Releases page](https://github.com/jazzenchen/VibeAround/releases). Linux and Windows users currently need to build from source — contributions for cross-platform CI are very welcome.

## Plugin builds

Each bundled channel plugin has its own build step. During development:

```bash
cd src/plugins/<name>
bun install
bun run build
```

This produces the `dist/main.js` entry point that the host loads at runtime.

The shared SDK ([@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)) is published to npm and used as a dependency by each plugin. Each plugin has its own GitHub repository under `jazzenchen/`.

Bundled plugins (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot, WhatsApp) are built as part of the main prebuild step.

## Development workflow

The typical development cycle:

1. Run `bun run dev` from `src/` to start the full stack.
2. The Tauri desktop app opens with hot-reload for the web UI.
3. Rust changes require a restart; web UI changes reload automatically.
4. Plugin changes require rebuilding the plugin (`bun run build` in the plugin directory) and restarting the host.

### Plugin development

To create a new channel plugin:

1. Create a new directory under `src/plugins/<name>/` or `~/.vibearound/plugins/<name>/`.
2. Install the SDK: `npm install @vibearound/plugin-channel-sdk`.
3. Create a `plugin.json` manifest declaring the plugin's id, name, runtime, entry point, capabilities, and config schema.
4. Implement the plugin using the SDK's base classes and `BlockRenderer`.
5. Build with `bun run build` and restart the host.

See the [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk) for the full guide, and the [Channel Plugins](Channel-Plugins) page for the end-to-end skeleton.

## Cross-platform status

| Platform | Build from source | Prebuilt binary |
|---|---|---|
| macOS | ✅ | ✅ (DMG on Releases) |
| Linux | ✅ | — |
| Windows | ✅ | — |

The codebase has no platform-specific blockers. CI for Linux and Windows DMG / MSI / AppImage builds is on the roadmap and would be a great first contribution.

## Related pages

- [Setup Guide](Setup-Guide)
- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
