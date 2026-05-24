# 频道配置

频道配置位于 `~/.vibearound/settings.json` 的 `channels` 下。

## 通用结构

```json
{
  "channels": {
    "telegram": {
      "bot_token": "TOKEN",
      "verbose": {
        "show_thinking": false,
        "show_tool_use": false
      }
    }
  }
}
```

`verbose` 是可选项。

| 字段 | 默认 | 含义 |
|---|---|---|
| `show_thinking` | `false` | 当 Agent 暴露 thinking block 时显示 |
| `show_tool_use` | `false` | 在频道输出中显示 tool-use block |

## Telegram

```json
{
  "channels": {
    "telegram": {
      "bot_token": "123456:abc"
    }
  }
}
```

通过 BotFather 创建 bot，并填入 token。

## 飞书 / Lark

```json
{
  "channels": {
    "feishu": {
      "app_id": "cli_xxx",
      "app_secret": "secret"
    }
  }
}
```

在飞书/Lark 开发者后台创建应用，开启 bot 消息能力并授权。

## Discord

```json
{
  "channels": {
    "discord": {
      "bot_token": "token"
    }
  }
}
```

如果 bot 需要读取普通频道文本，打开 Message Content Intent。

## Slack

```json
{
  "channels": {
    "slack": {
      "bot_token": "xoxb-...",
      "app_token": "xapp-..."
    }
  }
}
```

开启 Socket Mode。Slack 命令使用 `/va` 前缀。

## 微信

```json
{
  "channels": {
    "weixin-openclaw-bridge": {}
  }
}
```

登录在运行时通过二维码完成。

## 钉钉

```json
{
  "channels": {
    "dingtalk": {
      "app_key": "key",
      "app_secret": "secret"
    }
  }
}
```

使用钉钉 Stream Mode。

## 企业微信

```json
{
  "channels": {
    "wecom": {
      "bot_id": "id",
      "bot_secret": "secret"
    }
  }
}
```

## QQ Bot

```json
{
  "channels": {
    "qqbot": {
      "app_id": "id",
      "app_token": "token"
    }
  }
}
```

## 建议

- 不要把频道密钥提交到 git。
- 手动改 settings 后重启服务。
- 优先使用桌面 Settings，避免漏填字段。
