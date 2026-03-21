# 架构说明

本页说明 VibeAround 当前的高层架构。

## 核心思路

VibeAround 围绕三个核心概念组织系统：

- channels
- sessions
- agents

高层可以这样理解：

- channels 负责接收和投递面向用户的消息
- sessions 负责持有对话与执行状态
- agents 负责实际执行任务并回传结果

正是这种分层，让 desktop、web 和 chat-based surfaces 能表现为一套系统，而不是几套彼此割裂的工具。

## 架构分层

可以按从外到内的方式理解这套架构：

1. product surfaces 接收用户输入
2. channel transports 将输入适配为结构化运行时消息
3. session logic 决定这条消息应该如何处理
4. agent runtime 执行实际工作
5. outbound events 再被路由回最初的产品入口

## 主要 hubs

### ChannelHub

`ChannelHub` 是 channel 流量统一的入口和出口。

它主要负责：

- 启动 channel transports
- 接收 inbound channel messages
- 将结构化输入标准化为 hub 可处理的消息
- 把入站工作转交给 session 层
- 把出站通知路由回正确的 transport

`ChannelHub` 的核心职责是 transport routing，而不是保存对话真相。它确保所有产品入口都通过一致的路径进入和离开运行时。

Channel transports 可以是：

- 外部插件，通常通过 stdio JSON-RPC 接入
- 内部 transports，例如 web channel

### SessionHub

`SessionHub` 负责 chat-session 级别的行为。

它主要负责：

- 创建和查找 session
- 串行化同一 session 内的工作
- 跟踪 busy state
- 处理 slash commands
- 为 session 选择当前 active agent
- 将任务分发到 agent 层

`SessionHub` 是交互行为的有状态中心。如果系统需要回答“下一条消息该由哪个 agent 处理”或者“当前 chat 是否 busy”这类问题，语义就落在 session 层。

### AgentHub

`AgentHub` 负责 agent 运行时生命周期与消息交付。

它主要负责：

- 为 session 准备正确的 backend
- 启动或复用 agent 进程
- 将 prompt 或 task 发送给所选 backend
- 接收 agent backend 回传的流式事件
- 将这些事件再传回 session 与 channel 层

`AgentHub` 的核心关注点是 backend execution，而不是用户从哪个入口进入系统。

## 当前架构下的 Web chat

Web chat 不再绕过 hub 架构直接连接 agent。

现在的方式是：

- `ws_chat` 作为 websocket transport adapter
- Web surface 被建模为一个内部 `web` channel
- `WebChannelManager` 负责管理该 channel 的 websocket connections
- websocket 入站消息先转换为结构化 channel messages，再进入 `ChannelHub`
- 出站的 `ChannelNotification` 再被适配回浏览器可消费的 websocket 消息

这样 Web chat 就与其他 channels 共享同一套路由模型。

## 内部与外部 channels

VibeAround 当前支持两类 channels。

### External channels

External channels 是独立进程，通常以插件形式存在。

例如：

- Telegram plugin
- Feishu plugin

这类 channel 适合那些在宿主进程之外就拥有自己运行时与投递模型的入口。

### Internal channels

Internal channels 运行在宿主进程内部。

当前示例：

- web channel

这类 channel 适合本来就处在主运行时内部、但仍希望共享统一路由架构的产品入口。

## 协议模型

结构化 channel 流量使用 ACP 风格的消息 schema 作为数据格式。这里的 ACP 应理解为结构化事件负载模型，而不是独立的传输协议。

这个区分很重要：

- websocket 是 transport
- stdio JSON-RPC 是插件常用的 transport style
- ACP 风格结构化消息描述的是在路由链路中流动的事件 payload

不同 surface 的 transport 可以不同，但消息语义保持一致。

## 简化后的消息流

可以用下面的顺序理解：

1. 某个 channel transport 接收到用户消息
2. transport 把它适配成结构化运行时输入
3. `ChannelHub` 对消息进行标准化并转发
4. `SessionHub` 解析目标 session 并应用 session 规则
5. `AgentHub` 将任务发送给选定的 agent backend
6. agent 的流式输出沿链路返回
7. `ChannelHub` 向源 channel transport 发出 `ChannelNotification`
8. transport 再把输出适配回该入口自己的消息形式

## 为什么这个架构重要

这套结构为 VibeAround 带来：

- 跨产品入口的一致路由模型
- 基于 session 的 busy state 与命令控制
- transport 关注点与 agent 关注点的清晰分离
- agent 选择与切换逻辑的明确归属
- 在不重写 session 或 agent 核心的前提下继续增加 channels 的空间

## 这套架构不意味着什么

Hub 分层并不意味着所有 surface 都必须长得一样。

不同 surface 仍然可以在这些方面不同：

- 交互方式
- 展现层
- 支持的控制能力
- transport 实现细节

真正保持一致的是运行时语义：session 行为、agent 选择，以及以 channel 为中心的消息路由。

## 相关页面

- [产品入口说明](Product-Surfaces-CN)
- [配置模型](Configuration-Model-CN)
- [运行语义](Operational-Semantics-CN)
- [支持的智能体](Supported-Agents-CN)
