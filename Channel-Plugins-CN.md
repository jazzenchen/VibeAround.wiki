# Channel 插件

Channel 插件将 VibeAround 连接到外部即时通讯平台。每个插件是一个独立的 Node.js 进程，通过 stdio 上的 JSON-RPC 与 Rust 运行时通信。

## 架构

```
Rust Runtime
  |
  +-- spawns plugin process (node dist/main.js)
  |
  +-- stdio JSON-RPC <--> Plugin Process
                          |
                          +-- @vibearound/plugin-channel-sdk
                          |    +-- connectToHost()
                          |    +-- BlockRenderer
                          |    +-- ACP session management
                          |
                          +-- Platform SDK (grammy, discord.js, etc.)
```

运行时将每个已启用的插件作为子进程启动，通过 `initialize` 握手传递其配置（来自 settings.json 中的 `channels.<name>`），然后通过 stdio 管道交换 ACP 会话事件。

插件目前位于 `~/.vibearound/plugins/<name>/dist/main.js`。路径在运行时中是硬编码的——目前尚无动态插件发现或安装机制。

## Plugin Channel SDK

所有插件均基于 **@vibearound/plugin-channel-sdk**（[npm](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) | [GitHub](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)）构建。

SDK 提供：

- **`connectToHost(info, handler)`** -- 与运行时建立 stdio JSON-RPC 连接，并执行 initialize/initialized 握手
- **`BlockRenderer`** -- 管理流式输出的抽象基类：将 Agent 响应拆分为文本、思考和工具使用区块，并调用你的 `sendBlock()` / `editBlock()` 方法
- **`normalizeExtMethod(method)`** -- 处理扩展通知（如 `channel/system_text`）的辅助函数
- **`redirectConsoleToStderr()`** -- 将 `console.log` 重定向到 stderr，以保持 stdout 对 JSON-RPC 管道的干净
- 重新导出的 ACP SDK 类型：`Agent`、`Client`、`ContentBlock`、`SessionNotification` 等

当前 SDK 版本：**0.3.0**

安装：

```bash
npm install @vibearound/plugin-channel-sdk
```

## 基于区块的渲染

所有 Channel 插件均使用基于区块的渲染方式处理 Agent 输出。每段连续的相同类型内容（思考、工具使用、文本）形成一个区块。当内容类型发生变化时，当前区块被封存（不再编辑），并开始新的消息。

所有 `flushBlock` 调用通过 promise 链（`sendChain`）序列化，以防止乱序投递。

## 斜杠命令

插件支持 `/help` 斜杠命令，该命令返回 Agent 缓存的命令列表与系统命令（`/new`、`/switch`、`/close`、`/help`）的组合。Agent 的命令列表通过 `available_commands_update` 缓存在 ACPPod 中，插件可通过 `ext_method("channel/list_agent_commands")` 查询。

## 插件状态

