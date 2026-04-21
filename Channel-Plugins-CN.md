# 频道插件

频道插件将 VibeAround 连接到外部 IM 平台。每个插件都是独立的 Node.js 进程，通过 stdio 上的 JSON-RPC 与 Rust Runtime 通信。

## 架构

```
Rust Runtime
  |
  +-- 启动插件进程（node dist/main.js）
  |
  +-- stdio JSON-RPC <--> 插件进程
                          |
                          +-- @vibearound/plugin-channel-sdk
                          |    +-- connectToHost()
                          |    +-- BlockRenderer
                          |    +-- ACP session management
                          |
                          +-- 平台 SDK（grammy、discord.js 等）
```

Runtime 以子进程方式启动每个启用的插件，通过 `initialize` 握手传入其配置（来自 `settings.json` 的 `channels.<name>`），随后在 stdio 上交换 ACP 会话事件。

插件从以下位置发现：

1. `src/plugins/<name>/` — 随仓库分发的内置插件
2. `~/.vibearound/plugins/<name>/` — 用户安装的插件（引导安装或手动添加）

每个插件目录必须包含 `plugin.json` 清单和 `dist/main.js` 入口。

## Channel SDK

所有插件基于 **@vibearound/plugin-channel-sdk**（[npm](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) | [GitHub](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)）构建。

SDK 提供：

- **`connectToHost(info, handler)`** — 建立与 Runtime 的 stdio JSON-RPC 连接，完成 initialize/initialized 握手
- **`BlockRenderer`** — 管理流式输出的抽象基类：把 Agent 响应切分为文本、thinking、tool-use 块，回调你实现的 `sendBlock()` / `editBlock()`
- **`normalizeExtMethod(method)`** — 处理扩展通知（如 `channel/system_text`）的辅助函数
- **`redirectConsoleToStderr()`** — 将 `console.log` 重定向到 stderr，保持 stdout 的 JSON-RPC 通道干净
- 重导出 ACP SDK 类型：`Agent`、`Client`、`ContentBlock`、`SessionNotification` 等

安装：

```bash
npm install @vibearound/plugin-channel-sdk
```

## 基于 block 的渲染

所有频道插件都采用基于 block 的渲染。连续的同类型内容（thinking、tool-use、text）聚合为一个 block。类型切换后，当前 block 被封存（不再编辑），开启新消息。

所有 `flushBlock` 调用通过 promise 链（`sendChain`）串行化，保证消息有序。每个插件有独立 chain。

## 斜杠命令支持

插件支持 VibeAround 系统命令集（`/help`、`/new`、`/switch`、`/handover`、`/pickup`、`/profile`、`/close`、`/agent`、`/pair`）。Agent 原生命令列表来自 `available_commands_update` 缓存，存于 ACPPod，插件可通过 `ext_method("channel/list_agent_commands")` 查询。Agent 原生命令通过 `/agent <command>` 透传。

## 频道状态

