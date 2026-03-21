# Supported Agents

VibeAround supports multiple coding agents behind one shared runtime model.

## Current supported agents

At the moment, the documented supported agents are:

- Claude Code
- Gemini CLI
- OpenCode
- Codex

## What support means

Agent support means:

- the agent can be enabled or disabled in product configuration
- one agent can be selected as the default
- sessions can route work to the selected agent
- users can switch the active agent for a session through supported controls

## Selection semantics

Agent selection in VibeAround happens at more than one level. The key to understanding the product is knowing which level a given choice affects.

### Default agent

The default agent comes from configuration and onboarding.

It is used when:

- a new session needs an initial agent selection
- a surface starts work without a session-specific override already in place

Changing the default agent affects future initialization behavior. It does not automatically rewrite the active agent of every existing session.

### Active agent for a session

The active agent is the agent currently selected for one specific session.

It affects:

- future turns inside that session
- which backend receives the next piece of work for that session

It does not affect:

- the global default agent in configuration
- other existing sessions
- historical output that has already been produced

## How switching works

A session can switch its active agent through supported commands or UI controls.

Examples include:

- a slash command such as `/agent <name>`
- a surface-level agent selector
- channel-specific command adapters where applicable

When a switch happens, the runtime updates the session's future routing target. Depending on backend lifecycle rules, the runtime may stop, replace, or rebind the backend instance used for subsequent work.

## Enable and disable semantics

### Enabled

An enabled agent is available for selection and for new routing decisions.

### Disabled

A disabled agent remains known to the system but should not be offered for new work.

That usually means:

- it should not appear as a valid new choice in onboarding or selectors
- it should not be used as the target for new session initialization
- surfaces should reflect the disabled state clearly

The exact UI expression may vary by surface, but the runtime meaning is the same.

## Existing sessions versus future sessions

This distinction is important.

### Changes that affect future sessions

Examples:

- changing the default agent
- disabling an agent for new selection
- changing onboarding-based defaults

### Changes that affect one existing session

Examples:

- switching the active agent inside that session
- issuing a session-scoped command from web chat or an IM channel

In other words, the system distinguishes between configuration-level choice and session-level choice.

## Operational guidance

When enabling an agent, verify that:

- the required backend is installed
- any required credentials or environment are available
- onboarding and switching UI can surface that agent correctly

When debugging agent-selection behavior, ask these questions first:

- is this a default-agent issue or a session-level active-agent issue?
- is the agent enabled in configuration?
- is the change expected to affect future sessions or the current one?

## Related pages

- [Configuration Model](Configuration-Model)
- [Operational Semantics](Operational-Semantics)
- [Architecture](Architecture)
