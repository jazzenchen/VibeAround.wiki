# 支持的智能体

VibeAround 通过同一套共享运行时模型支持多个 coding agents。

## 当前支持的 agents

目前文档中支持的 agents 包括：

- Claude Code
- Gemini CLI
- OpenCode
- Codex

## “支持”意味着什么

一个 agent 被支持，意味着：

- 它可以在产品配置中被启用或禁用
- 可以从中选择一个作为默认 agent
- session 可以把任务路由给所选 agent
- 用户可以通过受支持的命令或 UI 控件切换某个 session 的 active agent

## 选择语义

VibeAround 中的 agent 选择不是单层概念。理解这套产品的关键，在于区分“这次选择到底作用在哪一层”。

### 默认 agent

默认 agent 来自配置和 onboarding。

它会在这些场景中生效：

- 新 session 需要一个初始 agent 选择时
- 某个 surface 开始工作时，还没有 session 级覆盖选择时

修改默认 agent 会影响未来的初始化行为，但不会自动改写所有已有 session 的 active agent。

### Session 的 active agent

Active agent 是某个具体 session 当前实际选择的 agent。

它影响的是：

- 这个 session 里的后续轮次
- 这个 session 的下一次工作会被路由到哪个 backend

它不会影响：

- 配置里的全局默认 agent
- 其他已有 session
- 已经产生的历史输出

## 切换是如何工作的

一个 session 可以通过受支持的命令或 UI 控件切换自己的 active agent。

例如：

- slash command，例如 `/agent <name>`
- surface 上的 agent selector
- 某些 channel 提供的命令适配方式

当切换发生时，运行时会更新这个 session 后续请求的路由目标。根据 backend 生命周期规则，运行时可能会停止、替换或重新绑定后续工作使用的 backend 实例。

## 启用与禁用语义

### Enabled

启用的 agent 可以被选择，也可以参与新的路由决策。

### Disabled

被禁用的 agent 仍然被系统识别，但不应再参与新的工作。

通常这意味着：

- 在 onboarding 或 selector 中不应再作为有效新选择出现
- 不应再被用于新 session 的初始化
- 各个 surface 应明确反映其已禁用状态

具体在 UI 上如何呈现可以因 surface 而异，但运行时含义一致。

## 现有 sessions 与未来 sessions

这里的区别非常重要。

### 会影响未来 sessions 的变更

例如：

- 修改默认 agent
- 禁用某个 agent 参与新的选择
- 修改 onboarding 产生的默认值

### 只影响某个现有 session 的变更

例如：

- 在该 session 内切换 active agent
- 从 web chat 或某个 IM channel 发起 session scoped command

换句话说，系统明确区分配置层选择与 session 层选择。

## 运维建议

启用某个 agent 前，建议确认：

- 所需 backend 已安装
- 所需凭据或环境已就绪
- onboarding 与切换 UI 能正确呈现该 agent

如果要排查 agent 选择行为，建议优先问这几个问题：

- 这是默认 agent 的问题，还是 session 级 active agent 的问题？
- 该 agent 是否在配置中已启用？
- 这次变更预期应影响未来 sessions，还是当前这个 session？

## 相关页面

- [配置模型](Configuration-Model-CN)
- [运行语义](Operational-Semantics-CN)
- [架构说明](Architecture-CN)
