# Channel Plugins

Channel plugins connect VibeAround to external messaging platforms. Each plugin is a standalone Node.js process that communicates with the Rust runtime over stdio using JSON-RPC.

## Architecture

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

The runtime spawns each enabled plugin as a child process, passes its configuration (from `channels.<name>` in settings.json) via the `initialize` handshake, and then exchanges ACP session events over the stdio pipe.

Plugins are currently located at `~/.vibearound/plugins/<name>/dist/main.js`. Paths are hard-coded in the runtime -- there is no dynamic plugin discovery or installation yet.

## Plugin Channel SDK

All plugins are built on **@vibearound/plugin-channel-sdk** ([npm](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) | [GitHub](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)).

The SDK provides:

- **`connectToHost(info, handler)`** -- establishes the stdio JSON-RPC connection with the runtime and performs the initialize/initialized handshake
- **`BlockRenderer`** -- abstract base class that manages streaming output: splits agent responses into text, thinking, and tool-use blocks and calls your `sendBlock()` / `editBlock()` methods
- **`normalizeExtMethod(method)`** -- helper for handling extension notifications like `channel/system_text`
- **`redirectConsoleToStderr()`** -- redirects `console.log` to stderr so stdout stays clean for the JSON-RPC pipe
- Re-exported ACP SDK types: `Agent`, `Client`, `ContentBlock`, `SessionNotification`, etc.

Current SDK version: **0.3.0**

Install:

```bash
npm install @vibearound/plugin-channel-sdk
```

## Block-based rendering

All channel plugins use block-based rendering for agent output. Each contiguous run of the same variant (thinking, tool use, text) forms one block. When the variant changes, the current block is sealed (never edited again) and a new message starts.

All `flushBlock` calls are serialized via a promise chain (`sendChain`) to prevent out-of-order delivery.

## Slash commands

Plugins support the `/help` slash command, which returns the agent's cached command list combined with system commands (`/new`, `/switch`, `/close`, `/help`). The agent's command list is cached in the ACPPod via `available_commands_update` and queryable by plugins through `ext_method("channel/list_agent_commands")`.

## Plugin status

