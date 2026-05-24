# Product Surfaces

VibeAround has several surfaces that all connect to the same local runtime.

## Desktop App

The Tauri desktop app is the main control plane.

| Area | What it does |
|---|---|
| Launch | Pick agent, profile, terminal, workspace, and session; launch or resume |
| Status | Show runtime health for agents, channels, tunnels, and dashboard |
| Previews | Inspect active preview links |
| Settings | Manage agents, channels, tunnels, proxy, language, and updates |
| Onboarding | First-run setup for agents, profiles, channel plugins, and tunnel choice |

## Launch

Launch is the fastest path into a local agent. The top block chooses:

- agent
- selected profile
- terminal
- workspace
- session

The profile grid below keeps saved provider profiles compact. **Direct** uses the agent's own login. Bridge profiles can expose model lists and translate API shapes for the agent.

## Web Dashboard

The dashboard is served from the local runtime under `/va/`.

| Surface | Purpose |
|---|---|
| Web Chat | Browser chat with local agents, attachments, streaming output, thinking/tool display |
| Web Terminal | Browser PTY for local shells and tmux-friendly access |
| Previews | Short-lived links for dev servers, Markdown, and HTML |
| Sessions | Workspace/session visibility for resumed local work |

## Messaging Channels

Channels let a message platform talk to the same local runtime. They are best for checking progress, sending short instructions, and handing off work from a phone.

Supported channels:

- Telegram
- Feishu / Lark
- Discord
- Slack
- WeChat through an OpenClaw-compatible bridge
- DingTalk
- WeCom
- QQ Bot

## Public Access

Loopback access is trusted. Public tunnel access is protected by pairing:

1. Open the public URL.
2. The browser shows a pairing code.
3. Send the code through a connected channel.
4. The browser receives a local auth cookie.

See [Authentication](Authentication) and [Tunnel Configuration](Tunnel-Configuration).
