# tmux & Seamless Device Switching

VibeAround supports attaching to tmux sessions, so you can take unfinished work with you. Start a coding session on one device, detach, and pick it up from another — the web dashboard, a different browser, or a native terminal client via SSH.

## How It Works

When you create a session in the web dashboard, you can choose to attach it to a tmux session on the host machine. If you close the browser tab or lose connectivity, the tmux session keeps running in the background. Reconnect from any device and you're right back where you left off.

By default, attaching to a session detaches other clients (`tmux attach -d`). This gives you clean single-viewer semantics — open the dashboard on your phone and the previous browser tab gracefully disconnects. To allow multiple viewers on the same session, set `tmux.detach_others` to `false` in `~/.vibearound/settings.json`.

## Pane and Split Operations

The web terminal supports tmux-style pane and split operations. The prefix key is **Ctrl+b** (press Ctrl+b, release, then press the key below).

| Action | Shortcut |
|--------|----------|
| Vertical split | **Ctrl+b** then **%** |
| Horizontal split | **Ctrl+b** then **"** |
| Move focus (pane navigation) | **Ctrl+b** then **↑ ↓ ← →** (arrow keys) |
| Cycle through panes | **Ctrl+b** then **o** |
| Show pane numbers | **Ctrl+b** then **q** (press the number to jump) |
| Close current pane | **Ctrl+b** then **x** |

## Recommended: iTerm2 with tmux -CC

For the best experience on Mac, use [iTerm2](https://iterm2.com)'s native tmux integration mode. Instead of rendering tmux inside a terminal emulator, iTerm2 maps each tmux window/pane to a native tab/split — giving you native scrollback, copy-paste, and keyboard shortcuts while backed by a persistent tmux session.

### Quick Start

```bash
# SSH into your VibeAround host and attach with tmux -CC
ssh your-host -t "tmux -CC attach -t my-session"
```

Or from an existing SSH session:

```bash
tmux -CC attach -t my-session
```

iTerm2 detects the `-CC` flag and switches to native integration mode automatically.

### The Workflow

- At work: start a vibe coding session from the web dashboard on your PC
- On the go: check progress or send quick instructions from your phone via the web dashboard or Telegram
- At home: SSH with `tmux -CC` from iTerm2 for a fully native terminal experience — same session, same state

**PC → mobile → another PC → back again**, all seamless.
