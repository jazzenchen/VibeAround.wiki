# tmux Guide

VibeAround works well with tmux-backed terminal workflows.

## Why tmux matters here

tmux lets a terminal session continue running even if the browser or device disconnects.

This is especially useful when you want to:

- start work on one machine
- reconnect from another device
- keep a long-running coding process alive

## Typical model

A common workflow is:

1. start from the web dashboard
2. attach the work to a tmux session on the host
3. disconnect and reconnect later from another device
4. continue from the same terminal state

## Detach behavior

Depending on configuration, attaching from one place may detach another viewer. This is useful when you want clean single-view semantics.

## Pane operations

If your terminal surface exposes tmux-style controls, common actions include:

- horizontal split
- vertical split
- pane navigation
- pane close

## Native terminal usage

You can also reconnect through a native terminal client over SSH and attach directly to the same tmux session.

For macOS users, iTerm2 with `tmux -CC` is often a strong option for native-feeling terminal access.

## Related pages

- [Product Surfaces](Product-Surfaces)
- [Setup Guide](Setup-Guide)
