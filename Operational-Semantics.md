# Operational Semantics

This page explains how VibeAround behaves at runtime.

## Launch Selection

Launch has four active selections:

- agent
- profile
- workspace
- session

The terminal selection controls where direct/profile launches open. It is not the same as the browser Web Terminal.

## New Session Versus Resume

**New session** is always the first session option. It starts a clean agent run.

Existing sessions appear when VibeAround can discover resumable sessions for the selected agent and workspace. Picking one uses the agent-specific resume mechanism.

## Profile Selection

**Direct** means VibeAround does not override model/provider configuration. The launched agent uses its native login and config.

A provider profile can be direct or bridge-backed. If bridge-backed, VibeAround launches a local API endpoint and maps the agent's model/API requests to the provider route.

## Model Mapping

When a model list exposes aliases or fake IDs, the selected value is mapped before the upstream provider request. User-entered custom model names are passed through. Provider errors are surfaced directly.

## Session State

Session state can come from:

- the agent's own resume storage
- VibeAround runtime metadata
- terminal process state
- local API bridge scope state

Using a stable workspace and scope improves resume and bridge behavior.

## Slash Commands

Common commands:

```text
/new
/switch <agent>
/handover
/pickup <code>
/profile
/agent
```

Channel plugins may adapt command syntax. Slack uses `/va ...`.

## Handover

Handover creates a short code for transferring a session between surfaces. It does not upload the project. It points another surface back to the local runtime and selected workspace/session.

## Previews

Preview links are scoped and short-lived. They may point to:

- a local dev server
- a rendered Markdown file
- an HTML file

Public preview URLs require tunnel access and pairing.
