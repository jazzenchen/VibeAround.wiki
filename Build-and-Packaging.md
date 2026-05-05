# Build and Packaging

## Prerequisites

| Dependency | Minimum version |
|---|---|
| Rust | 1.82+ |
| Bun | 1.3+ |
| Node.js | 24 LTS recommended |

On macOS, also run `xcode-select --install` once.

## Build from source

```bash
cd src
bun install
bun run dev
```

Steps:

1. `bun install` — installs the JS workspace dependencies.
2. `bun run dev` — launches the Tauri desktop app in dev mode. Tauri starts the desktop UI Vite server and the Rust backend.
3. Optional for web-dashboard work: `bun run web:dev` serves `/va/` on port `5180` and proxies to the backend on `12358`.

Useful scripts from `src/package.json`:

| Script | Purpose |
|---|---|
| `bun run dev` | Start the Tauri desktop app in dev mode |
| `bun run build` | Build the desktop app for the current platform |
| `bun run desktop-ui:dev` | Run only the desktop UI Vite server |
| `bun run web:dev` | Run only the browser dashboard Vite server |
| `bun run server:dev` | Run the Rust web/backend server directly |
| `bun run plugins:install` | Install dependencies for locally checked-out plugins under `src/plugins/` |
| `bun run plugins:build` | Build locally checked-out plugins under `src/plugins/` |

For a release build:

```bash
cd src
bun run build
```

This produces a Tauri bundle at `src/target/release/bundle/` for the current platform. On macOS you get a DMG; on Linux an AppImage / deb; on Windows installer bundles are produced by the Windows release job.

## Release distribution

Prebuilt packages are published on the [Releases page](https://github.com/jazzenchen/VibeAround/releases):

| Platform | Published packages |
|---|---|
| macOS | Apple Silicon DMG |
| Windows | x64 setup executable, MSI, and portable ZIP |
| Linux / Ubuntu | x64 AppImage and deb |

Source builds are still useful for development, local testing, and unsupported architectures.

## Release flow

VibeAround releases are tagged from `dev`.

1. Bump the version on `dev`, commit it, and create the `vX.Y.Z` tag on that commit.
2. Push the tag. `.github/workflows/release.yml` builds Windows x64 and Ubuntu/Linux x64 packages in GitHub Actions.
3. The Windows job uploads the setup executable, MSI, and a portable ZIP. The ZIP contains `VibeAround.exe`, `vibearound-hook.exe`, the packaged web dashboard, and the app icon.
4. The Linux job uploads AppImage and deb packages.
5. Build macOS locally with `./build.sh --arch native --bundles app,dmg`. The local script signs, notarizes, staples, and validates the DMG before it is attached to the release.
6. Replace the generated draft release body with human-facing release notes, attach the macOS DMG, and publish.

Windows and Linux are intentionally built in GitHub Actions so the platform-specific bundles and hook sidecar are produced in their native environment. macOS signing and notarization remain local because they use the Apple signing configuration from the release machine.

## Plugin builds

Channel plugins live in separate repositories and are installed into `~/.vibearound/plugins/<name>/` by onboarding. If you are developing plugins locally under `src/plugins/<name>/`, build them with:

```bash
cd src/plugins/<name>
npm install
npm run build
```

or use the helper from `src/`:

```bash
bun run plugins:install
bun run plugins:build
```

Each plugin build produces the `dist/main.js` entry point that the host loads at runtime.

The shared SDK ([@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)) is published to npm and used as a dependency by each plugin. Each plugin has its own GitHub repository under `jazzenchen/`.

## Development workflow

The typical development cycle:

1. Run `bun run dev` from `src/` to start the full stack.
2. The Tauri desktop app opens with hot-reload for the desktop UI.
3. Run `bun run web:dev` when working on the browser dashboard (`/va/`).
4. Rust changes require a restart; UI changes reload automatically.
5. Plugin changes require rebuilding the plugin and restarting the host.

### Plugin development

To create a new channel plugin:

1. Create a new directory under `src/plugins/<name>/` or `~/.vibearound/plugins/<name>/`.
2. Install the SDK: `npm install @vibearound/plugin-channel-sdk`.
3. Create a `plugin.json` manifest declaring the plugin's id, name, runtime, entry point, capabilities, and config schema.
4. Implement the plugin using the SDK's base classes and `BlockRenderer`.
5. Build with `npm run build` and restart the host.

See the [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk) for the full guide, and the [Channel Plugins](Channel-Plugins) page for the end-to-end skeleton.

## Cross-platform status

| Platform | Build from source | Prebuilt binary |
|---|---|---|
| macOS | ✅ | ✅ (Apple Silicon DMG) |
| Linux | ✅ | ✅ (x64 AppImage / deb) |
| Windows | ✅ | ✅ (x64 setup / MSI / portable ZIP) |

The app is cross-platform, but a few behaviors are platform-specific. Desktop Agent Launch supports Terminal.app and iTerm2 on macOS, PowerShell on Windows, and common Linux terminals through `xdg-terminal-exec`, `x-terminal-emulator`, GNOME Terminal, Konsole, XFCE Terminal, xterm, Kitty, Alacritty, or WezTerm.

## Related pages

- [Setup Guide](Setup-Guide)
- [Architecture](Architecture)
- [Channel Plugins](Channel-Plugins)
