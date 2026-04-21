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
     ┌──────────────────┴──────────────────┐
     │          Rust Runtime               │
     │                                     │
     │  ┌─────────────┐  ┌──────────────┐  │
     │  │  ACP Hub    │  │ Conversations│  │
     │  │ (per-route  │  │  (sessions,  │  │
     │  │   ACPPod)   │  │   handover)  │  │
     │  └──────┬──────┘  └──────────────┘  │
     │         │                           │
     │  ┌──────┴──────┐  ┌──────────────┐  │
     │  │   Agents    │  │   Channels   │  │
     │  │  (factory,  │  │ (SDK plugins │  │
     │  │   skills)   │  │  over stdio) │  │
     │  └─────────────┘  └──────────────┘  │
     │                                     │
     │  ┌─────────────┐  ┌──────────────┐  │
     │  │     PTY     │  │   Previews   │  │
     │  │ (terminal,  │  │  (dev server │  │
     │  │   tmux)     │  │   proxies)   │  │
     │  └─────────────┘  └──────────────┘  │
     │                                     │
     │  ┌─────────────┐  ┌──────────────┐  │
     │  │   Tunnels   │  │     Auth     │  │
     │  │ (ngrok, lt, │  │  (pairing    │  │
     │  │ cloudflare) │  │    code)     │  │
     │  └─────────────┘  └──────────────┘  │
     └─────────────────────────────────────┘
```

All three surfaces (Desktop, Web, IM) connect to the same Rust runtime. The runtime is the single source of truth for agent sessions, workspace state, and configuration.

## Core modules

### ACP Hub (`core/src/lib.rs` + routing)

The central prompt router. Each agent route is represented by an **ACPPod**, which holds per-agent state: the spawned process handle, session info, and cached `available_commands_update` list.

`prompt()` is blocking per the ACP spec. Concurrent prompts from different surfaces are multiplexed through `spawn_local`, so one blocking prompt does not prevent other sessions from proceeding.

### Agents (`core/src/agent`)

Factory responsible for spawning agent processes. All supported agents (Claude Code, Gemini CLI, Codex CLI, Cursor CLI, Kiro CLI, Qwen Code, OpenCode) are started via `StdioAcpProvider`, which communicates over ACP (JSON-RPC 2.0) on stdio. Handles agent-level skill/MCP injection (see [Supported Agents](Supported-Agents)).

### Conversations (`core/src/conversations`)

Owns session lifecycle, slash-command dispatch, and the handover / pickup mechanism. System commands (`/new`, `/switch`, `/handover`, `/pickup`, `/profile`, `/close`, `/agent`) live here.

### Channels (`core/src/channels`)

Discovers and starts IM channel plugins. Plugins are loaded from two locations:

1. `src/plugins/<name>/` (bundled)
2. `~/.vibearound/plugins/<name>/` (user-installed or onboarded)

Each plugin is a Node.js subprocess communicating with the host over ACP stdio. The module handles plugin lifecycle, transport (`transport_stdio`, `transport_websocket`), and the `BlockRenderer`-based prompt / system-text routing.

### PTY (`core/src/pty`)

Manages browser-accessible terminal sessions, with optional tmux attachment. Exposes the Web Terminal via the web dashboard.

### Previews (`core/src/previews`)

Short-lived URL provisioning for dev servers and rendered Markdown/HTML. Agents trigger previews through the MCP endpoint; the runtime proxies traffic and hands out shareable links.

### Tunnels (`core/src/tunnels`)

Pluggable outbound tunneling that exposes the web dashboard, Web Terminal, and Preview URLs off localhost. Providers: None, Localtunnel, Ngrok, Cloudflare Tunnel.

### Auth (`core/src/auth` + `server/src/web_server/pair.rs`)

Pairing-code gate for tunneled access. Browsers get a 6-digit code, the user sends `/pair <code>` in any connected IM, and a long-lived auth token (backed by the `va_owner` cookie) is issued for subsequent API calls. See [Authentication](Authentication).

## Plugin architecture

### Channel SDK

The [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) is an npm package that provides the foundation for building channel plugins. It handles:

- ACP JSON-RPC communication over stdio
- The `BlockRenderer` class for converting agent output into platform messages
- Ordered message delivery via `sendChain`
- Plugin lifecycle (start, stop, health)
- System-text extension notification (`channel/system_text`) for status updates

Each channel plugin lives in its own GitHub repository under `jazzenchen/`.

### BlockRenderer

The `BlockRenderer` groups contiguous runs of the same content variant (text, tool calls, thinking) into single platform messages. When flushing, each block is delivered through `sendChain` to guarantee ordering. This lets plugins map agent output to the capabilities of each IM platform (streaming edits, interactive cards, send-only) independently.

### ACP over stdio

Plugins communicate with the Rust host using JSON-RPC 2.0 over standard I/O. This applies to agent processes and to channel plugins alike. The protocol follows the ACP specification.

Plugins can query the host for agent capabilities via extension methods such as `ext_method("channel/list_agent_commands")`.

## Surfaces

### Desktop (Tauri)

Three tabs:

- **Onboarding** — first-run wizard for agents, channels, tunnel, workspace
- **Services** — runtime monitoring of all running services (agents, channels, tunnel, preview)
- **Workspaces** — manage workspace paths and set default

A system tray icon exposes quick actions without opening the full window.

### Web dashboard

Served at `http://127.0.0.1:12358`. Provides:

- **Web Terminal** — full shell in the browser, with mobile command pad and optional tmux integration
- **Live Preview** — view of any preview URL the agent has opened
- **Web Chat** — interactive chat with the active agent, with streaming output, thinking, and tool-use blocks

When a tunnel is configured, the dashboard and its surfaces are reachable via the public tunnel URL, gated by the pairing-code auth layer.

### IM channels

Channel plugins (Telegram, Feishu, Discord, Slack, WeChat, DingTalk, WeCom, QQ Bot) provide remote access to agents from messaging platforms. Each plugin adapts agent output to the capabilities of its platform (streaming edits, interactive cards, media, etc.).

## Data flow

1. A user sends a message from any surface (web chat, IM channel, desktop).
2. The message is routed to the ACP Hub, which identifies or creates an ACPPod for the target agent.
3. The ACPPod calls `prompt()` on the agent's `StdioAcpProvider`, forwarding the request to the agent subprocess over stdio.
4. The agent streams its response back. For IM channels, the `BlockRenderer` groups output into blocks and delivers them via `sendChain`.
5. The response is relayed to the originating surface. Web clients receive updates over WebSocket; IM channels send through their platform APIs.

## Related pages

- [Supported Agents](Supported-Agents)
- [Product Surfaces](Product-Surfaces)
- [Channel Plugins](Channel-Plugins)
- [Operational Semantics](Operational-Semantics)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
