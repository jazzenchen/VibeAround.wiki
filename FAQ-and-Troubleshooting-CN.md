# FAQ / Troubleshooting

本页汇总常见问题与第一轮排查建议。

## Web chat 能连上，但 agent 行为看起来不对

建议先检查：

- 问题出在全局默认 agent，还是当前 session 的 active agent？
- 当前 session 是否通过命令或 selector 切换过 agent？
- 目标 agent 是否在配置中已启用？

请记住：

- 修改默认 agent 会影响未来 session 的初始化
- 切换 active agent 只影响当前这个 session

## 某个 channel 已配置，但还是不能工作

建议检查：

- `~/.vibearound/settings.json` 中是否已启用该 channel
- 所需凭据是否存在
- `~/.vibearound/plugins/<channel>/dist/main.js` 是否存在
- 问题出在 channel 启动，还是 session 层路由

## Web dashboard 本地可用，但远程访问失败

建议检查：

- tunnel provider 是否已正确配置
- provider 对应的必填字段是否齐全
- 当前 tunnel 是临时入口，还是你预期中的稳定入口
- 问题出在 tunnel 层，还是 dashboard 本身

## 我改了配置，但当前行为没有完全变化

这通常是作用范围的问题。

建议先问：

- 这次修改影响的是 future sessions，还是 current session？
- 这属于 configuration-level default，还是 session-level active state？
- 受影响的运行时组件是否需要基于新配置重新启动？

## Disable 和 delete 有什么区别？

一般来说：

- disable 表示系统仍然知道这项能力存在，但它不应该再参与新的工作
- delete 表示对应配置或运行时对象被彻底移除

## Web chat 和 IM channels 的区别是什么？

它们是建立在同一套运行时模型之上的不同入口。

Transport 不同，但 session 行为、active-agent 语义以及 routing rules 的目标是一致的。

## 相关页面

- [架构说明](Architecture-CN)
- [配置模型](Configuration-Model-CN)
- [支持的智能体](Supported-Agents-CN)
- [Channel 配置指南](Channel-Configuration-CN)
- [Tunnel 配置指南](Tunnel-Configuration-CN)
