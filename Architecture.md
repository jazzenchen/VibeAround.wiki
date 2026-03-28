# Architecture

At a high level, VibeAround combines:

- **Agent runtimes** — all four agents (Claude, Gemini, OpenCode, Codex) run via `StdioAcpProvider`, communicating over ACP stdio. The host manages agent lifecycle, prompt dispatch, and session multiplexing.
- **ACP Hub** — central prompt router. `prompt()` is blocking per the ACP spec; concurrent chats are multiplexed via `spawn_local`.
- **ACPPod** — per-agent state container. Caches the agent's `available_commands_update` list, queryable by plugins via `ext_method("channel/list_agent_commands")`.
- **PTY and tmux style session management**
- **Web surfaces**
- **Desktop control surfaces**
- **Channel plugin integrations** — plugins use block-based rendering (each contiguous run of the same variant becomes one message) and `sendChain` for ordered delivery.

The architecture is designed so that the same underlying runtime can be reached from local UI surfaces and remote chat surfaces.
