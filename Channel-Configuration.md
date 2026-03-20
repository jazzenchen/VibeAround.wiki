# Channel Configuration

VibeAround supports two IM channels: **Telegram** and **Feishu (Lark)**. Both are optional — configure whichever you need in `~/.vibearound/settings.json`.

---

## Required: Install Channel Plugins First

Before configuring channels, install the plugin repositories and place build outputs under:

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

Official plugin repositories:

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

---

## Telegram

### 1. Create a Bot

1. Open Telegram, search for [@BotFather](https://t.me/BotFather)
2. Send `/newbot`, follow the prompts to set a name and username
3. BotFather will return a bot token like `123456789:AAHxxxxxxx`

### 2. Configure `~/.vibearound/settings.json`

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### 3. How It Works

Telegram uses **long polling** — the bot actively polls Telegram servers for new messages. No webhook URL or public endpoint is needed for Telegram.

Once the app starts, it will call `getMe` to verify the token. If the API is unreachable (e.g. in regions where Telegram is blocked), set the `HTTPS_PROXY` environment variable.

### 4. Optional: Verbose Output

Control what the bot sends back to you:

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

- `show_thinking` — show agent reasoning/thinking blocks (default: `false`)
- `show_tool_use` — show tool call and result blocks (default: `false`)

### 5. Supported Message Types

- **Text messages** — sent to the agent as-is
- **Callback queries** — inline button clicks (e.g. from `/start` interactive card)
- Non-text messages (images, files, etc.) are currently ignored with a prompt to send text

---

## Feishu (Lark)

### 1. Create a Feishu App

1. Go to [Feishu Open Platform](https://open.feishu.cn/app)
2. Create a new custom app (企业自建应用)
3. Note the **App ID** and **App Secret** from the app credentials page

### 2. Configure `~/.vibearound/settings.json`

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

### 3. Runtime Mode

Feishu runs through the installed channel plugin process and connects to Feishu via the plugin's long-connection mode. It is no longer documented as a webhook setup flow in VibeAround wiki.

### 4. Required Permissions

In the Feishu app console, add the required permissions. You can import them in bulk via JSON:

```json
{"scopes": {"tenant": ["aily:file:read","aily:file:write","application:application.app_message_stats.overview:readonly","application:application:self_manage","application:bot.menu:write","cardkit:card:write","contact:user.employee_id:readonly","corehr:file:download","event:ip_list","im:chat.access_event.bot_p2p_chat:read","im:chat.members:bot_access","im:message","im:message.group_at_msg:readonly","im:message.p2p_msg:readonly","im:message:readonly","im:message:send_as_bot","im:resource"],"user": ["aily:file:read","aily:file:write","im:chat.access_event.bot_p2p_chat:read"]}}
```

### 5. Optional: Verbose Output

Same as Telegram:

```json
{
  "channels": {
    "feishu": {
      "app_id": "YOUR_FEISHU_APP_ID",
      "app_secret": "YOUR_FEISHU_APP_SECRET",
      "verbose": {
        "show_thinking": false,
        "show_tool_use": true
      }
    }
  }
}
```

### 6. Supported Message Types

- **Text messages** — sent to the agent
- **File messages** — file is downloaded and passed to the agent as an attachment
- **Image messages** — image is downloaded and passed to the agent as an attachment
- **Quoted replies** — if you reply to a file/image message with text, the attachment from the quoted message is also included

---

## Bot Commands

Both channels share the same command set:

| Command | Description |
|---------|-------------|
| `/start` | Show interactive agent picker card |
| `/help` | List all available commands |
| `/cli_claude` | Switch to Claude Code agent |
| `/cli_gemini` | Switch to Gemini CLI agent |
| `/cli_opencode` | Switch to OpenCode agent |
| `/cli_codex` | Switch to Codex agent |

The `default_agent` setting in `~/.vibearound/settings.json` controls which agent is used on first message (default: `claude`).

---

## Notes

- Both channels enforce **one task at a time** per chat — if the agent is busy, new messages get a "please wait" reply.
- VibeAround currently supports **1:1 conversations** (Feishu and Telegram).
- Channel startup requires corresponding plugin installation and successful plugin initialization.
