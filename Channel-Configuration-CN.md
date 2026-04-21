# 频道配置

频道插件在 `~/.vibearound/settings.json` 的 `channels` 段配置。`channels` 下的每个键对应一个插件名，其值会在初始化时直接传给该插件。

## 通用结构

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

每个频道都支持可选的 `verbose` 对象：

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `show_thinking` | boolean | `false` | 在频道输出中显示 Agent thinking 块 |
| `show_tool_use` | boolean | `false` | 在频道输出中显示 tool-use 块 |

## 插件加载方式

每个启用的频道，Runtime 期望找到插件入口：

- `src/plugins/<channel>/dist/main.js`（内置）
- `~/.vibearound/plugins/<channel>/dist/main.js`（用户安装）

只要 `channels` 下存在对应配置且凭证有效，频道即视为启用，不需要单独的 `enabled` 开关。

## Telegram

**必填字段**：`bot_token`

### 配置步骤

1. 在 Telegram 中打开 [@BotFather](https://t.me/botfather)
2. 发送 `/newbot` 并按提示创建 Bot
3. 复制 Bot Token

### 配置示例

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

## 飞书 / Lark

**必填字段**：`app_id`、`app_secret`

### 配置步骤

1. 在[飞书开放平台](https://open.feishu.cn/app)创建自建应用
2. 从凭证与基础信息页复制 App ID 和 App Secret
3. 在飞书控制台授予所需权限
4. 配置事件订阅以接收消息
5. 将应用添加到群组或启用私聊

### 配置示例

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

响应会以 V2 交互卡片呈现，随 Agent 流式输出原地更新。

## Discord

**必填字段**：`bot_token`

### 配置步骤

1. 访问 [Discord Developer Portal](https://discord.com/developers/applications)
2. 新建应用后在 **Bot** 页生成 Token
3. 打开 Privileged Gateway Intents：
   - **Message Content Intent**：开启
   - **Server Members Intent**：可选，推荐开启
4. 在 **OAuth2 > URL Generator** 中选择作用域 `bot` 和权限 `Send Messages`、`Read Message History`、`Embed Links`
5. 打开生成的邀请链接把 Bot 添加到服务器

### 配置示例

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

Bot 仅在被 **@ 提及** 时响应。被提及的每个 Discord 频道会成为独立的 VibeAround 会话。

## Slack

**必填字段**：`bot_token`、`app_token`

### 配置步骤

1. 在 <https://api.slack.com/apps> 创建 Slack 应用
2. 启用 **Socket Mode** 并生成 App-Level Token（`xapp-`）
3. 在 **OAuth & Permissions** 添加 Bot 权限：`chat:write`、`im:history`、`im:read`、`im:write`、`channels:history`、`app_mentions:read`、`commands`
4. 安装到工作区后复制 Bot User OAuth Token（`xoxb-`）
5. 在 **Slash Commands** 注册 `/va`（可选 `/vibearound`）— Slack 会拦截 `/`，所以前缀与其他 IM 不同

### 配置示例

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

使用 `/va switch claude` 代替 `/switch claude`，其余命令同理。

## 微信（OpenClaw Bridge）

**必填字段**：无（运行时通过二维码鉴权）

### 配置步骤

1. 启动 VibeAround
2. 插件在终端或桌面端显示二维码
3. 用微信 App 扫码

### 配置示例

```json
{
  "channels": {
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

以纯文本发送响应，不支持流式编辑，仅发送。

## 钉钉

**必填字段**：`app_key`、`app_secret`

### 配置步骤

1. 在[钉钉开放平台](https://open.dingtalk.com/)创建应用
2. 在应用设置中启用 **Stream 模式**
3. 复制 AppKey 与 AppSecret
4. 在应用权限列表中授予消息事件权限

### 配置示例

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

## 企业微信

**必填字段**：`bot_id`、`bot_secret`

### 配置步骤

1. 在企业微信管理后台创建自建应用或机器人
2. 按所用的企业微信 Bot 传输方式复制 Bot ID 与 Secret
3. 如部署需要，配置回调 URL

### 配置示例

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

## QQ 频道

**必填字段**：`app_id`、`app_token`

### 配置步骤

1. 在 [QQ 开放平台](https://q.qq.com/) 创建机器人
2. 复制 App ID 与 App Token
3. 把机器人加入目标频道

### 配置示例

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

在 QQ 频道的子频道内仅发送。

## WhatsApp

> **状态：不可用。** Baileys v7 存在上游 Bug，设备配对无法完成，详见 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。

**必填字段**：无（运行时通过配对码鉴权）

```json
{
  "channels": {
    "whatsapp": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

## WebSocket（内置）

`ws` 频道是 Web 控制台的 Web Chat 使用的内置 WebSocket 频道，属于 Rust Runtime 而非插件，但 verbose 可配置：

```json
{
  "channels": {
    "ws": {
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

## 命令与控制流

频道与 Web Chat 共用同一会话模型：

- 首条消息使用默认 Agent，除非会话已选择了其他 Agent
- 频道适配层暴露 VibeAround 系统命令（`/help`、`/new`、`/switch`、`/handover`、`/pickup`、`/profile`、`/close`、`/agent`、`/pair`）。Slack 中请使用 `/va` 或 `/vibearound` 前缀。
- 系统命令由 Runtime 处理，不会转发给 Agent
- `/agent <command>` 把 Agent 原生的斜杠命令原样透传给底层 Agent

## 排查清单

频道异常时可依次检查：

1. `~/.vibearound/settings.json` 中是否配置了该频道？
2. 必填凭证是否存在且有效？
3. `~/.vibearound/plugins/<channel>/dist/main.js`（或 `src/plugins/` 下的内置版本）是否存在？
4. 是频道启动问题，还是会话路由问题？
5. Discord：是否开启了 Message Content Intent？
6. 飞书：事件订阅是否已配置且可达？
7. Slack：Socket Mode 是否开启？App Token 是否是 `xapp-` 而非 Bot Token？
8. 钉钉：应用是否开启了 Stream 模式？

## 相关页面

- [频道插件](Channel-Plugins-CN)
- [配置模型](Configuration-Model-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
