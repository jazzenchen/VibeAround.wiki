# Channel Configuration

Channel plugins are configured in the `channels` section of `~/.vibearound/settings.json`. Each key under `channels` corresponds to a plugin name; the value is passed directly to that plugin during initialization.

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

For each enabled channel, the runtime expects a built plugin entry at either:

- `src/plugins/<channel>/dist/main.js` (bundled)
- `~/.vibearound/plugins/<channel>/dist/main.js` (user-installed)

A channel is enabled when its configuration exists under `channels` with valid credentials. There is no separate `enabled` flag.

## Telegram

**Required field**: `bot_token`

### Setup

1. Open [@BotFather](https://t.me/botfather) on Telegram
2. Send `/newbot` and follow the prompts
3. Copy the bot token

### Configuration

```json
{
  "channels": {
    "telegram": {
      "bot_token": "123456789:ABCdefGHIjklMNOpqrSTUvwxYZ",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

## Feishu / Lark

**Required fields**: `app_id`, `app_secret`

### Setup

1. Go to the [Feishu Open Platform](https://open.feishu.cn/app) and create a custom app
2. Copy the App ID and App Secret from the Credentials section
3. Grant the required permissions in the Feishu console
4. Configure event subscriptions to receive messages
5. Add the bot to groups or enable direct messages

### Configuration

```json
{
  "channels": {
    "feishu": {
      "app_id": "cli_xxxxxxxxxxxx",
      "app_secret": "your-app-secret",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

Responses render as V2 interactive cards that update in place as the agent streams.

## Discord

**Required field**: `bot_token`

### Setup

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a new application and go to the **Bot** section to generate a token
3. Enable Privileged Gateway Intents:
   - **Message Content Intent**: ON
   - **Server Members Intent**: optional, recommended
4. Under **OAuth2 > URL Generator**, select scope `bot` and permissions `Send Messages`, `Read Message History`, `Embed Links`
5. Open the generated invite URL to add the bot to your server

### Configuration

```json
{
  "channels": {
    "discord": {
      "bot_token": "your-discord-bot-token",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

The bot only responds when **@mentioned** in a channel. Each channel where the bot is mentioned becomes its own VibeAround session.

## Slack

**Required fields**: `bot_token`, `app_token`

### Setup

1. Create a Slack app at <https://api.slack.com/apps>
2. Enable **Socket Mode** and generate an App-Level Token (`xapp-`)
3. Under **OAuth & Permissions**, add bot scopes: `chat:write`, `im:history`, `im:read`, `im:write`, `channels:history`, `app_mentions:read`, `commands`
4. Install the app to your workspace and copy the Bot User OAuth Token (`xoxb-`)
5. Under **Slash Commands**, register `/va` (and optionally `/vibearound`) with the request URL pointing to your Slack app — note that Slack intercepts `/`, so the prefix is different from other IMs

### Configuration

```json
{
  "channels": {
    "slack": {
      "bot_token": "xoxb-...",
      "app_token": "xapp-...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

Use `/va switch claude` instead of `/switch claude`, etc.

## WeChat (OpenClaw Bridge)

**Required fields**: none (auth via QR code at runtime)

### Setup

1. Start VibeAround
2. The plugin shows a QR code in the terminal or desktop app
3. Scan with the WeChat mobile app

### Configuration

```json
{
  "channels": {
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

Responses are sent as plain text — no streaming edits. Send-only.

## DingTalk

**Required fields**: `app_key`, `app_secret`

### Setup

1. Create a DingTalk app at the [DingTalk Open Platform](https://open.dingtalk.com/)
2. Enable **Stream Mode** under the app settings
3. Copy the AppKey and AppSecret
4. Grant permissions for message events in the app permission list

### Configuration

```json
{
  "channels": {
    "dingtalk": {
      "app_key": "your-app-key",
      "app_secret": "your-app-secret",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

## WeCom (企业微信)

**Required fields**: `bot_id`, `bot_secret`

### Setup

1. Create a custom app or bot in the WeCom admin console
2. Copy the Bot ID and Secret — the exact fields depend on which WeCom bot transport you use
3. Configure a callback URL if your deployment requires it

### Configuration

```json
{
  "channels": {
    "wecom": {
      "bot_id": "your-bot-id",
      "bot_secret": "your-bot-secret",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

## QQ Bot

**Required fields**: `app_id`, `app_token`

### Setup

1. Create a bot at the [QQ Open Platform](https://q.qq.com/)
2. Copy the App ID and App Token
3. Add the bot to the desired guild and channels

### Configuration

```json
{
  "channels": {
    "qqbot": {
      "app_id": "your-app-id",
      "app_token": "your-app-token",
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

Send-only within QQ guild channels.

## WhatsApp

> **Status: NOT FUNCTIONAL.** Baileys v7 has an upstream bug preventing device linking. See [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422).

**Required fields**: none (auth via pairing code at runtime)

```json
{
  "channels": {
    "whatsapp": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

## Slack

**Required field**: `bot_token`

### Setup

1. Go to the [Slack API](https://api.slack.com/apps) and create a new app
2. Under **OAuth & Permissions**, add the required bot scopes: `chat:write`, `app_mentions:read`, `channels:history`, `groups:history`, `im:history`
3. Install the app to your workspace and copy the Bot User OAuth Token

### Configuration

```json
{
  "channels": {
    "slack": {
      "bot_token": "xoxb-your-slack-bot-token",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### Behavior

- The bot responds to messages sent with the `/va` command prefix
- Agent responses stream via Slack Block Kit formatting
- Supports streaming edits, thinking display, and tool-use display

## DingTalk

**Required fields**: `app_key`, `app_secret`

### Setup

1. Go to the [DingTalk Open Platform](https://open-dev.dingtalk.com/) and create a robot application
2. Under **Credentials**, copy the App Key and App Secret
3. Configure the robot's message receiving settings

### Configuration

```json
{
  "channels": {
    "dingtalk": {
      "app_key": "your-app-key",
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

- Messages are received via DingTalk event callbacks
- Responses are streamed as markdown-formatted messages
- Supports image input (users can send images and image+text prompts)
- Supports streaming edits via markdown block updates

## WeCom (企业微信)

**Required fields**: `corp_id`, `agent_id`, `secret`

### Setup

1. Go to the [WeCom admin console](https://work.weixin.qq.com/) and create a self-built application
2. Under the application's settings, copy the Corp ID, Agent ID, and Secret
3. Configure the application's receiving API

### Configuration

```json
{
  "channels": {
    "wecom": {
      "corp_id": "your-corp-id",
      "agent_id": "your-agent-id",
      "secret": "your-secret",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### Behavior

- Messages are received via WeCom event callbacks
- Responses are streamed as markdown-formatted messages
- Supports streaming edits

## QQ Bot

**Required fields**: `app_id`, `token`, `app_secret`

### Setup

1. Go to the [QQ Bot Open Platform](https://q.qq.com/) and create a bot
2. Copy the App ID, Token, and App Secret from the bot's credentials page

### Configuration

```json
{
  "channels": {
    "qqbot": {
      "app_id": "your-app-id",
      "token": "your-token",
      "app_secret": "your-app-secret",
      "verbose": {
        "show_thinking": false,
        "show_tool_use": false
      }
    }
  }
}
```

### Behavior

- Messages are sent as plain text
- No streaming edits (messages are sent as complete responses)

## WebSocket (built-in)

The `ws` channel is the built-in WebSocket channel used by Web Chat in the web dashboard. It is part of the Rust runtime, not a plugin, but its verbose settings can be configured:

```json
{
  "channels": {
    "ws": {
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

## Commands and control flow

Channels participate in the same session model as Web Chat. This means:

- The first message uses the configured default agent unless the session already chose another one
- Channel-side adapters expose VibeAround system commands (`/help`, `/new`, `/switch`, `/handover`, `/pickup`, `/profile`, `/close`, `/agent`, `/pair`). In Slack, use `/va` or `/vibearound` as the prefix.
- System commands are dispatched to the runtime, never to the agent
- `/agent <command>` forwards agent-native slash commands to the underlying agent

## Troubleshooting checklist

If a channel does not work as expected:

1. Is the channel configured in `~/.vibearound/settings.json`?
2. Are the required credentials present and valid?
3. Does `~/.vibearound/plugins/<channel>/dist/main.js` exist (or the bundled equivalent under `src/plugins/`)?
4. Is this a channel startup problem or a session-level routing problem?
5. For Discord: is Message Content Intent enabled?
6. For Feishu: are event subscriptions configured and reachable?
7. For Slack: is Socket Mode enabled and the App Token the `xapp-` one (not the Bot Token)?
8. For DingTalk: is Stream Mode enabled on the app?

## Related pages

- [Channel Plugins](Channel-Plugins)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)
