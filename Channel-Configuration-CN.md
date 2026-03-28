# Channel 配置指南

VibeAround 通过插件支持聊天类 channel 接入。目前文档中列出的官方 channels 有：

- Telegram
- 飞书（Lark）
- 微信（OpenClaw 桥接）

## 运行时模型

Channel 是由运行时统一管理的 transport surface，而不是各自独立保存 session 真相的产品。

这意味着：

- channel 负责把消息带入系统
- session 层负责对话状态和 active-agent 语义
- channel 层负责把结果渲染回用户入口

也正因为如此，IM channels 和 web chat 虽然 transport 不同，但可以共享同一套 session 模型。

## Channel 是如何加载的

Channel 插件是独立的运行时组件。

对于每个启用的 channel，运行时都期望在以下路径找到构建后的入口：

- `~/.vibearound/plugins/<channel>/dist/main.js`

示例：

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`
- `~/.vibearound/plugins/weixin-openclaw-bridge/dist/main.js`

官方插件仓库：

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)
- [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge)

## 配置前提

一个 channel 想要成功启动，运行时通常至少需要：

- 配置中该 channel 处于启用状态
- 该 channel 所需的凭据已填写
- 对应的 plugin runtime 已放到预期目录

只要其中任意一项缺失，即使配置看起来存在，channel 也可能仍然不可用。

## Telegram

### 创建 bot

1. 打开 Telegram
2. 与 [@BotFather](https://t.me/BotFather) 对话
3. 创建 bot 并拿到 bot token

### 配置凭据

在 `~/.vibearound/settings.json` 中加入 Telegram 配置：

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### 说明

- Telegram 一般通过轮询式插件行为接入
- 如果所在地区访问 Telegram 受限，需要按实际网络环境配置代理

## 飞书（Lark）

### 创建应用

1. 在 [飞书开放平台](https://open.feishu.cn/app) 创建企业自建应用
2. 获取应用凭据
3. 在飞书控制台授予所需权限

### 配置凭据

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

### 说明

- 飞书通过已安装的 channel plugin runtime 接入
- 具体传输细节属于插件实现，可以独立于 host wiki 演进

## 微信（OpenClaw 桥接）

### 配置

微信 channel 使用 OpenClaw 桥接协议。认证通过运行时二维码扫码完成，无需预先配置静态凭据。

1. 启动 VibeAround
2. 在桌面应用或 web dashboard 中使用二维码登录流程授权 bot

### 配置文件

在 `~/.vibearound/settings.json` 中加入微信配置：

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

`bot_token` 和 `account_id` 在二维码登录成功后自动填充。

### 说明

- 通过 `ilink/bot/getupdates` 长轮询接收消息
- 支持输入指示器（`startTyping` / `stopTyping`）
- 基于 block 的渲染：每个变体 block 作为独立消息发送
- 二维码登录能力在插件的 `plugin.json` 中声明，在 onboarding 中展示

## 可选 verbose 配置

Channel 插件可能支持额外的 verbose 输出选项。

例如：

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

具体支持哪些 key，以对应 channel plugin 的实现为准。

## 命令与控制流

Channels 与 web chat 共享同一套 session 模型。

这意味着：

- 首条消息默认使用配置中的 default agent，除非该 session 已切换到其他 agent
- 某些 channel 可能提供 agent switch、help 等命令适配方式
- 即使用户是在聊天入口里触发命令，session 级命令语义仍由中心层统一定义

## 排查清单

如果某个 channel 工作不符合预期，建议优先检查：

- `~/.vibearound/settings.json` 中是否已启用该 channel？
- 所需凭据是否存在且有效？
- `~/.vibearound/plugins/<channel>/dist/main.js` 是否存在？
- 这是 channel 启动问题，还是 session 层路由问题？
- 如果看起来像 agent switch 异常，问题是默认 agent，还是当前 session 的 active agent？

## 相关页面

- [安装与运行指南](Setup-Guide-CN)
- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting-CN)
