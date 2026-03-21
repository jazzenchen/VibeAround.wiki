# Architecture

This page describes the current high-level architecture of VibeAround.

## Core idea

VibeAround is organized around three core concepts:

- channels
- sessions
- agents

At a high level:

- channels receive and deliver user-visible messages
- sessions hold conversational and execution state
- agents execute work and stream results back

This separation is what allows desktop, web, and chat-based surfaces to behave like one system instead of several disconnected tools.

## Architectural layers

A useful way to read the architecture is from outside to inside:

1. product surfaces receive user input
2. channel transports adapt that input into a structured runtime message
3. session logic decides how the message should be handled
4. agent runtime executes the work
5. outbound events are routed back to the originating surface

## Main hubs

### ChannelHub

`ChannelHub` is the unified ingress and egress point for channel traffic.

Its responsibilities include:

- starting channel transports
- receiving inbound channel messages
- normalizing structured input into hub-friendly messages
- forwarding inbound work into the session layer
- routing outbound notifications back to the correct transport

`ChannelHub` is transport-oriented. It does not own conversational truth. Instead, it ensures that all surfaces enter and leave the runtime through a consistent path.

Channel transports can be:

- external plugins, typically connected over stdio JSON-RPC
- internal transports, such as the web channel

### SessionHub

`SessionHub` owns chat-session behavior.

Its responsibilities include:

- creating and locating sessions
- serializing work per session
- tracking busy state
- handling slash commands
- selecting the active agent for a session
- dispatching work to the agent layer

`SessionHub` is the stateful center of interactive behavior. If the system needs to answer questions such as "which agent should handle the next turn?" or "is this chat currently busy?", the session layer is where that meaning lives.

### AgentHub

`AgentHub` owns agent runtime lifecycle and delivery.

Its responsibilities include:

- preparing the correct backend for a session
- launching or reusing agent processes
- sending prompts or tasks to the selected backend
- receiving streamed events from agent backends
- forwarding those events back toward the session and channel layers

`AgentHub` is backend-oriented. It is responsible for how work reaches the selected coding agent, not for how the user entered the system.

## Web chat in the current architecture

The web chat no longer bypasses the hub architecture.

Instead:

- `ws_chat` acts as a websocket transport adapter
- the web surface is modeled as an internal `web` channel
- `WebChannelManager` manages active websocket connections for that channel
- inbound websocket messages are translated into structured channel messages before entering `ChannelHub`
- outbound `ChannelNotification` values are adapted back into websocket messages for the browser

This keeps web chat aligned with the same routing model used by other channels.

## Internal and external channels

VibeAround supports two channel categories.

### External channels

External channels are separate processes, usually plugin-based.

Examples:

- Telegram plugin
- Feishu plugin

These channels are good when the surface has its own runtime and delivery model outside the host process.

### Internal channels

Internal channels live inside the host process.

Current example:

- web channel

These channels are useful when the product surface already lives within the main runtime but still benefits from participating in the same routing architecture.

## Protocol model

Structured channel traffic uses an ACP-style message schema as a data format. It should be understood as a structured event payload model, not as a separate transport protocol.

That distinction matters:

- websocket is a transport
- stdio JSON-RPC is a transport style for plugins
- ACP-style structured messages describe the event payloads that move through the routing model

Transport may vary by surface, but the message semantics stay aligned.

## Simplified message flow

A simplified flow looks like this:

1. a channel transport receives a user message
2. the transport adapts it into structured runtime input
3. `ChannelHub` normalizes and forwards it
4. `SessionHub` resolves the session and applies session rules
5. `AgentHub` sends the work to the selected agent backend
6. streamed agent output returns upward
7. `ChannelHub` emits a `ChannelNotification` to the originating channel transport
8. the transport adapts the output back into surface-specific messages

## Why this architecture matters

This structure gives VibeAround:

- one routing model across product surfaces
- session-level control over busy state and commands
- clean separation between transport concerns and agent concerns
- a clear place for agent selection and switching logic
- room to add more channels without rewriting the session or agent core

## What this architecture does not mean

The hub split is not intended to make every surface identical.

Surfaces may still differ in:

- interaction style
- presentation layer
- supported controls
- transport implementation details

What stays aligned is the runtime meaning: session behavior, agent selection, and channel-oriented routing.

## Related pages

- [Product Surfaces](Product-Surfaces)
- [Configuration Model](Configuration-Model)
- [Operational Semantics](Operational-Semantics)
- [Supported Agents](Supported-Agents)
