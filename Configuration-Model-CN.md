# 配置模型

VibeAround 面向用户的配置模型围绕一个核心文件展开：

- `~/.vibearound/settings.json`

本页说明应该如何理解这套配置，以及它是如何映射到运行时行为中的。

## 设计原则

这套配置模型的设计目标是：

- local-first
- 显式可控
- 与入口无关
- 面向运行时

这意味着同一个配置文件会同时控制 desktop、web 和 chat surfaces 中的 agent 可用性、channel 行为、tunnel 行为以及其他运行时能力。

## 一套配置，多个入口共享

Desktop app、web dashboard 和 IM channels 不是三套彼此独立的配置系统。

它们共享同一套运行时模型，因此有几个直接结果：

- onboarding 写入的值会影响整个系统
- 修改默认 agent 会影响未来 session 的初始化
- 启用某个 channel 会影响运行时是否会启动它
- tunnel 配置会影响 web surface 的远程访问行为

## 主要配置域

### Agent 设置

Agent 相关配置决定：

- 哪些 agents 处于启用状态
- 默认使用哪个 agent
- 各个支持的 agent 所需的 backend-specific 配置

### Channel 设置

Channel 相关配置决定：

- 启用哪些 channels
- 每个 channel 所需的凭据
- channel 级别的 verbose 或功能选项
- 运行时是否拥有启动某个插件所需的足够信息

### Tunnel 设置

Tunnel 相关配置决定：

- 使用哪个 provider
- provider 对应的凭据
- 固定 hostname 或公网 URL 行为

### Terminal 与 tmux 设置

这部分配置会影响：

- 持久化终端行为
- tmux attach 语义
- 跨设备 session 行为

## 配置如何在运行时生效

运行时会读取 `settings.json`，并据此初始化：

- agent 的可用性与默认值
- channel 的启动行为
- tunnel 的启动行为
- 某些运行时 UI 默认行为

一个比较清晰的理解方式是：

- configuration 回答的是系统“被允许做什么、应该如何初始化”
- sessions 回答的是某个具体交互“此刻正在发生什么”
- transports 回答的是输入和输出“从哪里进入、到哪里离开”

## Onboarding 与配置

Onboarding 是用户首次定义以下信息的主要入口：

- 启用哪些 agents
- 默认 agent 是谁
- 若干运行时选项

这些值最终会持久化到 `settings.json`。

这意味着 onboarding 不是纯展示层 UI，而是配置生命周期的一部分。

## 手动编辑建议

如果手动编辑配置，建议注意：

- 保持 key 与当前运行时 schema 一致
- 在启动前确认凭据有效
- 启用 channel 时重新检查插件安装路径
- 切换 tunnel provider 时确认必填字段齐全
- 预期这些修改会影响未来的运行时初始化和未来的 session 行为，而不是已经完成的历史输出

## 常见误区

比较常见的误区包括：

- 修改了仓库内的示例文件，而不是 `~/.vibearound/settings.json`
- 启用了 channel，但没有安装对应 plugin runtime
- 选择了 tunnel provider，却没有填齐必需字段
- 误以为某个 session 内的 agent switch 会改写全局默认 agent

## 相关页面

- [安装与运行指南](Setup-Guide-CN)
- [支持的智能体](Supported-Agents-CN)
- [Channel 配置指南](Channel-Configuration-CN)
- [Tunnel 配置指南](Tunnel-Configuration-CN)
- [运行语义](Operational-Semantics-CN)
