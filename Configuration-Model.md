# Configuration Model

VibeAround applies a single user-facing configuration model centered on one file:

- `~/.vibearound/settings.json`

This page explains how to think about that configuration and how it maps into runtime behavior.

## Design principles

The configuration model is designed to be:

- local-first
- explicit
- surface-independent
- runtime-oriented

In practice, this means the same file controls agent availability, channel behavior, tunnel behavior, and other runtime features across desktop, web, and chat surfaces.

## One configuration, multiple surfaces

The desktop app, web dashboard, and IM channels are not configured as separate products.

Instead, they consume one runtime model. This has a few important consequences:

- onboarding writes values that later affect the whole system
- changing agent defaults affects future session initialization
- enabling a channel affects whether that channel can be started by the runtime
- tunnel configuration affects remote access behavior for the web surface

## Main configuration domains

### Agent settings

Agent-related settings determine:

- which agents are enabled
- which agent is used by default
- any backend-specific configuration required by a supported agent

### Channel settings

Channel settings determine:

- which channels are enabled
- credentials required by each channel
- channel-specific verbosity or feature options
- whether the runtime has enough information to start a given plugin

### Tunnel settings

Tunnel settings determine:

- which provider is used
- provider-specific credentials
- any fixed hostnames or public URL behavior

### Terminal and tmux settings

These settings influence:

- persistent terminal behavior
- tmux attach semantics
- multi-device session behavior

## How configuration is applied at runtime

At runtime, the host reads `settings.json` and uses it to initialize:

- agent availability and defaults
- channel startup behavior
- tunnel startup behavior
- runtime UI defaults where applicable

A useful way to think about it is:

- configuration answers what the system is allowed or expected to do
- sessions answer what is happening right now for a specific interaction
- transports answer where input and output come from

## Onboarding and settings

The onboarding flow is the primary place where users first define:

- enabled agents
- default agent
- selected runtime options

These values are then persisted into `settings.json`.

That means onboarding is not just UI decoration. It is part of the configuration lifecycle.

## Manual editing guidance

When editing configuration manually:

- keep keys consistent with the current runtime schema
- verify credentials before startup
- re-check channel plugin installation paths when enabling channels
- verify tunnel-specific required fields when changing providers
- expect changes to affect future runtime initialization and future session behavior, not already completed history

## Common operational mistakes

Typical sources of confusion include:

- editing a repository file instead of `~/.vibearound/settings.json`
- enabling a channel without installing its plugin runtime
- selecting a tunnel provider without setting the required provider fields
- assuming a per-session agent switch changes the global default agent

## Related pages

- [Setup Guide](Setup-Guide)
- [Supported Agents](Supported-Agents)
- [Channel Configuration](Channel-Configuration)
- [Tunnel Configuration](Tunnel-Configuration)
- [Operational Semantics](Operational-Semantics)
