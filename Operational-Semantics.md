# Operational Semantics

VibeAround is built around long-lived sessions and multiple entry points.

In practice, that means:

- sessions can outlive a single UI view
- web, desktop, and channel surfaces can reach the same underlying runtime
- onboarding and configuration decide which agents and channels are active
- channel behavior depends on the capabilities declared by each plugin

## Prompt lifecycle

The host's `PluginAgentHandler::prompt()` calls `handle_prompt()` which invokes `acp_hub.prompt()` directly. This call is **blocking** — it does not return until the agent turn completes. The returned `PromptResponse` includes a real `StopReason` (e.g. `end_turn`, `max_tokens`, `cancelled`), following the ACP spec.

Multiple concurrent chats are supported: each incoming prompt request is dispatched via `spawn_local`, so one blocking prompt does not prevent other sessions from proceeding.

## Message ordering with sendChain

All plugin `flushBlock` calls are serialized through a promise chain (`sendChain`). This ensures messages are delivered to the IM platform in the correct order, even when multiple blocks complete in rapid succession.

## Tool call field naming

ACP spec conventions apply: tool calls use `title` (not `name`), and `tool_call_update` fields are flattened (not nested).
