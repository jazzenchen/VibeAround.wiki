# Tmux Guide

The Web Terminal in VibeAround works standalone, but can optionally be paired with tmux on the host. This guide covers when and how to use it.

## Why tmux is optional

tmux is not a core dependency — the Web Terminal gives you a full shell without it. Pair with tmux when you want:

- **Session persistence across browser closes** — the shell keeps running even after you close the tab or disconnect
- **Multi-device continuity** — start on a laptop, reattach from a phone later
- **Long-running processes** — builds, watchers, servers that should keep going when you walk away

If none of the above applies, skip tmux and use the Web Terminal directly.

## Typical workflow

1. Start a Web Terminal pane from the web dashboard.
2. On the host, either let VibeAround start tmux for you or run `tmux new -s work` yourself.
3. Do your work inside tmux.
4. Close the browser — the tmux session keeps running.
5. Reconnect from any device, reattach to the same session, continue.

## Detach behavior

The `tmux.detach_others` setting (default `true`) controls what happens when a new client attaches to a session that already has other clients:

| Value | Behavior |
|---|---|
| `true` | Attaching detaches other clients — clean "one viewer at a time" semantics |
| `false` | Multiple clients share the same view simultaneously |

Set it in `~/.vibearound/settings.json`:

```json
{
  "tmux": {
    "detach_others": true
  }
}
```

## Pane operations

If your terminal surface exposes tmux-style controls, common actions include:

- horizontal split
- vertical split
- pane navigation
- pane close

These map to the standard tmux prefix keybindings on the host.

## Native terminal access

You can also attach to the same tmux session from a native terminal over SSH:

```bash
ssh you@host
tmux attach -t work
```

For macOS users, iTerm2 with `tmux -CC` often feels the most native.

## Related pages

- [Product Surfaces](Product-Surfaces)
- [Setup Guide](Setup-Guide)
- [Configuration Model](Configuration-Model)
