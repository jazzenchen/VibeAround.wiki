# Product Surfaces

VibeAround is one system exposed through several user-facing surfaces. Each surface solves a different access pattern, but they share the same runtime and configuration.

## Desktop app

The desktop app is the operational shell for the product.

It is responsible for:

- onboarding
- showing runtime state
- exposing tray actions
- opening the web dashboard
- managing local desktop packaging and distribution

The desktop app is the most direct entry point for first-time setup.

## Web dashboard

The web dashboard is the main day-to-day workspace.

It includes:

- terminal access
- tmux-backed session access
- web chat
- runtime inspection and control surfaces

The web dashboard is designed to be reachable from desktop and mobile browsers.

## IM channels

IM channels extend the system into chat surfaces such as Telegram and Feishu.

These channels are useful when you want:

- lightweight status checks
- mobile-first access
- asynchronous interaction
- quick control from an existing messaging app

IM channels run as plugins and are managed by the host runtime.

## How the surfaces relate

The surfaces are different entry points, not separate products.

They share:

- the same configuration model
- the same agent selection model
- the same session model
- the same channel-oriented message routing architecture

## Recommended usage model

A typical workflow looks like this:

1. use desktop for setup and runtime visibility
2. use the web dashboard for active work
3. use IM channels for lightweight remote access

## Related pages

- [Architecture](Architecture)
- [Configuration Model](Configuration-Model)
- [Supported Agents](Supported-Agents)
- [Operational Semantics](Operational-Semantics)
