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

## 当前仓库中的几个例子

### Telegram

Telegram 通过 bot token 配置，适合作为轻量远程聊天入口。

### 飞书 / Lark

飞书通过 app credentials 配置，可以暴露更丰富的消息能力，例如 streaming、interactive cards、reactions、message edits 和 media。

### 微信桥接 channel

微信桥接插件在模型上和其他 channel plugin 没有本质区别。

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
