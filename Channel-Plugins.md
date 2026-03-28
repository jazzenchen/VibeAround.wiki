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

## Block-based rendering

All channel plugins use block-based rendering for agent output. Each contiguous run of the same variant (thinking, tool use, text) forms one block. When the variant changes, the current block is sealed (never edited again) and a new message starts. This applies across all plugins:

- **Feishu**: each block becomes a separate interactive card
- **Telegram**: each block uses `sendMessage` + `editMessageText` for streaming within the block
- **WeChat**: each block is sent as a separate message

All `flushBlock` calls are serialized via a promise chain (`sendChain`) to prevent out-of-order delivery.

## Slash commands

Plugins support the `/help` slash command, which returns the agent's cached command list combined with system commands (`/new`, `/switch`, `/close`, `/help`). The agent's command list is cached in the ACPPod via `available_commands_update` and queryable by plugins through `ext_method("channel/list_agent_commands")`.

## Typing and emoji indicators

Plugins await their platform's typing/activity indicator before calling `prompt()`. This ensures the indicator is visible before the prompt can return:

- **Feishu**: awaits `addReaction()` (emoji) before prompt
- **WeChat**: awaits `startTyping()` before prompt

## Current examples in the repository

### Telegram

Telegram is configured with a bot token and works well as a lightweight remote chat surface. Uses block-based rendering with `sendMessage` + `editMessageText` per block, with a typing indicator interval during agent turns.

### Feishu / Lark

Feishu uses app credentials and can expose richer messaging features such as interactive cards, reactions, message edits, and media. Each output block is rendered as a separate card. Awaits `addReaction()` before prompt dispatch.

### WeChat bridge channel

The WeChat bridge plugin is modeled like any other channel plugin. Each output block is sent as a separate text message. Awaits `startTyping()` before prompt dispatch.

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