| 插件 | 包名 | 平台 SDK | 认证方式 | 消息编辑 | 状态 | GitHub |
|---|---|---|---|---|---|---|
| Telegram | `@vibearound/plugin-telegram` | grammy | Bot Token | 支持（流式编辑） | 可用 | [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram) |
| 飞书 / Lark | `@vibearound/plugin-feishu` | @larksuiteoapi/node-sdk | App ID + App Secret | 支持（V2 卡片更新） | 可用 | [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu) |
| Discord | `@vibearound/plugin-discord` | discord.js | Bot Token | 支持（流式编辑） | 可用 | [vibearound-plugin-discord](https://github.com/jazzenchen/vibearound-plugin-discord) |
| Slack | `@vibearound/plugin-slack` | @slack/bolt | Bot + App Token | 支持（流式编辑） | 可用 | [vibearound-plugin-slack](https://github.com/jazzenchen/vibearound-plugin-slack) |
| 微信 | `@vibearound/plugin-weixin-openclaw-bridge` | OpenClaw bridge | 二维码登录 | 不支持（仅发送） | 可用 | [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge) |
| 钉钉 | `@vibearound/plugin-dingtalk` | dingtalk-stream | AppKey + AppSecret | 支持（流式编辑） | 可用 | [vibearound-plugin-dingtalk](https://github.com/jazzenchen/vibearound-plugin-dingtalk) |
| 企业微信 | `@vibearound/plugin-wecom` | wechatferry / httpbot | Bot ID + Secret | 支持（流式编辑） | 可用 | [vibearound-plugin-wecom](https://github.com/jazzenchen/vibearound-plugin-wecom) |
| QQ 频道 | `@vibearound/plugin-qqbot` | qq-bot-sdk | App ID + Token | 不支持（仅发送） | 可用 | [vibearound-plugin-qqbot](https://github.com/jazzenchen/vibearound-plugin-qqbot) |
| WhatsApp | `@vibearound/plugin-whatsapp` | baileys | Pairing code | 不支持 | 上游阻塞 | [vibearound-plugin-whatsapp](https://github.com/jazzenchen/vibearound-plugin-whatsapp) |

## 各插件详情

### Telegram

- **平台 SDK**：[grammy](https://grammy.dev/)，搭配 `@grammyjs/auto-retry` 与 `@grammyjs/stream`
- **认证**：BotFather 颁发的 Bot Token
- **能力**：流式消息编辑、thinking 展示、tool-use 展示
- **渲染**：每个 block 通过 `sendMessage` + `editMessageText`，Agent 对话过程中保持 typing 指示器

### 飞书 / Lark

- **平台 SDK**：[@larksuiteoapi/node-sdk](https://github.com/larksuite/oapi-sdk-nodejs)
- **认证**：飞书开放平台颁发的 App ID 和 App Secret
- **能力**：V2 交互卡片、流式输出靠卡片更新、thinking 与 tool-use 展示
- **渲染**：每个 block 渲染为一张 V2 卡片，block 流式到来时卡片原地更新

### Discord

- **平台 SDK**：[discord.js](https://discord.js.org/) v14
- **认证**：Discord Developer Portal 的 Bot Token
- **能力**：流式消息编辑、thinking 展示、tool-use 展示
- **交互模型**：仅在频道中 @ 提及时响应（不响应所有消息）
- **必须开启的 Intent**：`Guilds`、`GuildMessages`、`MessageContent`

### Slack

- **平台 SDK**：[@slack/bolt](https://slack.dev/bolt-js/) + Socket Mode
- **认证**：Slack 应用后台的 Bot Token（`xoxb-`）+ App Token（`xapp-`）
- **能力**：流式消息编辑、thinking 与 tool-use 展示
- **斜杠命令前缀**：Slack 会拦截 `/`，因此 VibeAround 暴露 `/va` 与 `/vibearound`（如 `/va switch claude`）

### 微信（OpenClaw Bridge）

- **平台 SDK**：OpenClaw 桥（自定义协议）
- **认证**：微信 App 扫描二维码
- **能力**：仅发送（不支持消息编辑）
- **渲染**：每个 block 作为独立文本消息发送；派发 Prompt 前先调用 `startTyping()`

### 钉钉

- **平台 SDK**：`dingtalk-stream`
- **认证**：钉钉开放平台颁发的 AppKey + AppSecret（应用需开启 Stream 模式）
- **能力**：通过钉钉卡片更新实现流式编辑

### 企业微信

- **平台 SDK**：wechatferry / httpbot
- **认证**：Bot ID + Secret
- **能力**：兼容传输支持流式编辑，极简传输回退为每 block 一条消息

### QQ 频道

- **平台 SDK**：`qq-bot-sdk`
- **认证**：QQ 开放平台的 App ID + App Token
- **能力**：QQ 频道子频道内仅发送

### Slack

- **平台 SDK**：[@slack/bolt](https://slack.dev/bolt-js/)
- **认证**：Slack API 仪表盘的 Bot User OAuth Token
- **能力**：通过 Block Kit 实现流式编辑、思考过程展示、工具使用展示
- **交互模式**：机器人响应以 `/va` 前缀发送的消息
- **渲染**：基于区块，使用 Block Kit 格式化结构化输出

### 钉钉

- **平台 SDK**：dingtalk-stream
- **认证**：钉钉开放平台的 App Key 和 App Secret
- **能力**：markdown 流式编辑、思考过程展示、工具使用展示、图片输入
- **渲染**：每个输出区块渲染为实时更新的 markdown 消息
- **图片支持**：用户可发送图片和图文混合（richText）消息；base64 消息 ID 已做文件系统安全处理

### 企业微信

- **平台 SDK**：WeCom API
- **认证**：企业微信管理后台的企业 ID、Agent ID 和 Secret
- **能力**：markdown 流式编辑、思考过程展示、工具使用展示
- **渲染**：每个输出区块以 markdown 格式流式消息发送

### QQ Bot

- **平台 SDK**：QQ Bot SDK
- **认证**：QQ 开放平台的 App ID、Token 和 App Secret
- **能力**：纯文本（不支持流式编辑）
- **渲染**：每个输出区块作为独立的纯文本消息发送

### WhatsApp

- **平台 SDK**：[Baileys](https://github.com/WhiskeySockets/Baileys) v7
- **认证**：Pairing code
- **状态**：不可用。Baileys v7 存在上游 Bug，设备配对无法完成，详见 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。插件代码已就绪，等待上游修复。

## 开发自己的插件

### 1. 创建项目

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm install @vibearound/plugin-channel-sdk
npm install typescript @types/node --save-dev
```

### 2. 实现插件

创建 `src/main.ts`：

```ts
import {
  connectToHost,
  BlockRenderer,
  normalizeExtMethod,
  redirectConsoleToStderr,
  type Agent,
  type SessionNotification,
} from "@vibearound/plugin-channel-sdk";

redirectConsoleToStderr();

// 1. 为你的平台扩展 BlockRenderer
class MyRenderer extends BlockRenderer<string> {
  protected async sendBlock(
    channelId: string,
    kind: string,
    content: string,
  ): Promise<string> {
    const msg = await myPlatformSend(channelId, content);
    return msg.id;
  }

  protected async editBlock(
    channelId: string,
    ref: string,
    kind: string,
    content: string,
    sealed: boolean,
  ): Promise<void> {
    await myPlatformEdit(ref, content);
  }
}

// 2. 连接到 VibeAround Runtime
let agent!: Agent;
const renderer = new MyRenderer();

const { meta, conn } = await connectToHost(
  { name: "vibearound-my-plugin", version: "0.1.0" },
  (a) => {
    agent = a;
    return {
      sessionUpdate: async (n: SessionNotification) =>
        renderer.onSessionUpdate(n),
      requestPermission: async (p) => ({
        outcome: {
          outcome: "selected",
          optionId: p.options![0].optionId,
        },
      }),
      extNotification: async (method: string, params: any) => {
        switch (normalizeExtMethod(method)) {
          case "channel/system_text":
            await myPlatformSend(
              params.channelId as string,
              params.text as string,
            );
            break;
        }
      },
    };
  },
);

// 3. 读取 settings.json 传入的配置
const botToken = meta.config.bot_token as string;

// 4. 启动平台 Bot，将消息转发给 Agent
// myBot.on("message", (msg) => {
//   agent.prompt({ channelId: msg.chatId, text: msg.text });
// });

await conn.closed;
```

### 3. 构建与部署

```bash
npx tsc
# 将 dist/ 复制到 ~/.vibearound/plugins/<your-plugin-name>/
```

然后在 `settings.json` 中注册频道：

```json
{
  "channels": {
    "your-plugin-name": {
      "bot_token": "your-token-here",
      "verbose": {
        "show_thinking": true,
        "show_tool_use": true
      }
    }
  }
}
```

### 关键概念

- **channelId**：标识平台上的对话上下文（例如 Telegram 的 chat ID、Discord 的 channel ID）。Runtime 用它把消息路由到正确的 ACP 会话。
- **BlockRenderer**：处理流式 Agent 输出的复杂度，只需实现 `sendBlock()` 与 `editBlock()`。
- **Verbose 配置**：`show_thinking` 与 `show_tool_use` 控制是否把 thinking 与 tool-use 块投递给用户。
- **system_text**：扩展通知 `channel/system_text` 是 VibeAround 请求插件发送独立状态消息（如 "已切换到 Claude"）的方式，与 Agent 输出无关。

## 相关页面

- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [架构说明](Architecture-CN)
