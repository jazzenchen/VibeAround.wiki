# Channel 配置指南

VibeAround 支持两个 IM 渠道：**Telegram** 和 **飞书 (Lark)**。两者都是可选的，按需在 `~/.vibearound/settings.json` 中配置。

---

## 必需前置：先安装 Channel 插件

在配置渠道前，请先安装插件仓库并确保构建产物位于：

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

官方插件仓库：

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

---

## Telegram

### 1. 创建 Bot

1. 打开 Telegram，搜索 [@BotFather](https://t.me/BotFather)
2. 发送 `/newbot`，按提示设置名称和用户名
3. BotFather 会返回一个 bot token，格式如 `123456789:AAHxxxxxxx`

### 2. 配置 `~/.vibearound/settings.json`

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### 3. 工作原理

Telegram 使用 **长轮询 (long polling)** 模式——bot 主动向 Telegram 服务器拉取新消息，不需要 webhook URL 或公网地址。

启动后会调用 `getMe` 验证 token。如果 Telegram API 不可达（比如网络受限地区），设置 `HTTPS_PROXY` 环境变量。

### 4. 可选：输出详细度

控制 bot 回复中包含哪些内容：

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

- `show_thinking` — 显示 agent 的思考/推理过程（默认 `false`）
- `show_tool_use` — 显示工具调用和结果（默认 `false`）

### 5. 支持的消息类型

- **文本消息** — 直接发送给 agent
- **回调查询** — 内联按钮点击（如 `/start` 交互卡片）
- 非文本消息（图片、文件等）暂不支持，会提示发送文本

---

## 飞书 (Lark)

### 1. 创建飞书应用

1. 前往 [飞书开放平台](https://open.feishu.cn/app)
2. 创建一个企业自建应用
3. 在凭证页面记下 **App ID** 和 **App Secret**

### 2. 配置 `~/.vibearound/settings.json`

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

### 3. 运行方式

飞书通过已安装的 Channel 插件进程接入，插件以长连接模式与飞书通信。当前 VibeAround Wiki 不再使用 webhook 配置流程描述飞书接入。

### 4. 所需权限

在飞书应用控制台的权限管理中添加以下权限，可以直接通过「批量开通」导入 JSON：

```json
{"scopes": {"tenant": ["aily:file:read","aily:file:write","application:application.app_message_stats.overview:readonly","application:application:self_manage","application:bot.menu:write","cardkit:card:write","contact:user.employee_id:readonly","corehr:file:download","event:ip_list","im:chat.access_event.bot_p2p_chat:read","im:chat.members:bot_access","im:message","im:message.group_at_msg:readonly","im:message.p2p_msg:readonly","im:message:readonly","im:message:send_as_bot","im:resource"],"user": ["aily:file:read","aily:file:write","im:chat.access_event.bot_p2p_chat:read"]}}
```

### 5. 可选：输出详细度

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

### 6. 支持的消息类型

- **文本消息** — 发送给 agent
- **文件消息** — 文件会被下载并作为附件传给 agent
- **图片消息** — 图片会被下载并作为附件传给 agent
- **引用回复** — 如果你回复一条文件/图片消息并附带文字，被引用消息的附件也会一并传递

---

## Bot 命令

两个渠道共享相同的命令集：

| 命令 | 说明 |
|------|------|
| `/start` | 显示交互式 agent 选择卡片 |
| `/help` | 列出所有可用命令 |
| `/cli_claude` | 切换到 Claude Code |
| `/cli_gemini` | 切换到 Gemini CLI |
| `/cli_opencode` | 切换到 OpenCode |
| `/cli_codex` | 切换到 Codex |

`~/.vibearound/settings.json` 中的 `default_agent` 控制首次消息使用的 agent（默认 `claude`）。

---

## 注意事项

- 两个渠道都是**单任务模式**——agent 忙碌时新消息会收到"请等待"回复
- 当前支持 **1:1 对话**（飞书、Telegram）
- 渠道启动依赖对应插件已正确安装并初始化成功
