# 运行语义

VibeAround 围绕“长生命周期 session + 多入口访问”来设计。

这意味着：

- session 可以独立于某一个 UI 页面持续存在
- Web、desktop 和 channel surfaces 可以访问同一套底层运行时
- onboarding 与配置决定哪些 agents 和 channels 处于激活状态
- channel 的运行行为取决于各插件声明的 capabilities
