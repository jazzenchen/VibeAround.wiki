# 运行语义

VibeAround 围绕长生命周期的会话和多入口构建。实际使用中这意味着：

- 会话的生命周期可以超越任何单一 UI 视图
- 桌面端、Web、IM 入口都连到同一个底层 Runtime
- 引导与配置决定哪些 Agent 和频道处于启用状态
- 频道行为取决于每个插件声明的能力

## 会话生命周期

1. 用户从任意入口（Web Chat、IM 频道、桌面 Chat）发送消息。
2. ACP Hub 为目标 Agent 创建或复用一个 `ACPPod`。
3. 如果 Agent 子进程尚未启动，ACPPod 通过 `StdioAcpProvider` 启动它。
4. Prompt 被派发给 Agent。按 ACP 规范，每次 `prompt()` 调用是阻塞的。
5. Agent 流式返回响应，带有真实的 `StopReason`（如 `end_turn`、`max_tokens`、`cancelled`）。
6. 会话持续存在，直到 Agent 进程退出或 Runtime 关闭。

支持多会话并发：每个入站 Prompt 通过 `spawn_local` 派发，单个阻塞 Agent 不会阻塞其他会话。

### 已知限制 — 会话不持久化

Agent 会话存在内存中，VibeAround 重启后会丢失。持久化在规划中但尚未实现。

## 工作空间解析

Agent 会话启动时，宿主通过 `resolve_workspace(agent_kind)` 解析工作空间：

1. 如果 `settings.json` 中设置了 `default_workspace`，直接使用。
2. 否则使用自动生成路径：`~/.vibearound/workspaces/{agent_kind}-default`。

`settings.json` 的 `workspaces` 数组持有所有已配置的工作空间路径（内置与用户添加）。桌面端的工作空间页签会写入该列表和 `default_workspace` 字段。

### 默认工作空间路径

| Agent | 默认工作空间 |
|---|---|
| Claude Code | `~/.vibearound/workspaces/claude-default` |
| Gemini CLI | `~/.vibearound/workspaces/gemini-default` |
| Codex CLI | `~/.vibearound/workspaces/codex-default` |
| Cursor CLI | `~/.vibearound/workspaces/cursor-default` |
| Kiro CLI | `~/.vibearound/workspaces/kiro-default` |
| Qwen Code | `~/.vibearound/workspaces/qwen-code-default` |
| OpenCode | `~/.vibearound/workspaces/opencode-default` |

## Agent 切换

对话中途切换 Agent：

1. 用户在任意入口执行 `/switch <agent>`。
2. 会话层终止当前 ACPPod（优雅关闭子进程）。
3. 下一条 Prompt 到来时，为请求的 Agent 创建新的 ACPPod 并启动新子进程。

`/switch` **不会** 迁移上下文 — 新 Agent 以全新状态启动，不会继承旧对话。这是有意为之的取舍：VibeAround 不尝试在异构 CLI 之间翻译内部状态。

## 会话接力

接力把同一个编程会话在终端 Agent 与 VibeAround 管理的入口（IM、Web Chat、Web Terminal shell）之间迁移：

1. 用户在终端执行 `/handover`（或对支持 Skill 的 Agent 执行 `/vibearound handover`）。
2. Agent 调用 VibeAround 的 MCP 工具，由 `pickup_codes.rs` 分配一个 2 分钟内有效的 pickup 令牌。
3. 令牌展示给用户：`/pickup <code>`。
4. 用户把 pickup 指令粘贴到任意已连接的 IM 频道或 Web Chat。
5. 新入口以完整的 Agent 上下文恢复会话 — 其底层是复用 Agent 自己的会话 ID。

这种机制可行，是因为我们不搬运 Agent 的内部状态，而是直接复用 Agent 自身的会话概念。支持具有可恢复会话句柄的 Agent：Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code。OpenCode 目前未暴露此类句柄。

## 斜杠命令

VibeAround 识别两类斜杠命令：

### 系统命令

完全由 VibeAround Runtime 处理，不会转发给 Agent：

| 命令 | 行为 |
|---|---|
| `/help` | 显示当前入口与 Agent 可用的命令 |
| `/new` | 重置会话，在当前 Agent 上开启新对话 |
| `/switch <agent>` | 终止当前 Agent 桥接并切换到另一个 |
| `/profile <name>` | 切换 profile |
| `/close` | 关闭当前会话 |
| `/handover` | 导出当前会话，生成 `/pickup <code>` 令牌 |
| `/pickup <code>` | 在本入口恢复另一入口移交过来的会话 |
| `/pair <code>` | 授权浏览器配对请求（详见 [认证与访问控制](Authentication-CN)） |

Slack 中 `/` 前缀会被客户端拦截，请改用 `/va` 或 `/vibearound`（例如 `/va switch claude`）。

### Agent 透传

`/agent <command>` 把命令原样转发给底层 Agent。这让 Agent 原生的斜杠命令（如 Claude Code 的 `/status`）也能在没有 Agent 自身客户端的 IM 对话里使用。Agent 的可用命令列表来自 `available_commands_update` 缓存，插件可通过 `ext_method("channel/list_agent_commands")` 查询。

## Block 渲染模型

频道插件使用 SDK 的 `BlockRenderer` 把 Agent 输出转成平台消息。

渲染器：

1. 将 Agent 的流式输出视为内容事件序列（文本、工具调用、thinking）。
2. 把连续同类型的内容聚合成一个 block。
3. 类型切换或流结束时刷新当前 block。
4. 通过插件实现的 `sendBlock` / `editBlock` 把每个 block 下发到平台。

所有 `flushBlock` 调用通过 promise 链（`sendChain`）串行化，即使多个 block 连续完成也能保证顺序。每个频道插件有独立 chain，跨平台投递互不影响。

## Prompt 生命周期

宿主的 `PluginAgentHandler::prompt()` 会调 `handle_prompt()`，后者直接调 `acp_hub.prompt()`。该调用是阻塞的 — 直到 Agent 完成一轮对话才返回。按 ACP 规范，返回的 `PromptResponse` 包含真实的 `StopReason`。

## 工具调用字段命名

遵循 ACP 规范：工具调用使用 `title`（不是 `name`），`tool_call_update` 字段是扁平的（不嵌套）。

## 相关页面

- [架构说明](Architecture-CN)
- [支持的 Agent](Supported-Agents-CN)
- [产品入口](Product-Surfaces-CN)
- [频道插件](Channel-Plugins-CN)
- [认证与访问控制](Authentication-CN)
