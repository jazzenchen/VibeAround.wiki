# Channel Configuration

VibeAround supports chat-based channel access through plugins. At the moment, the documented official channels are:

- Telegram
- Feishu (Lark)
- WeChat (via OpenClaw bridge)

## Runtime model

Channels are transport surfaces managed by the runtime. They are not independent products with their own session truth.

That means:

- channels bring messages into the system
- the session layer owns conversation state and active-agent semantics
- the channel layer renders results back to the user

This is why IM channels and web chat can share one session model even though they use different transports.

## How channels are loaded

Channel plugins are separate runtime components.

For each enabled channel, the runtime expects a built plugin entry at:

- `~/.vibearound/plugins/<channel>/dist/main.js`

Examples:

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`
- `~/.vibearound/plugins/weixin-openclaw-bridge/dist/main.js`

Official plugin repositories:

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)
- [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge)

## Configuration prerequisites

Before a channel can start successfully, the runtime generally needs:

- the channel to be enabled in configuration
- required credentials for that channel
- the built plugin runtime in the expected plugin directory

If any of those are missing, the channel may remain unavailable even though it appears configured.

## Telegram

### Create a bot

1. open Telegram
2. talk to [@BotFather](https://t.me/BotFather)
3. create a bot and obtain the bot token

### Configure credentials

Add the Telegram section to `~/.vibearound/settings.json`:

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### Notes

- Telegram typically works through polling-style plugin behavior
- if Telegram access is network-restricted in your region, configure proxy settings as needed

## Feishu (Lark)

### Create an app

1. create a custom app in the [Feishu Open Platform](https://open.feishu.cn/app)
2. obtain the app credentials
3. grant the required permissions in the Feishu console

### Configure credentials

```json
{
  "channels": {
    "feishu": {
      "app_id": "YOUR_FEISHU_APP_ID",
      "app_secret": "YOUR_FEISHU_APP_SECRET"
    }
  }
}
```

### Notes

- Feishu is connected through the installed channel plugin runtime
- exact transport details are plugin-specific and may evolve independently of the host wiki

## WeChat (OpenClaw bridge)

### Setup

The WeChat channel uses the OpenClaw bridge protocol. Authentication is done via QR code login at runtime — no static credentials needed in advance.

1. Start VibeAround
2. Use the QR login flow from the desktop app or web dashboard to authorize the bot

### Configure

Add the WeChat section to `~/.vibearound/settings.json`:

```json
{
  "channels": {
    "weixin-openclaw-bridge": {
      "base_url": "https://ilinkai.weixin.qq.com",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

The `bot_token` and `account_id` are populated automatically after QR login.

### Notes

- Uses long polling via `ilink/bot/getupdates`
- Supports typing indicators (`startTyping` / `stopTyping`)
- Block-based rendering: each variant block is sent as a separate message
- QR login capability is declared in the plugin's `plugin.json` and surfaced during onboarding

## Optional verbose settings

Channel plugins may support additional verbose output options.

Example:

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN",
      "verbose": {
        "show_thinking": false,
        "show_tool_use": true
      }
    }
  }
}
```

The exact supported keys depend on the channel plugin implementation.

## Commands and control flow

Channels are part of the same session model as web chat.

In practice, this means:

- the first message uses the configured default agent unless the session already chose another one
- channel-specific command adapters may expose agent-switch or help commands
- session-level command meaning is centralized even when the user triggers it from a chat surface

## Troubleshooting checklist

If a channel does not work as expected, check these items first:

- is the channel enabled in `~/.vibearound/settings.json`?
- are the required credentials present and valid?
- does `~/.vibearound/plugins/<channel>/dist/main.js` exist?
- is this a channel startup problem or a session-level routing problem?
- if agent switching seems wrong, is the issue about default agent or active agent for the current session?

## Related pages

- [Setup Guide](Setup-Guide)
- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting)
