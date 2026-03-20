# Channel Configuration

VibeAround supports two IM channels: **Telegram** and **Feishu (Lark)**. Both are optional — configure whichever you need in `~/.vibearound/settings.json`.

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

### 3. Set Up Webhook (Event Subscription)

Feishu uses **webhooks** — Feishu pushes events to your server. This means you need a **public URL** (via tunnel).

1. Start VibeAround first to get your tunnel URL
2. In the Feishu Open Platform console, go to **Event Subscriptions** (事件订阅)
3. Set the **Request URL** to:
   ```
   https://YOUR_TUNNEL_URL/api/im/feishu/event
   ```
4. Feishu will send a `url_verification` challenge — VibeAround handles this automatically
5. Subscribe to events: `im.message.receive_v1` (receive messages) and `card.action.trigger` (card interaction callback)

### 4. Set Up Card Callback (Interactive Cards)

To enable interactive card buttons (e.g. the `/start` agent picker):

1. In the Feishu console, go to **Card Callback** (消息卡片请求网址)
2. Set the callback URL to:
   ```
   https://YOUR_TUNNEL_URL/api/im/feishu/card_callback
   ```
3. Feishu will send a `url_verification` challenge here too — handled automatically

### 5. Required Permissions

In the Feishu app console, add the required permissions. You can import them in bulk via JSON:

```json
{"scopes": {"tenant": ["aily:file:read","aily:file:write","application:application.app_message_stats.overview:readonly","application:application:self_manage","application:bot.menu:write","cardkit:card:write","contact:user.employee_id:readonly","corehr:file:download","event:ip_list","im:chat.access_event.bot_p2p_chat:read","im:chat.members:bot_access","im:message","im:message.group_at_msg:readonly","im:message.p2p_msg:readonly","im:message:readonly","im:message:send_as_bot","im:resource"],"user": ["aily:file:read","aily:file:write","im:chat.access_event.bot_p2p_chat:read"]}}
```

### 6. Optional: Verbose Output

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

### 7. Supported Message Types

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
- Feishu requires a tunnel (public URL) for webhooks; Telegram does not (it uses long polling).
