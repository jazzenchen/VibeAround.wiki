# Architecture

## System overview

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  Desktop    │  │    Web      │  │  IM Channel │
│  (Tauri)    │  │  Dashboard  │  │  Plugins    │
└──────┬──────┘  └──────┬──────┘  └──────┬──────┘
       │                │                │
       └────────────────┼────────────────┘
                        │
              ┌─────────┴─────────┐
              │   Rust Runtime    │
              │  ┌─────────────┐  │
              │  │  ACP Hub    │  │   ← routes prompts to agents
              │  │  (per-route │  │
              │  │   ACPPod)   │  │
              │  └──────┬──────┘  │
              │         │         │
              │  ┌──────┴──────┐  │
              │  │Agent Factory│  │   ← spawns 7 agents (see below)
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │Skills + MCP │  │   ← auto-syncs skills & MCP into agents
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │Live Preview │  │   ← preview & md_preview MCP tools
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │ PTY Manager │  │   ← terminal sessions + tmux
              │  └─────────────┘  │
              │                   │
              │  ┌─────────────┐  │
              │  │   Tunnels   │  │   ← None / Localtunnel / Ngrok / Cloudflare
              │  └─────────────┘  │
              └───────────────────┘
```

All three surfaces (Desktop, Web, IM) connect to the same Rust runtime. The runtime is the single source of truth for agent sessions, workspace state, and configuration.

## Core components

### ACP Hub

The central prompt router. Each agent route is represented by an **ACPPod**, which holds per-agent state including the spawned process handle, session info, and cached `available_commands_update` list.

`prompt()` is blocking per the ACP spec. Concurrent chats from different surfaces are multiplexed via `spawn_local`, so one blocking prompt does not prevent other sessions from proceeding.

### Agent Factory

Responsible for spawning agent processes. All seven agents (Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, OpenCode) are started via `StdioAcpProvider`, which communicates over ACP (JSON-RPC 2.0) on stdio. The factory resolves the correct CLI command for each agent kind and starts the subprocess in the resolved workspace directory.

### Skills + MCP Auto-Integration

On startup, VibeAround syncs its built-in skills (`vibearound`, `va-preview`, `va-md-preview`) and the MCP server endpoint into each enabled agent's configuration. This ensures every agent has access to VibeAround's MCP tools without manual setup.

All HTTP, WebSocket, and MCP endpoints are protected by bearer-token authentication. Tokens are stored in `~/.vibearound/auth.json` and injected into agent configs automatically.

### Live Preview Service

Provides two MCP tools that let agents preview work in the browser:

- **`preview`** -- server preview. Wraps the agent's local dev server in an iframe and reverse-proxies requests to `localhost:<port>`. A port deny-list prevents proxying to sensitive ports (e.g. databases, the VibeAround runtime itself). The proxy attempts IPv4 first, then falls back to IPv6 loopback.
- **`md_preview`** -- markdown preview. Reads a markdown file from disk on the server side and renders it client-side with `marked.js`.

Both tools use an ephemeral preview store (`preview_entries.rs`) that generates short-lived slugs with a 5-minute TTL. The slug itself acts as authentication -- no separate bearer token is required to access a preview URL. Once the TTL expires, the slug is cleaned up and the preview is no longer reachable.

### Channel Manager

Discovers and starts channel plugins. Eight channel plugins are currently supported. Plugins are loaded from two locations:

1. `src/plugins/<name>/` (bundled)
2. `~/.vibearound/plugins/<name>/` (user-installed)

Each plugin is a Node.js process communicating with the host over ACP stdio. The Channel Manager starts plugins whose channel is configured in `settings.json` and handles their lifecycle.

### PTY Manager

Manages terminal sessions and tmux-style multiplexing for the web dashboard. Provides the terminal and session infrastructure that the web UI exposes.

### Tunnels

An optional access layer that exposes the web dashboard to a public URL. Supports four modes: None (disabled), Localtunnel, Ngrok, and Cloudflare Tunnel. The tunnel does not change agent or session semantics -- it only affects how the dashboard is reached.

## Plugin architecture

### Plugin Channel SDK

The [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) is an npm package that provides the foundation for building channel plugins. It handles:

- ACP JSON-RPC communication over stdio
- The `BlockRenderer` class for converting agent output into platform messages
- Ordered message delivery via `sendChain`
- Plugin lifecycle management (start, stop, health)

Each channel plugin has its own GitHub repository under `jazzenchen/`.

### BlockRenderer

The `BlockRenderer` (from the SDK) groups contiguous runs of the same content variant (text, tool calls, thinking) into single platform messages. When flushing, each block is delivered through `sendChain` to guarantee ordering. This design lets plugins map agent output to the capabilities of each IM platform independently.

### ACP over stdio

Plugins communicate with the Rust host using JSON-RPC 2.0 over standard I/O. This applies both to agent processes and to channel plugins. The protocol follows the ACP (Agent Client Protocol) specification.

Plugins can query the host for agent capabilities via extension methods such as `ext_method("channel/list_agent_commands")`.

## Surfaces

### Desktop (Tauri)

The Tauri-based desktop app provides three tabs:

- **Onboarding** -- first-run wizard for agents, channels, tunnel, and workspace setup
- **Services** -- runtime monitoring of all running services (agents, channels, tunnel)
- **Workspaces** -- manage workspace paths, set default workspace

The desktop app also provides system tray actions for quick access.

### Web dashboard

Served at `http://127.0.0.1:12358`. Provides terminals, tmux sessions, and agent chat. The web UI is responsive and serves as the mobile interface as well.

### IM channels

Channel plugins provide remote access to agents from Telegram, Feishu, Discord, WeChat, and WhatsApp (currently blocked by upstream bug). Each plugin adapts agent output to the capabilities of its platform (streaming edits, interactive cards, media, etc.).

## Data flow

1. A user sends a message from any surface (web chat, IM channel, desktop).
2. The message is routed to the ACP Hub, which identifies or creates an ACPPod for the target agent.
3. The ACPPod calls `prompt()` on the agent's `StdioAcpProvider`, which forwards the request to the agent subprocess over stdio.
4. The agent streams its response back. For IM channels, the `BlockRenderer` groups output into blocks and delivers them via `sendChain`.
5. The response is relayed to the originating surface. For web clients, updates stream over WebSocket. For IM channels, messages are sent through the platform API.

## Related pages

- [Supported Agents](Supported-Agents)
- [Product Surfaces](Product-Surfaces)
- [Operational Semantics](Operational-Semantics)
- [Tunnel Configuration](Tunnel-Configuration)