| Plugin | Package | Platform SDK | Auth method | Message editing | Status | GitHub |
|---|---|---|---|---|---|---|
| Telegram | `@vibearound/plugin-telegram` | grammy | Bot token | Yes (streaming edits) | Working | [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram) |
| Feishu / Lark | `@vibearound/plugin-feishu` | @larksuiteoapi/node-sdk | App ID + App Secret | Yes (interactive cards) | Working | [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu) |
| Discord | `@vibearound/plugin-discord` | discord.js | Bot token | Yes (streaming edits) | Working | [vibearound-plugin-discord](https://github.com/jazzenchen/vibearound-plugin-discord) |
| Slack | `@vibearound/plugin-slack` | @slack/bolt | Bot token | Yes (streaming via Block Kit) | Working | [vibearound-plugin-slack](https://github.com/jazzenchen/vibearound-plugin-slack) |
| DingTalk | `@vibearound/plugin-dingtalk` | dingtalk-stream | App credentials | Yes (streaming markdown) | Working | [vibearound-plugin-dingtalk](https://github.com/jazzenchen/vibearound-plugin-dingtalk) |
| WeCom | `@vibearound/plugin-wecom` | wecom SDK | App credentials | Yes (streaming markdown) | Working | [vibearound-plugin-wecom](https://github.com/jazzenchen/vibearound-plugin-wecom) |
| QQ Bot | `@vibearound/plugin-qqbot` | qq-bot-sdk | Bot credentials | No (basic text) | Working | [vibearound-plugin-qqbot](https://github.com/jazzenchen/vibearound-plugin-qqbot) |
| WeChat | `@vibearound/plugin-weixin-openclaw-bridge` | OpenClaw bridge | QR code login | No (send-only) | Working | [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge) |
| WhatsApp | `@vibearound/plugin-whatsapp` | baileys | Pairing code | No (send-only) | Blocked | [vibearound-plugin-whatsapp](https://github.com/jazzenchen/vibearound-plugin-whatsapp) |

## Per-plugin details

### Telegram

- **Platform SDK**: [grammy](https://grammy.dev/) with `@grammyjs/auto-retry` and `@grammyjs/stream`
- **Auth**: BotFather bot token
- **Capabilities**: streaming message edits, thinking display, tool-use display
- **Rendering**: block-based with `sendMessage` + `editMessageText` per block, with a typing indicator interval during agent turns

### Feishu / Lark

- **Platform SDK**: [@larksuiteoapi/node-sdk](https://github.com/larksuite/oapi-sdk-nodejs)
- **Auth**: App ID and App Secret from the Feishu Open Platform
- **Capabilities**: interactive card messages, streaming edits via card updates, thinking display, tool-use display
- **Rendering**: each output block is rendered as a separate interactive card; awaits `addReaction()` emoji indicator before prompt dispatch

### Discord

- **Platform SDK**: [discord.js](https://discord.js.org/) v14
- **Auth**: Bot token from the Discord Developer Portal
- **Capabilities**: streaming message edits, thinking display, tool-use display
- **Interaction model**: the bot responds when @mentioned in a channel -- it does not respond to all messages
- **Required intents**: `Guilds`, `GuildMessages`, `MessageContent`
- Each Discord channel where the bot is mentioned becomes a VibeAround session

### WeChat (OpenClaw Bridge)

- **Platform SDK**: OpenClaw bridge (custom protocol)
- **Auth**: QR code scan from the WeChat mobile app
- **Capabilities**: send-only (no message editing)
- **Rendering**: each output block is sent as a separate text message; awaits `startTyping()` before prompt dispatch

### Slack

- **Platform SDK**: [@slack/bolt](https://slack.dev/bolt-js/)
- **Auth**: Bot User OAuth Token from the Slack API dashboard
- **Capabilities**: streaming edits via Block Kit, thinking display, tool-use display
- **Interaction model**: the bot responds to messages prefixed with `/va` in channels where it is installed
- **Rendering**: block-based with Block Kit formatting for structured output

### DingTalk

- **Platform SDK**: dingtalk-stream
- **Auth**: App Key and App Secret from the DingTalk Open Platform
- **Capabilities**: streaming markdown edits, thinking display, tool-use display, image input
- **Rendering**: each output block is rendered as a markdown message that updates in real time
- **Image support**: users can send images and image+text (richText) prompts; base64 message IDs are sanitized for filesystem safety

### WeCom (企业微信)

- **Platform SDK**: WeCom API
- **Auth**: Corp ID, Agent ID, and Secret from the WeCom admin console
- **Capabilities**: streaming markdown edits, thinking display, tool-use display
- **Rendering**: each output block is streamed as a markdown-formatted message

### QQ Bot

- **Platform SDK**: QQ Bot SDK
- **Auth**: App ID, Token, and App Secret from the QQ Bot Open Platform
- **Capabilities**: basic text (no streaming edits)
- **Rendering**: each output block is sent as a separate plain text message

### WhatsApp

- **Platform SDK**: [Baileys](https://github.com/WhiskeySockets/Baileys) v7
- **Auth**: Pairing code (phone number based)
- **Capabilities**: send-only (no message editing)
- **Status**: NOT FUNCTIONAL. Baileys v7 has an upstream bug that prevents device linking from completing. See [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422). The plugin code is complete and will work once the upstream issue is resolved.

## Building your own plugin

To create a new channel plugin:

### 1. Set up the project

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm install @vibearound/plugin-channel-sdk
npm install typescript @types/node --save-dev
```

### 2. Implement the plugin

Create `src/main.ts`:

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

// 1. Extend BlockRenderer for your platform
class MyRenderer extends BlockRenderer<string> {
  protected async sendBlock(
    channelId: string,
    kind: string,
    content: string,
  ): Promise<string> {
    // Send a message on your platform, return a reference ID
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
    // Edit an existing message (for streaming updates)
    await myPlatformEdit(ref, content);
  }
}

// 2. Connect to the VibeAround runtime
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

// 3. Read config passed from settings.json
const botToken = meta.config.bot_token as string;

// 4. Start your platform bot and forward messages to the agent
// myBot.on("message", (msg) => {
//   agent.prompt({ channelId: msg.chatId, text: msg.text });
// });

await conn.closed;
```

### 3. Build and deploy

```bash
npx tsc
# Copy dist/ to ~/.vibearound/plugins/<your-plugin-name>/
```

Then add the channel to `settings.json`:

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

### Key concepts

- **channelId**: A string that identifies the conversation context on your platform (e.g., a Telegram chat ID, a Discord channel ID). The runtime uses this to route messages to the correct ACP session.
- **BlockRenderer**: Handles the complexity of streaming agent output. You only need to implement `sendBlock()` and `editBlock()`.
- **Verbose config**: The `show_thinking` and `show_tool_use` flags control whether the renderer includes thinking blocks and tool-use blocks in the output sent to the user.

## Related pages

- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Architecture](Architecture)
