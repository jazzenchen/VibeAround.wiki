# Tmux 指南

Tmux 是可选功能。不开 tmux 时，VibeAround 也可以使用普通 terminal launch 和浏览器 PTY。

当你希望 shell 在浏览器刷新或 terminal window 变化后继续存在时，可以使用 tmux。

## 基本模式

在 workspace 中启动 tmux session：

```bash
tmux new -s vibearound
```

从另一个 terminal attach：

```bash
tmux attach -t vibearound
```

## Web Terminal

Web Terminal 可以像普通 shell 一样 attach 到 tmux：

```bash
tmux attach -t vibearound
```

这适合在手机或平板上通过 paired tunnel 访问。

## 建议

- 用项目名命名 session。
- 每个主要 workspace 保持一个 tmux session。
- Agent resume 用 Launch sessions；shell 持久化用 tmux。
- 公网 tunnel URL 必须通过 pairing 保护。
