# 架构说明

从整体上看，VibeAround 由这些部分组成：

- agent runtimes
- PTY 与 tmux 风格 session 管理
- Web surfaces
- desktop control surfaces
- channel plugin integrations

它的架构目标，是让同一套底层运行时同时被本地 UI 和远程聊天入口访问。
