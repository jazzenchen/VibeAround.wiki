# Setup Guide

This guide gets a packaged VibeAround install running and explains the development path.

## Install The Desktop App

1. Download the latest package from [GitHub Releases](https://github.com/jazzenchen/VibeAround/releases/latest).
2. Open the desktop app.
3. Finish onboarding.
4. Enable the agent CLIs you already use.
5. Add provider profiles only when you want VibeAround to route model traffic.
6. Launch an agent from **Launch** with a terminal, workspace, and session.

## Current Packages

| Platform | Package |
|---|---|
| macOS Apple Silicon | `VibeAround_0.6.5_arm64.dmg` |
| Windows x64 | Setup EXE, MSI, portable ZIP |
| Linux x64 | AppImage, deb |

macOS Intel can be built from source. The published macOS package is Apple Silicon.

## Agent CLI Prerequisites

Install the agent CLIs you want to use before launching them from VibeAround.

| Agent | Typical command |
|---|---|
| Claude Code | `claude` |
| Codex CLI | `codex` |
| Pi | `pi` |
| Gemini CLI | `gemini` |
| OpenCode | `opencode` |
| Cursor CLI | `cursor-agent` or local Cursor CLI setup |
| Kiro CLI | local Kiro CLI setup |
| Qwen Code | `qwen` |

VibeAround can help inject its MCP endpoint and skills where the agent supports that kind of global configuration.

## First Launch

1. Open **Launch**.
2. Pick an agent from the left rail.
3. Pick a profile. Use **Direct** when the agent's native login should be used.
4. Pick a terminal.
5. Pick a workspace.
6. Pick **New session** or an existing session when resume is supported.
7. Click **Launch**.

## Add A Provider Profile

Use **New profile** in the profile grid when you want a saved provider route. A profile can contain:

- provider label and credentials
- supported API types
- model list and optional context-window metadata
- custom model names typed by the user
- bridge route from the agent API shape to the provider API shape
- provider-specific options such as DeepSeek reasoning behavior
- proxy opt-in for bridge traffic

See [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch).

## Web Dashboard

The packaged app serves the web dashboard at:

```text
http://127.0.0.1:12358/va/
```

Use it for Web Chat, Web Terminal, Previews, and session views. Public tunnel access requires pairing.

## Develop Locally

```bash
cd src
bun install
bun run prebuild
bun run dev
```

Prerequisites:

- Rust 1.82+
- Bun 1.3+
- Node.js 24 LTS recommended
- Xcode command line tools on macOS
- WebKitGTK/Tauri dependencies on Linux

Useful scripts:

```bash
bun run desktop-ui:dev
bun run web:dev
bun run server:dev
bun run desktop:build
```
