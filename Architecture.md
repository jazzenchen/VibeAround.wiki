# Architecture

At a high level, VibeAround combines:

- agent runtimes
- PTY and tmux style session management
- web surfaces
- desktop control surfaces
- channel plugin integrations

The architecture is designed so that the same underlying runtime can be reached from local UI surfaces and remote chat surfaces.
