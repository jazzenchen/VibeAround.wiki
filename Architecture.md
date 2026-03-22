# Architecture

This page explains the stable high-level architecture of VibeAround.

It is written as a user and developer guide to help you understand how the system fits together today.

## Core idea

VibeAround is designed around one shared runtime that can be reached from more than one product surface.

Instead of treating desktop, web, terminals, and chat channels as separate tools, it tries to keep them aligned around the same runtime meaning:

- the same session-oriented interaction model
- the same agent selection model
- the same terminal and PTY lifecycle model
- the same channel routing model

That is what allows different entry points to feel like parts of one system.

## The main concepts

A simple way to read the architecture is through four concepts:

- **channels**: where messages enter and leave the system
- **sessions**: where chat/session behavior is coordinated
- **agents**: where coding backends are managed and executed
- **PTY**: where terminal sessions are spawned, tracked, and attached

Together, these make VibeAround more than a chat UI or terminal launcher. They form the shared runtime behind the product surfaces.

## Product surfaces

At the user level, VibeAround currently has three main surfaces:

- **Desktop app** for onboarding, local control, and runtime visibility
- **Web dashboard** for terminals, tmux sessions, and chat
- **IM channels** for lightweight remote access through plugins

These surfaces are different in presentation, but they connect to the same underlying runtime model.

## Runtime structure

At a high level, the current runtime is organized like this:

- `channel_manager`
- `session_hub`
- `agent_manager`
- `pty`

### `channel_manager`

`channel_manager` is responsible for message ingress and egress.

It receives user-visible input from different channel transports and sends user-visible output back to the right destination.

Examples include:

- the internal web channel
- external plugin-driven channels such as Telegram or Feishu

Its job is not to decide how a conversation should progress. Its job is to make sure messages enter and leave the runtime consistently.

### `session_hub`

`session_hub` is the coordination center for chat-session behavior.

It is responsible for:

- resolving and owning session lifecycle
- buffering normal per-session message flow
- applying session-level rules
- publishing events to other runtime managers

In practical terms, this is the layer that answers questions like:

- which session does this message belong to?
- is this session currently busy?
- should this input advance the normal queue or act like a control request?

### `agent_manager`

`agent_manager` is responsible for agent runtime lifecycle and agent-facing delivery.

It handles:

- preparing the selected coding backend
- starting or reusing runtime state when needed
- sending work into the selected agent
- receiving agent-side events and forwarding them back through the runtime

This layer is backend-oriented. It cares about how work reaches Claude Code, Gemini CLI, Codex, OpenCode, and other supported agents.

### `pty`

The PTY domain is now grouped under a single `pty/` module.

It is separated by role:

- `pty/runtime.rs` for low-level PTY process and bridge behavior
- `pty/session.rs` for PTY session types and registry state
- `pty/manager.rs` for PTY session lifecycle orchestration
- `pty/mod.rs` as the stable public entrypoint

This separation helps keep terminal runtime concerns distinct from chat-session concerns.

## How message flow works

A simplified inbound and outbound flow looks like this:

1. a product surface receives user input
2. a channel transport adapts that input into runtime-friendly structured data
3. `channel_manager` forwards the request into `session_hub`
4. `session_hub` resolves the target session and applies session rules
5. `agent_manager` sends work to the selected agent backend when needed
6. agent events flow back into `session_hub`
7. `session_hub` publishes outbound events
8. `channel_manager` adapts the result back to the correct channel transport

The exact transport can vary, but the runtime meaning stays aligned.

## Internal and external channels

VibeAround supports two channel categories.

### Internal channels

Internal channels live inside the main runtime process.

Current example:

- the web channel used by the browser-based dashboard and chat

### External channels

External channels are separate processes, usually plugin-based.

Examples include:

- Telegram
- Feishu

These channels still participate in the same routing model, even though their transport style is different.

## Web chat in the current architecture

Web chat is treated as part of the unified routing model.

That means:

- websocket traffic is adapted by the web channel layer
- the web surface behaves as an internal channel
- inbound browser messages follow the same runtime path as other channel input
- outbound messages are routed back through the channel layer to the browser

This keeps web chat aligned with the rest of the system instead of making it a special bypass path.

## Protocol model

VibeAround uses structured event payloads in an ACP-style shape for runtime communication.

It is useful to separate **payload semantics** from **transport**:

- websocket is a transport
- stdio JSON-RPC is a transport style often used by plugins
- ACP-style message payloads describe the structured runtime events themselves

This allows multiple surfaces to share one runtime meaning even when they use different transports.

## Why this architecture matters

This architecture gives VibeAround several important properties:

- one runtime model across multiple product surfaces
- clear separation between channel routing, session coordination, agent execution, and PTY management
- support for persistent terminal workflows
- room to add more channels without redefining the whole interaction model
- a clearer mental model for both users and maintainers

## Related pages

- [Home](Home)
- [Product Surfaces](Product-Surfaces)
- [Configuration Model](Configuration-Model)
- [Operational Semantics](Operational-Semantics)
- [Supported Agents](Supported-Agents)
- [Tmux Guide](Tmux-Guide)
