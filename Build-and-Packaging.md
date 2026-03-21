# Build and Packaging

This page explains how the main build targets relate to each other.

All commands below assume you are in `src/` unless stated otherwise.

## Four primary targets

| Target | Dev command | Build command | Output / used by |
|---|---|---|---|
| `desktop-tray` | `bun run desktop-tray:dev` | `bun run desktop-tray:build` | `desktop-tray/dist` → consumed by `desktop` |
| `web` | `bun run web:dev` | `bun run web:build` | `web/dist` → consumed by `server` and `desktop` |
| `server` | `bun run server:dev` | `bun run server:build` | Rust server binary |
| `desktop` | `bun run desktop:dev` | `bun run desktop:build` | desktop binary or Tauri bundle |

## Path relationships

### Desktop to tray

The desktop app consumes `desktop-tray/dist` through Tauri configuration.

### Desktop to web

At runtime, the desktop app expects the web build output at `src/web/dist` so the embedded server can serve the dashboard assets.

### Server to web

The server also serves built web assets from `web/dist` by default when launched from `src/`.

## One-shot frontend build

```bash
bun run build
```

This builds the frontend deliverables used by the rest of the system.

## Desktop packaging

```bash
bun run desktop:build
```

This triggers the configured pre-build steps, then packages the desktop application.

## Practical guidance

Before packaging or running integrated surfaces, make sure the required frontend outputs already exist.

That is especially important for:

- `src/web/dist`
- `src/desktop-tray/dist`

## Related pages

- [Setup Guide](Setup-Guide)
- [Architecture](Architecture)
