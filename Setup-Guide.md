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

## Notes

- Channel setup depends on the plugin you enable.
- Some channels use static credentials.
- Some channels can expose QR-based login during onboarding.
