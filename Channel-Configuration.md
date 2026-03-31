# Channel Configuration

Channel plugins are configured in the `channels` section of `~/.vibearound/settings.json`. Each key under `channels` corresponds to a plugin name, and the value is passed directly to that plugin during initialization.

## General structure

```json
{
  "channels": {
    "<plugin-name>": {
      "<plugin-specific-fields>": "...",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

Every channel supports an optional `verbose` object:

| Field | Type | Default | Description |
|---|---|---|---|
| `show_thinking` | boolean | `false` | Include agent thinking blocks in channel output |
| `show_tool_use` | boolean | `false` | Include tool-use blocks in channel output |

## How channels are loaded

For each enabled channel, the runtime expects a built plugin entry at:

- `~/.vibearound/plugins/<channel>/dist/main.js`

Examples:

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`
- `~/.vibearound/plugins/discord/dist/main.js`
- `~/.vibearound/plugins/weixin-openclaw-bridge/dist/main.js`
- `~/.vibearound/plugins/whatsapp/dist/main.js`

A channel is enabled when its configuration exists under `channels` with valid credentials. There is no separate `enabled` flag.

## Telegram

**Required field**: `bot_token`

### Setup

1. Open [@BotFather](https://t.me/botfather) on Telegram
2. Send `/newbot` and follow the prompts to create a bot
3. Copy the bot token

### Configuration

```json
{
  "channels": {
    "telegram": {
      "bot_token": "123456789:ABCdefGHIjklMNOpqrSTUvwxYZ",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### Behavior

- Any user who messages the bot starts a VibeAround session
- Agent responses stream back as edited messages (the message updates in real time)
- Supports streaming edits, thinking display, and tool-use display

## Feishu / Lark

**Required fields**: `app_id`, `app_secret`

### Setup

1. Go to the [Feishu Open Platform](https://open.feishu.cn/app) and create a new custom app
2. Under "Credentials", copy the App ID and App Secret
3. Grant the required permissions in the Feishu console
4. Configure event subscriptions to receive messages
5. Add the bot to the desired groups or enable it for direct messages

### Configuration

```json
{
  "channels": {
    "feishu": {
      "app_id": "cli_xxxxxxxxxxxx",
      "app_secret": "your-app-secret",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### Behavior

- Messages are received via Feishu event subscriptions
- Responses are rendered as interactive card messages that update in real time
- Supports streaming edits via card updates

## Discord

**Required field**: `bot_token`

### Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Click **New Application** and give it a name
3. Go to the **Bot** section and click **Reset Token** to generate a bot token
4. **Enable Privileged Gateway Intents**:
   - Toggle ON: **Message Content Intent**
   - Toggle ON: **Server Members Intent** (optional, but recommended)
5. Go to **OAuth2** > **URL Generator**
6. Select scopes: `bot`
7. Select bot permissions:
   - `Send Messages`
   - `Read Message History`
   - `Embed Links`
8. Copy the generated invite URL and open it in your browser to add the bot to your server

### Invite URL permissions

The minimum permissions needed are:

- `Send Messages` -- to reply in channels
- `Read Message History` -- to read context
- `Embed Links` -- for rich message formatting

### Configuration

```json
{
  "channels": {
    "discord": {
      "bot_token": "your-discord-bot-token",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### Behavior

- The bot responds when **@mentioned** in a channel -- it does not respond to all messages
- Each Discord channel where the bot is mentioned becomes a VibeAround session
- Agent responses stream back as edited messages (the message updates in real time)
- Required intents: `Guilds`, `GuildMessages`, `MessageContent`

## WeChat (OpenClaw Bridge)

**Required fields**: none (authentication is via QR code at runtime)

### Setup

1. Start VibeAround
2. The plugin displays a QR code in the terminal
3. Scan the QR code with the WeChat mobile app to authorize

### Configuration

```json
{
  "channels": {
    "weixin-openclaw-bridge": {
      "verbose": {
        "show_thinking": false,
        "show_tool_use": false
      }
    }
  }
}
```

### Behavior

- Messages are sent as plain text (no streaming edits or message editing)
- Send-only: the plugin sends responses but cannot edit previously sent messages
- QR login capability is declared in the plugin manifest and surfaced during onboarding

## WhatsApp

> **Status: NOT FUNCTIONAL.** Baileys v7 has an upstream bug that prevents device linking from completing. See [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422). The plugin code is ready and will work once the upstream issue is resolved.

**Required fields**: none (authentication is via pairing code at runtime)

### Configuration

```json
{
  "channels": {
    "whatsapp": {
      "verbose": {
        "show_thinking": false,
        "show_tool_use": false
      }
    }
  }
}
```

### Behavior (once upstream fix lands)

- On startup, a pairing code is displayed for linking via the WhatsApp mobile app
- Messages are sent as plain text (no streaming edits or message editing)
- Send-only: the plugin sends responses but cannot edit previously sent messages

## WebSocket (built-in)

The `ws` channel is the built-in WebSocket channel used by the web dashboard. It is not a plugin -- it is part of the Rust runtime. But its verbose settings can be configured:

```json
{
  "channels": {
    "ws": {
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

## Commands and control flow

Channels are part of the same session model as web chat. This means:

- The first message uses the configured default agent unless the session already chose another one
- Channel-specific command adapters expose `/help` and system commands (`/new`, `/switch`, `/close`)
- Session-level command meaning is centralized even when the user triggers it from a chat surface

## Troubleshooting checklist

If a channel does not work as expected, check:

1. Is the channel configured in `~/.vibearound/settings.json`?
2. Are the required credentials present and valid?
3. Does `~/.vibearound/plugins/<channel>/dist/main.js` exist?
4. Is this a channel startup problem or a session-level routing problem?
5. For Discord: is Message Content Intent enabled in the Developer Portal?
6. For Feishu: are event subscriptions configured?

## Related pages

- [Channel Plugins](Channel-Plugins)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
