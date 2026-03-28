# Build and Packaging

## Main development flow

```bash
cd src
bun install
bun run prebuild
bun run dev
```

## Notes

- channel plugins can define their own build commands
- plugin manifests declare runtime entry points
- built user plugins are loaded from `~/.vibearound/plugins/<channel>/dist/main.js`
