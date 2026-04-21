# Tmux 指南

VibeAround 的 Web Terminal 可以独立使用，也可以按需搭配宿主上的 tmux。本指南说明何时以及如何启用 tmux。

## 为什么 tmux 是可选的

tmux 不是核心依赖 — Web Terminal 不依赖 tmux 就能提供完整的 shell。搭配 tmux 是为了：

- **会话跨浏览器关闭保留** — 关闭标签页 / 断连后 shell 仍在运行
- **多设备无缝接续** — 笔记本开始、手机继续
- **长跑进程** — 构建、watcher、服务器，离开座位也能继续

若以上都不需要，直接用 Web Terminal 即可。

## 典型流程

1. 在 Web 控制台打开一个 Web Terminal 面板。
2. 在宿主机上，让 VibeAround 帮你启动 tmux，或自行执行 `tmux new -s work`。
3. 在 tmux 里做事。
4. 关闭浏览器 — tmux 会话继续运行。
5. 从任意设备重新连上，attach 同一个会话，继续工作。

## Detach 行为

`tmux.detach_others` 设置（默认 `true`）控制新客户端 attach 到已有其他客户端的会话时的行为：

| 值 | 行为 |
|---|---|
| `true` | attach 时把其他客户端 detach 掉 — "一次一个观察者" 的干净语义 |
| `false` | 多个客户端同时共享同一视图 |

在 `~/.vibearound/settings.json` 中设置：

```json
{
  "tmux": {
    "detach_others": true
  }
}
```

## 面板操作

若你的终端界面暴露 tmux 风格的控件，常见操作：

- 横向分屏
- 纵向分屏
- 面板切换
- 面板关闭

这些映射到宿主上标准的 tmux 前缀快捷键。

## 原生终端接入

也可以通过 SSH 在原生终端里 attach 到同一个 tmux 会话：

```bash
ssh you@host
tmux attach -t work
```

macOS 用户配合 iTerm2 的 `tmux -CC`，体验最接近原生。

## 相关页面

- [产品入口](Product-Surfaces-CN)
- [安装指南](Setup-Guide-CN)
- [配置模型](Configuration-Model-CN)
