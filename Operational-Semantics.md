# Operational Semantics

This page describes the user-visible runtime semantics of the system.

## Sessions are the unit of interaction

For chat-oriented flows, VibeAround treats the session as the main unit of execution state.

A session carries:

- message history or conversational continuity
- busy state
- current selected agent
- command handling context

This is why multiple surfaces can feel consistent: they may enter through different transports, but they still resolve into session-level meaning.

## One active task at a time

A session generally processes one active task at a time.

If a session is busy, new work is typically queued, rejected, or deferred according to the surface behavior. The goal is to preserve deterministic session behavior instead of mixing concurrent turns into one stateful thread.

The exact UX may vary by surface, but the semantic rule stays the same: one session should not ambiguously process multiple active turns at once.

## Agent switching

Switching the active agent is a formal session operation.

This means:

- the session updates which agent should handle future work
- future messages use the newly selected agent
- the runtime may stop, replace, or rebind the active backend instance depending on backend lifecycle rules

Users may trigger this through:

- a slash command such as `/agent <name>`
- a UI control such as an agent selector
- channel-specific command adapters where applicable

A session-level agent switch is not the same as changing the global default agent in configuration.

## Default agent versus active agent

These two concepts are related but different.

### Default agent

The default agent comes from configuration and is used when a session needs an initial selection.

### Active agent

The active agent is the one currently selected for a specific session.

This means a session can diverge from the configured default without rewriting global configuration.

## Disable versus delete

These actions should be understood differently.

### Disable

Disable means a runtime capability remains known to the system but is not available for new work.

Examples:

- a disabled agent remains part of configuration but cannot be selected for new sessions
- a disabled channel remains configured but is not started or not offered for use

### Delete

Delete means the configuration or runtime object is removed entirely.

The exact UI expression depends on the surface, but operationally it is stronger than disable.

## Web chat semantics

The web chat is now a channel-driven surface.

This means:

- incoming websocket messages are adapted into structured channel messages
- session rules apply in the same way they do for other channels
- outbound results are emitted as channel notifications and adapted back to websocket messages

The browser UI is not responsible for owning session truth. It is a surface over the shared runtime model.

## Channel semantics

Channels are transport surfaces, not the source of session truth.

A channel may:

- originate a message
- render outbound notifications
- expose channel-specific controls

But session-level meaning such as busy state and current agent remains managed centrally.

## Operational expectations

Operators should expect:

- changing configuration affects future runtime behavior
- per-session agent changes affect future turns, not historical output
- transport adapters may differ, but runtime semantics should remain aligned across surfaces
- UI differences do not imply different session rules underneath

## Related pages

- [Architecture](Architecture)
- [Supported Agents](Supported-Agents)
- [Product Surfaces](Product-Surfaces)
- [Configuration Model](Configuration-Model)
