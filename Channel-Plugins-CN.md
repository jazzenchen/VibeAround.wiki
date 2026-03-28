# Channel Plugins

VibeAround 把聊天工具接入抽象成 channel plugin。

channel 不只是一个通知出口，它更像是一个远程操作入口，让你可以从 IM 工具访问同一套 agent 系统。

## 一个 channel plugin 会定义什么

每个 channel plugin 都会声明自己的：

- 插件身份与运行入口
- 配置模型
- capability flags
- 可选的鉴权方式

这样宿主就可以发现插件，并为不同平台展示合适的 onboarding 配置流程。

## 为什么这个模型重要

不同 IM 平台的能力差异很大。有的平台支持流式更新、交互卡片、消息编辑、表情反馈、媒体消息；有的平台则更适合做轻量接入。

VibeAround 不会把这些差异强行抹平，而是把它们保留下来。

## 基于 Block 的渲染

所有 channel plugin 都使用基于 block 的渲染来处理 agent 输出。同一变体（thinking、tool use、text）的连续 token 合并为一个 block。变体切换时，当前 block 被封存（不再编辑），开始新消息。各插件实现方式：

- **飞书**：每个 block 渲染为一张独立的交互卡片
- **Telegram**：每个 block 通过 `sendMessage` + `editMessageText` 实现块内流式更新
- **微信**：每个 block 作为独立消息发送

所有 `flushBlock` 调用通过 promise chain（`sendChain`）串行化，防止消息乱序投递。

## 斜杠命令

插件支持 `/help` 斜杠命令，返回 agent 缓存的命令列表加上系统命令（`/new`、`/switch`、`/close`、`/help`）。agent 的命令列表通过 `available_commands_update` 缓存在 ACPPod 中，插件可通过 `ext_method("channel/list_agent_commands")` 查询。

## 输入指示器

插件在调用 `prompt()` 之前会等待平台输入指示器就绪，确保指示器在 prompt 返回前可见：

- **飞书**：在 prompt 前 await `addReaction()`（表情）
- **微信**：在 prompt 前 await `startTyping()`

## 当前仓库中的几个例子

### Telegram

Telegram 通过 bot token 配置，适合作为轻量远程聊天入口。使用基于 block 的渲染，每个 block 通过 `sendMessage` + `editMessageText` 流式输出，agent 回合期间显示输入指示器。

### 飞书 / Lark

飞书通过 app credentials 配置，可以暴露更丰富的消息能力，例如交互卡片、reactions、message edits 和 media。每个输出 block 渲染为独立卡片。在 prompt 分发前 await `addReaction()`。

### 微信桥接 channel

微信桥接插件在模型上和其他 channel plugin 没有本质区别。每个输出 block 作为独立文本消息发送。在 prompt 分发前 await `startTyping()`。

它当前的配置模型包含例如：

- `base_url`
- `bot_token`
- `account_id`

它也可以通过插件鉴权能力声明二维码登录支持。这样 onboarding 就可以提供二维码登录流程，而不只是静态凭据输入。

## Onboarding 会怎么处理

在 onboarding 过程中，VibeAround 可以：

- 发现已安装的 channel plugins
- 读取各插件声明的配置模型
- 为不同 channel 类型渲染不同表单
- 暴露各插件自己的连接方式，例如 token、app credentials 或二维码登录

## 运行时位置

构建后的 channel plugin bundle 默认从这里加载：

- `~/.vibearound/plugins/<channel>/dist/main.js`

开发阶段也可以从仓库内的插件目录发现 project-scoped plugins。

## 常见配置项

常见的 channel 配置字段包括：

- `bot_token`
- `app_id`
- `app_secret`
- `base_url`
- `account_id`
- `verbose.show_thinking`
- `verbose.show_tool_use`

## 小结

channel plugin 这层抽象，让 VibeAround 可以同时支持 Telegram、飞书、微信以及后续更多聊天平台，同时又保留各平台真实的约束和能力边界。
