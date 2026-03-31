# 运行语义

VibeAround 围绕长生命周期的会话和多入口点构建。在实际使用中，这意味着：

- 会话的生命周期可以超越单个 UI 视图
- Web、桌面和 Channel 界面可以访问同一个底层运行时
- 引导和配置决定哪些 Agent 和 Channel 处于活跃状态
- Channel 行为取决于各插件声明的能力

## 会话生命周期

1. 用户从任一界面（Web 仪表盘、IM Channel、桌面端）发起会话。
2. ACP Hub 为目标 Agent 创建或复用一个 ACPPod。
3. ACPPod 通过 `StdioAcpProvider` 生成 Agent 子进程（如果尚未运行）。
4. Prompt 被分发给 Agent。每次 `prompt()` 调用按照 ACP 规范是阻塞的。
5. Agent 流式返回响应。响应包含真实的 `StopReason`（例如 `end_turn`、`max_tokens`、`cancelled`）。
6. 会话保持活跃，直到 Agent 进程退出或宿主关闭。

支持多个并发会话：每个传入的 prompt 通过 `spawn_local` 分发，因此一个阻塞的 Agent 不会阻止其他会话的执行。

### 已知问题：会话未持久化

Agent 会话保存在内存中，重启后会丢失。会话持久化已在计划中，但尚未实现。

## 工作区解析

当 Agent 会话启动时，宿主使用 `resolve_workspace(agent_kind)` 解析工作区目录：

1. 如果用户在 `settings.json` 中设置了 `default_workspace`，则直接使用。
2. 否则，使用自动生成的路径：`~/.vibearound/workspaces/{agent_kind}-default`。

例如，如果未设置 `default_workspace` 且 Agent 为 `claude`，工作区解析为 `~/.vibearound/workspaces/claude-default`。

`settings.json` 中的 `workspaces` 数组保存所有已配置的工作区路径（内置和用户添加的）。桌面应用的工作区标签页提供了管理此列表和设置默认值的 UI。

### 默认工作区路径

| Agent | 默认工作区 |
|---|---|
| Claude Code | `~/.vibearound/workspaces/claude-default` |
| Gemini CLI | `~/.vibearound/workspaces/gemini-default` |
| OpenCode | `~/.vibearound/workspaces/opencode-default` |
| Codex | `~/.vibearound/workspaces/codex-default` |

## 区块渲染模型

Channel 插件使用 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 中的 `BlockRenderer` 类将 Agent 输出转换为平台消息。

渲染器的工作方式如下：

1. Agent 输出以内容事件流的形式到达（文本、工具调用、思考区块）。
2. `BlockRenderer` 将连续的相同内容类型分组为单个区块。
3. 当内容类型发生变化或流结束时，当前区块被刷新。
4. 每个刷新的区块通过插件的发送方法投递到 IM 平台。

所有 `flushBlock` 调用通过 promise 链（`sendChain`）序列化。这确保消息按正确顺序投递到 IM 平台，即使多个区块在短时间内连续完成也是如此。

## Prompt 生命周期

宿主的 `PluginAgentHandler::prompt()` 调用 `handle_prompt()`，后者直接调用 `acp_hub.prompt()`。此调用是阻塞的——在 Agent 回合完成之前不会返回。返回的 `PromptResponse` 包含真实的 `StopReason`，遵循 ACP 规范。

## sendChain 消息排序

所有插件的 `flushBlock` 调用通过 promise 链（`sendChain`）序列化。即使多个区块在短时间内连续完成，也能保证正确的顺序。每个 Channel 插件有自己的链，因此向不同平台的投递是独立的。

## 工具调用字段命名

遵循 ACP 规范约定：工具调用使用 `title`（而非 `name`），`tool_call_update` 字段是扁平的（而非嵌套的）。

## 相关页面

- [架构](Architecture)
- [支持的 Agent](Supported-Agents)
- [产品界面](Product-Surfaces)
- [Channel 插件](Channel-Plugins)
