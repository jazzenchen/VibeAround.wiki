# tmux 与无缝设备切换

VibeAround 支持附加到 tmux 会话，让你可以随时带走未完成的工作。在一台设备上开始编程会话，断开连接，然后在另一台设备上继续——无论是 Web 控制台、其他浏览器，还是通过 SSH 连接的原生终端。

## 工作原理

在 Web 控制台创建会话时，可以选择将其附加到宿主机的 tmux 会话。关闭浏览器或断网后，tmux 会话仍在后台运行。从任何设备重新连接，立刻回到离开时的状态。

默认情况下，附加会话会断开其他客户端（`tmux attach -d`），保证"单一查看者"逻辑——在手机上打开控制台，电脑上的浏览器会自动断开。如需多人共享同一会话，在 `~/.vibearound/settings.json` 中设置 `tmux.detach_others` 为 `false`。

## 窗格与分屏操作

Web 终端支持 tmux 风格的窗格与分屏操作。前缀键是 **Ctrl+b**（先按 Ctrl+b 松开，再按下面的键）。

| 操作 | 快捷键 |
|------|--------|
| 垂直分屏 | **Ctrl+b** 然后 **%** |
| 水平分屏 | **Ctrl+b** 然后 **"** |
| 移动焦点（切换窗格） | **Ctrl+b** 然后 **↑ ↓ ← →** |
| 循环切换窗格 | **Ctrl+b** 然后 **o** |
| 显示窗格编号 | **Ctrl+b** 然后 **q**（按数字跳转） |
| 关闭当前窗格 | **Ctrl+b** 然后 **x** |

## 推荐：iTerm2 + tmux -CC

Mac 用户推荐使用 [iTerm2](https://iterm2.com) 的原生 tmux 集成模式。iTerm2 不在终端内渲染 tmux，而是将每个 tmux 窗口/窗格映射为原生标签页/分屏——原生滚动、原生复制粘贴、原生快捷键，同时由远程 tmux 会话持久化。

### 快速开始

```bash
# SSH 登录 VibeAround 宿主机，使用 tmux -CC 附加会话
ssh your-host -t "tmux -CC attach -t my-session"
```

或在已有 SSH 会话中：

```bash
tmux -CC attach -t my-session
```

iTerm2 会自动检测 `-CC` 标志并切换到原生集成模式。

### 工作流

- 在公司：通过 Web 控制台开启 Vibe 编程会话
- 在路上：通过手机 Web 控制台或 Telegram 查看进度、发送指令
- 在家里：iTerm2 + `tmux -CC` SSH 登录，获得完全原生的终端体验——同一会话，同一状态

**电脑 → 手机 → 另一台电脑 → 随时切回**，全程无缝。