| 插件 | 包名 | 平台 SDK | 认证方式 | 消息编辑 | 状态 | GitHub |
|---|---|---|---|---|---|---|
| Telegram | `@vibearound/plugin-telegram` | grammy | Bot token | 支持（流式编辑） | 可用 | [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram) |
| 飞书 / Lark | `@vibearound/plugin-feishu` | @larksuiteoapi/node-sdk | App ID + App Secret | 支持（交互式卡片） | 可用 | [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu) |
| Discord | `@vibearound/plugin-discord` | discord.js | Bot token | 支持（流式编辑） | 可用 | [vibearound-plugin-discord](https://github.com/jazzenchen/vibearound-plugin-discord) |
| Slack | `@vibearound/plugin-slack` | @slack/bolt | Bot token | 支持（Block Kit 流式） | 可用 | [vibearound-plugin-slack](https://github.com/jazzenchen/vibearound-plugin-slack) |
| 钉钉 | `@vibearound/plugin-dingtalk` | dingtalk-stream | 应用凭证 | 支持（markdown 流式） | 可用 | [vibearound-plugin-dingtalk](https://github.com/jazzenchen/vibearound-plugin-dingtalk) |
| 企业微信 | `@vibearound/plugin-wecom` | wecom SDK | 应用凭证 | 支持（markdown 流式） | 可用 | [vibearound-plugin-wecom](https://github.com/jazzenchen/vibearound-plugin-wecom) |
| QQ Bot | `@vibearound/plugin-qqbot` | qq-bot-sdk | Bot 凭证 | 不支持（纯文本） | 可用 | [vibearound-plugin-qqbot](https://github.com/jazzenchen/vibearound-plugin-qqbot) |
| 微信 | `@vibearound/plugin-weixin-openclaw-bridge` | OpenClaw bridge | 二维码登录 | 不支持（仅发送） | 可用 | [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge) |
| WhatsApp | `@vibearound/plugin-whatsapp` | baileys | 配对码 | 不支持（仅发送） | 阻塞中 | [vibearound-plugin-whatsapp](https://github.com/jazzenchen/vibearound-plugin-whatsapp) |

## 各插件详情

### Telegram

- **平台 SDK**：[grammy](https://grammy.dev/)，配合 `@grammyjs/auto-retry` 和 `@grammyjs/stream`
- **认证**：BotFather bot token
- **能力**：流式消息编辑、思考过程展示、工具使用展示
- **渲染**：基于区块，每个区块使用 `sendMessage` + `editMessageText`，Agent 回复期间有打字指示器

### 飞书 / Lark

- **平台 SDK**：[@larksuiteoapi/node-sdk](https://github.com/larksuite/oapi-sdk-nodejs)
- **认证**：飞书开放平台的 App ID 和 App Secret
- **能力**：交互式卡片消息、通过卡片更新实现流式编辑、思考过程展示、工具使用展示
- **渲染**：每个输出区块渲染为一个独立的交互式卡片；在 prompt 分发前等待 `addReaction()` 表情指示

### Discord

- **平台 SDK**：[discord.js](https://discord.js.org/) v14
- **认证**：Discord Developer Portal 的 Bot token
- **能力**：流式消息编辑、思考过程展示、工具使用展示
- **交互模式**：Bot 在频道中被 @提及时才会回复——不会回复所有消息
- **所需 Intent**：`Guilds`、`GuildMessages`、`MessageContent`
- 每个提及 Bot 的 Discord 频道会成为一个 VibeAround 会话

### 微信（OpenClaw Bridge）

- **平台 SDK**：OpenClaw bridge（自定义协议）
- **认证**：通过微信手机端扫描二维码
- **能力**：仅发送（不支持消息编辑）
- **渲染**：每个输出区块作为单独的文本消息发送；在 prompt 分发前等待 `startTyping()`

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
- **认证**：配对码（基于手机号）
- **能力**：仅发送（不支持消息编辑）
- **状态**：不可用。Baileys v7 存在上游 bug，导致设备关联无法完成。详见 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。插件代码已完成，上游问题修复后即可正常工作。

## 构建自己的插件

要创建新的 Channel 插件：

### 1. 初始化项目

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
    // 在你的平台上发送消息，返回引用 ID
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
    // 编辑已有消息（用于流式更新）
    await myPlatformEdit(ref, content);
  }
}

// 2. 连接到 VibeAround 运行时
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

// 3. 读取从 settings.json 传入的配置
const botToken = meta.config.bot_token as string;

// 4. 启动你的平台 Bot 并将消息转发给 Agent
// myBot.on("message", (msg) => {
//   agent.prompt({ channelId: msg.chatId, text: msg.text });
// });

await conn.closed;
```

### 3. 构建和部署

```bash
npx tsc
# 将 dist/ 复制到 ~/.vibearound/plugins/<your-plugin-name>/
```

然后在 `settings.json` 中添加 Channel 配置：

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

- **channelId**：标识你平台上会话上下文的字符串（例如 Telegram 的 chat ID、Discord 的 channel ID）。运行时使用它将消息路由到正确的 ACP 会话。
- **BlockRenderer**：处理流式 Agent 输出的复杂性。你只需要实现 `sendBlock()` 和 `editBlock()`。
- **Verbose 配置**：`show_thinking` 和 `show_tool_use` 标志控制渲染器是否在发送给用户的输出中包含思考区块和工具使用区块。

## 相关页面

- [Channel 配置](Channel-Configuration)
- [配置模型](Configuration-Model)
- [架构](Architecture)
