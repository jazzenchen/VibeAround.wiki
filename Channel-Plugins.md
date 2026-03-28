# Channel Plugins

VibeAround models chat integrations as channel plugins.

A channel is not just a notification endpoint. It is an operating surface that lets you reach the same agent system from an IM app.

## What a channel plugin defines

Each channel plugin declares its own:

- plugin identity and runtime entry
- configuration schema
- capability flags
- optional authentication methods

This lets the host discover plugins and present platform-appropriate onboarding flows.

## Why this model matters

Different IM platforms behave differently. Some support streaming updates, interactive cards, message edits, reactions, or media. Others are intentionally simpler.

VibeAround keeps those differences visible instead of flattening them away.

## Current examples in the repository

### Telegram

Telegram is configured with a bot token and works well as a lightweight remote chat surface.

### Feishu / Lark

Feishu uses app credentials and can expose richer messaging features such as streaming, interactive cards, reactions, message edits, and media.

### WeChat bridge channel

The WeChat bridge plugin is modeled like any other channel plugin.

Its current configuration schema includes values such as:

- `base_url`
- `bot_token`
- `account_id`

It can also declare QR-based login support through plugin auth capabilities. That allows onboarding to offer a QR login flow instead of requiring only static credentials.

## Onboarding behavior

During onboarding, VibeAround can:

- discover installed channel plugins
- inspect each plugin's declared config schema
- render different forms for different channel types
- expose plugin-specific connection flows such as token setup, app credentials, or QR login

## Runtime location

Built channel plugin bundles are loaded from:

- `~/.vibearound/plugins/<channel>/dist/main.js`

Project-scoped plugins can also be discovered from the repository plugin directory during development.

## Configuration examples

Common channel settings include:

- `bot_token`
- `app_id`
- `app_secret`
- `base_url`
- `account_id`
- `verbose.show_thinking`
- `verbose.show_tool_use`

## Summary

Channel plugins are the abstraction that makes VibeAround practical across Telegram, Feishu, WeChat, and future chat platforms, while preserving the real constraints and strengths of each platform.
