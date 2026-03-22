# 架构说明

本页说明 VibeAround 当前稳定的高层架构。

它不是重构记录，也不是路线图，而是一份帮助用户和开发者理解系统结构的说明文档。

## 核心思路

VibeAround 的目标，是让多个产品入口共享同一个运行时。

它不把 desktop、web、terminal 和 chat channel 当成几套彼此独立的工具，而是尽量让它们围绕同一套运行时语义组织起来：

- 同一套以 session 为中心的交互模型
- 同一套 agent 选择模型
- 同一套 terminal / PTY 生命周期模型
- 同一套 channel 路由模型

这也是为什么不同入口能够表现得像同一套系统，而不是彼此割裂。

## 主要概念

理解当前架构时，可以先抓住四个概念：

- **channels**：消息从哪里进入和离开系统
- **sessions**：聊天会话行为由谁协调
- **agents**：coding backend 由谁管理和执行
- **PTY**：terminal session 由谁创建、跟踪和附加

这四部分共同构成了 VibeAround 的共享运行时。

## 产品入口

从用户视角看，VibeAround 当前主要有三个入口：

- **Desktop app**：负责 onboarding、本地控制和运行状态可视化
- **Web dashboard**：用于 terminals、tmux sessions 和 chat
- **IM channels**：通过插件提供轻量级远程访问

这些入口在表现层上不同，但底层连接的是同一个运行时模型。

## 当前运行时结构

当前高层结构可以概括为：

- `channel_manager`
- `session_hub`
- `agent_manager`
- `pty`

### `channel_manager`

`channel_manager` 负责消息的入口和出口。

它接收来自不同 channel transport 的用户输入，也负责把系统输出送回正确的目标入口。

例如：

- 内部的 web channel
- Telegram、Feishu 这类外部插件 channel

它不负责决定一段对话应该如何推进，而是保证所有消息都以一致方式进入和离开运行时。

### `session_hub`

`session_hub` 是 chat-session 行为的协调中心。

它主要负责：

- 解析并持有 session 生命周期
- 缓冲同一 session 内的普通消息流
- 应用 session 级别的规则
- 向其他运行时管理模块发布事件

可以把它理解为回答这些问题的地方：

- 这条消息属于哪个 session？
- 当前 session 是否处于 busy 状态？
- 这次输入应该进入正常队列，还是作为控制请求立即生效？

### `agent_manager`

`agent_manager` 负责 agent 运行时生命周期和面向 agent 的消息交付。

它会处理：

- 准备被选中的 coding backend
- 在需要时启动或复用运行时状态
- 把工作发送给选定的 agent
- 接收 agent 侧事件，再回传给运行时其他部分

这个层的重点是 backend execution，也就是如何把工作送到 Claude Code、Gemini CLI、Codex、OpenCode 等支持的 agent。

### `pty`

PTY 相关能力现在集中在一个 `pty/` 模块中。

它按职责分为：

- `pty/runtime.rs`：低层 PTY 进程与桥接行为
- `pty/session.rs`：PTY session 类型与 registry 状态
- `pty/manager.rs`：PTY session 生命周期编排
- `pty/mod.rs`：稳定的对外入口

这样可以把 terminal runtime 相关问题和 chat session 相关问题更清楚地分开。

## 消息流如何工作

可以用下面这个简化路径理解系统中的消息流：

1. 某个产品入口接收到用户输入
2. 对应的 channel transport 将输入适配成运行时可处理的结构化数据
3. `channel_manager` 把请求转发给 `session_hub`
4. `session_hub` 解析目标 session 并应用 session 规则
5. 如果需要调用 agent，则由 `agent_manager` 把任务发送给选定 backend
6. agent 侧事件回流到 `session_hub`
7. `session_hub` 再发布出站事件
8. `channel_manager` 将结果适配回正确的 channel transport

不同入口的 transport 可以不同，但运行时语义保持一致。

## 内部与外部 channels

VibeAround 当前支持两类 channels。

### Internal channels

Internal channels 运行在主运行时内部。

当前例子：

- Web dashboard 使用的 web channel

### External channels

External channels 通常是独立进程，以插件形式存在。

例如：

- Telegram
- Feishu

虽然 transport 方式不同，但它们仍然参与同一套运行时路由模型。

## 当前架构下的 Web chat

Web chat 现在被视为统一路由模型的一部分。

这意味着：

- websocket 流量先由 web channel 层进行适配
- Web surface 被建模为一个 internal channel
- 浏览器来的入站消息会沿着与其他 channel 相同的运行时路径进入系统
- 出站结果也会再经由 channel 层返回浏览器

这样 Web chat 就不是一条特殊旁路，而是统一架构中的正常组成部分。

## 协议模型

VibeAround 在运行时通信中使用 ACP 风格的结构化事件 payload。

理解时，最好把 **payload 语义** 和 **transport** 分开看：

- websocket 是 transport
- stdio JSON-RPC 是插件常见的一种 transport style
- ACP 风格 payload 描述的是运行时中流动的结构化事件本身

这样即使不同入口使用不同 transport，也仍然可以共享一致的运行时语义。

## 为什么这套架构重要

这套架构带来的价值包括：

- 多个产品入口共享同一套运行时模型
- channel routing、session coordination、agent execution 和 PTY management 职责更清晰
- 更适合承载持久化 terminal workflow
- 后续增加新 channel 时，不需要重写整个交互模型
- 无论是用户还是维护者，都更容易建立清晰的整体理解

## 相关页面

- [Wiki 首页](Home)
- [产品入口说明](Product-Surfaces-CN)
- [配置模型](Configuration-Model-CN)
- [运行语义](Operational-Semantics-CN)
- [支持的智能体](Supported-Agents-CN)
- [Tmux 指南](Tmux-Guide-CN)
