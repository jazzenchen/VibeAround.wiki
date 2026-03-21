# 运行语义

本页说明系统在用户可见层面的运行时语义。

## Session 是交互的基本单位

对于面向聊天的流程，VibeAround 将 session 视为执行状态的核心单位。

一个 session 会携带：

- 消息历史或对话连续性
- busy state
- 当前选中的 agent
- 命令处理上下文

这也是为什么多个 surface 能保持一致体验：虽然入口不同，但最终都会落到 session 级语义上。

## 单 session 同时只处理一个活跃任务

一个 session 通常一次只处理一个活跃任务。

当 session 处于 busy 状态时，新的工作会根据具体 surface 的行为被排队、拒绝或延后处理。目标是保持 session 行为确定，而不是把多个并发轮次混入同一个有状态线程中。

具体 UX 可以因 surface 而异，但语义规则不变：一个 session 不应该在同一时刻含混地处理多个活跃轮次。

## Agent 切换

切换 active agent 是一个正式的 session 级操作。

这意味着：

- session 会更新后续工作应由哪个 agent 处理
- 后续消息会使用新选择的 agent
- 运行时可能会根据 backend 生命周期规则停止、替换或重新绑定当前 backend 实例

用户可以通过以下方式触发：

- slash command，例如 `/agent <name>`
- UI 控件，例如 agent selector
- 某些 channel 提供的命令适配方式

Session 级 agent switch 不等于修改配置里的全局默认 agent。

## 默认 agent 与 active agent 的区别

这两个概念相关，但并不相同。

### 默认 agent

默认 agent 来自配置，用于某个 session 需要初始选择时的默认值。

### Active agent

Active agent 是某个具体 session 当前实际选择的 agent。

这意味着某个 session 可以偏离配置中的默认 agent，而无需改写全局配置。

## Disable 与 delete 的区别

这两个动作应当区别理解。

### Disable

Disable 表示某项运行时能力仍然被系统识别，但不再参与新的工作。

例如：

- 被禁用的 agent 仍在配置中，但不能再用于新的 session
- 被禁用的 channel 仍然保留配置，但不会启动，或不会被提供给用户使用

### Delete

Delete 表示某个配置项或运行时对象被彻底移除。

具体在 UI 上如何呈现取决于 surface，但从运行语义上看，它比 disable 更彻底。

## Web chat 的语义

Web chat 现在是一个基于 channel 的 surface。

这意味着：

- websocket 入站消息会先适配成结构化 channel message
- session 规则会以与其他 channels 相同的方式生效
- 输出结果会作为 channel notification 发出，再适配回 websocket 消息

浏览器 UI 并不持有 session 真相。它只是共享运行时模型上的一个 surface。

## Channel 的语义

Channel 是 transport surface，不是 session 真相的来源。

Channel 可以：

- 发起消息
- 渲染出站通知
- 提供 channel 特有的控制方式

但 busy state、当前 agent 这类 session 级含义，仍由中心层统一管理。

## 运维预期

建议从以下角度理解运行时行为：

- 修改配置会影响后续运行时行为
- 单个 session 的 agent 切换只影响后续轮次，不影响历史输出
- 各类 transport adapter 可以不同，但不同 surface 的运行语义应保持一致
- UI 上的差异不代表底层 session 规则不同

## 相关页面

- [架构说明](Architecture-CN)
- [支持的智能体](Supported-Agents-CN)
- [产品入口说明](Product-Surfaces-CN)
- [配置模型](Configuration-Model-CN)
