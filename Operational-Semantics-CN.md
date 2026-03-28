# 运行语义

VibeAround 围绕”长生命周期 session + 多入口访问”来设计。

这意味着：

- session 可以独立于某一个 UI 页面持续存在
- Web、desktop 和 channel surfaces 可以访问同一套底层运行时
- onboarding 与配置决定哪些 agents 和 channels 处于激活状态
- channel 的运行行为取决于各插件声明的 capabilities

## Prompt 生命周期

宿主的 `PluginAgentHandler::prompt()` 调用 `handle_prompt()`，后者直接调用 `acp_hub.prompt()`。该调用是**阻塞的**——在 agent 回合完成前不会返回。返回的 `PromptResponse` 包含真实的 `StopReason`（如 `end_turn`、`max_tokens`、`cancelled`），遵循 ACP 规范。

多路并发聊天通过 `spawn_local` 分发，一个阻塞的 prompt 不会阻止其他 session 继续执行。

## sendChain 消息排序

所有插件的 `flushBlock` 调用通过 promise chain（`sendChain`）串行化，确保消息按正确顺序投递到 IM 平台，即使多个 block 近乎同时完成。

## Tool call 字段命名

遵循 ACP 规范：tool call 使用 `title`（而非 `name`），`tool_call_update` 的字段是扁平的（而非嵌套）。
