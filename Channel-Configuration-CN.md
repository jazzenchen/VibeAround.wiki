# Channel 配置指南

Channel 插件在 `~/.vibearound/settings.json` 的 `channels` 部分中配置。`channels` 下的每个键对应一个插件名称，其值在初始化时直接传递给该插件。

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

所有 Channel 都支持可选的 `verbose` 配置：

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `show_thinking` | boolean | `false` | 在 Channel 输出中显示 Agent 思考区块 |
| `show_tool_use` | boolean | `false` | 在 Channel 输出中显示工具使用区块 |

## Channel 是如何加载的

对于每个已启用的 Channel，运行时期望在以下路径找到构建好的插件入口：

- `~/.vibearound/plugins/<channel>/dist/main.js`

示例：

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`
- `~/.vibearound/plugins/discord/dist/main.js`
- `~/.vibearound/plugins/slack/dist/main.js`
- `~/.vibearound/plugins/dingtalk/dist/main.js`
- `~/.vibearound/plugins/wecom/dist/main.js`
- `~/.vibearound/plugins/qqbot/dist/main.js`
- `~/.vibearound/plugins/weixin-openclaw-bridge/dist/main.js`

Channel 在其配置存在于 `channels` 下且凭据有效时即被启用。没有单独的 `enabled` 标志。

## Telegram

**必填字段**：`bot_token`

### 配置

1. 在 Telegram 中打开 [@BotFather](https://t.me/botfather)
2. 发送 `/newbot` 并按提示创建机器人
3. 复制 bot token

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

### 行为

- 任何向机器人发消息的用户都会启动一个 VibeAround 会话
- Agent 响应以流式编辑方式返回（消息实时更新）
- 支持流式编辑、思考过程展示和工具使用展示

## 飞书 / Lark

**必填字段**：`app_id`、`app_secret`

### 配置

1. 在[飞书开放平台](https://open.feishu.cn/app)创建企业自建应用
2. 在"凭证与基础信息"中复制 App ID 和 App Secret
3. 在飞书控制台中授予所需权限
4. 配置事件订阅以接收消息
5. 将机器人添加到群组或启用单聊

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

### 行为

- 通过飞书事件订阅接收消息
- 响应以交互式卡片消息实时更新
- 支持通过卡片更新实现流式编辑

## Discord

**必填字段**：`bot_token`

### 配置

1. 前往 [Discord Developer Portal](https://discord.com/developers/applications)
2. 点击 **New Application** 并命名
3. 在 **Bot** 部分点击 **Reset Token** 生成 bot token
4. **启用特权网关意图**：开启 **Message Content Intent** 和 **Server Members Intent**
5. 前往 **OAuth2** > **URL Generator**，选择 `bot` 范围
6. 选择权限：`Send Messages`、`Read Message History`、`Embed Links`
7. 复制生成的邀请 URL 在浏览器中打开，将机器人添加到服务器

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

### 行为

- 机器人仅在频道中被 **@提及** 时才回复——不会回复所有消息
- 每个提及机器人的 Discord 频道成为一个 VibeAround 会话
- Agent 响应以流式编辑方式返回

## Slack

**必填字段**：`bot_token`

### 配置

1. 前往 [Slack API](https://api.slack.com/apps) 创建新应用
2. 在 **OAuth & Permissions** 中添加所需 bot 范围：`chat:write`、`app_mentions:read`、`channels:history`、`groups:history`、`im:history`
3. 将应用安装到工作区并复制 Bot User OAuth Token

```json
{
  "channels": {
    "slack": {
      "bot_token": "xoxb-your-slack-bot-token",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

### 行为

- 机器人响应以 `/va` 命令前缀发送的消息
- Agent 响应通过 Slack Block Kit 格式化流式输出
- 支持流式编辑、思考过程展示和工具使用展示

## 钉钉

**必填字段**：`app_key`、`app_secret`

### 配置

1. 前往[钉钉开放平台](https://open-dev.dingtalk.com/)创建机器人应用
2. 在"凭证与基础信息"中复制 App Key 和 App Secret
3. 配置机器人的消息接收设置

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

### 行为

- 通过钉钉事件回调接收消息
- 响应以 markdown 格式流式输出
- 支持图片输入（用户可发送图片和图文混合消息）
- 支持通过 markdown 区块更新实现流式编辑

## 企业微信

**必填字段**：`corp_id`、`agent_id`、`secret`

### 配置

1. 前往[企业微信管理后台](https://work.weixin.qq.com/)创建自建应用
2. 在应用设置中复制企业 ID、Agent ID 和 Secret
3. 配置应用的接收 API

```json
{
  "channels": {
    "wecom": {
      "corp_id": "your-corp-id",
      "agent_id": "your-agent-id",
      "secret": "your-secret",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    }
  }
}
```

### 行为

- 通过企业微信事件回调接收消息
- 响应以 markdown 格式流式输出
- 支持流式编辑

## QQ Bot

**必填字段**：`app_id`、`token`、`app_secret`

### 配置

1. 前往 [QQ 开放平台](https://q.qq.com/)创建机器人
2. 从机器人凭证页面复制 App ID、Token 和 App Secret

```json
{
  "channels": {
    "qqbot": {
      "app_id": "your-app-id",
      "token": "your-token",
      "app_secret": "your-app-secret",
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

### 行为

- 消息以纯文本发送
- 不支持流式编辑（消息作为完整响应发送）

## 微信（OpenClaw 桥接）

**必填字段**：无（运行时通过二维码认证）

### 配置

1. 启动 VibeAround
2. 插件在终端中显示二维码
3. 用微信手机端扫描二维码授权

```json
{
  "channels": {
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  }
}
```

### 行为

- 消息以纯文本发送（不支持流式编辑或消息编辑）
- 仅发送模式：插件发送响应但无法编辑已发送的消息

## WhatsApp

> **状态：不可用。** Baileys v7 存在上游 bug，设备关联无法完成。详见 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。插件代码已就绪，上游问题修复后即可正常工作。

**必填字段**：无（运行时通过配对码认证）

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

`ws` Channel 是 Web 仪表盘使用的内置 WebSocket Channel。它不是插件——而是 Rust 运行时的一部分。但其 verbose 设置可以配置：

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

Channel 与 Web 聊天共享同一套 session 模型。这意味着：

- 首条消息使用配置的默认 Agent，除非该 session 已切换到其他 Agent
- Channel 特定的命令适配器暴露 `/help` 和系统命令（`/new`、`/switch`、`/close`）
- 即使用户在聊天界面触发命令，session 级命令语义仍由中心层统一定义

## 排查清单

如果某个 Channel 工作不符合预期，检查：

1. `~/.vibearound/settings.json` 中是否已配置该 Channel？
2. 所需凭据是否存在且有效？
3. `~/.vibearound/plugins/<channel>/dist/main.js` 是否存在？
4. 这是 Channel 启动问题，还是 session 层路由问题？
5. Discord：Developer Portal 中是否已启用 Message Content Intent？
6. 飞书：是否已配置事件订阅？

## 相关页面

- [Channel 插件](Channel-Plugins-CN)
- [配置模型](Configuration-Model-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
