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

The runtime spawns each enabled plugin as a child process, passes its configuration (from `channels.<name>` in settings.json) via the `initialize` handshake, and exchanges ACP session events over stdio.

Plugins are discovered from:

1. `src/plugins/<name>/` — bundled plugins that ship with the repo
2. `~/.vibearound/plugins/<name>/` — user-installed plugins (onboarding-installed or manually added)

Each plugin directory must contain a `plugin.json` manifest and a `dist/main.js` entry point.

## Channel SDK

All plugins are built on **@vibearound/plugin-channel-sdk** ([npm](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) | [GitHub](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)).

The SDK provides:

- **`connectToHost(info, handler)`** — establishes the stdio JSON-RPC connection with the runtime and performs the initialize/initialized handshake
- **`BlockRenderer`** — abstract base class managing streaming output: splits agent responses into text, thinking, and tool-use blocks and calls your `sendBlock()` / `editBlock()` methods
- **`normalizeExtMethod(method)`** — helper for handling extension notifications like `channel/system_text`
- **`redirectConsoleToStderr()`** — redirects `console.log` to stderr so stdout stays clean for the JSON-RPC pipe
- Re-exported ACP SDK types: `Agent`, `Client`, `ContentBlock`, `SessionNotification`, etc.

Install:

```bash
npm install @vibearound/plugin-channel-sdk
```

## Block-based rendering

All channel plugins use block-based rendering for agent output. Each contiguous run of the same variant (thinking, tool use, text) forms one block. When the variant changes, the current block is sealed (never edited again) and a new message starts.

All `flushBlock` calls are serialized through a promise chain (`sendChain`) to prevent out-of-order delivery. Each plugin gets its own chain.

## Slash command support

Plugins support the VibeAround system command set (`/help`, `/new`, `/switch`, `/handover`, `/pickup`, `/profile`, `/close`, `/agent`, `/pair`). The agent's native command list — exposed by `available_commands_update` — is cached in the ACPPod and queryable by plugins via `ext_method("channel/list_agent_commands")`. Agent-native commands surface through `/agent <command>`.

## Channel status

| Plugin | Package | Platform SDK | Auth method | Message editing | Status | GitHub |
|---|---|---|---|---|---|---|
| Telegram | `@vibearound/plugin-telegram` | grammy | Bot token | Yes (streaming edits) | Working | [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram) |
| Feishu / Lark | `@vibearound/plugin-feishu` | @larksuiteoapi/node-sdk | App ID + App Secret | Yes (V2 card updates) | Working | [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu) |
| Discord | `@vibearound/plugin-discord` | discord.js | Bot token | Yes (streaming edits) | Working | [vibearound-plugin-discord](https://github.com/jazzenchen/vibearound-plugin-discord) |
| Slack | `@vibearound/plugin-slack` | @slack/bolt | Bot + App token | Yes (streaming edits) | Working | [vibearound-plugin-slack](https://github.com/jazzenchen/vibearound-plugin-slack) |
| WeChat | `@vibearound/plugin-weixin-openclaw-bridge` | OpenClaw bridge | QR code login | No (send-only) | Working | [vibearound-plugin-weixin-openclaw-bridge](https://github.com/jazzenchen/vibearound-plugin-weixin-openclaw-bridge) |
| DingTalk | `@vibearound/plugin-dingtalk` | dingtalk-stream | AppKey + AppSecret | Yes (streaming edits) | Working | [vibearound-plugin-dingtalk](https://github.com/jazzenchen/vibearound-plugin-dingtalk) |
| WeCom | `@vibearound/plugin-wecom` | wechatferry / httpbot | Bot ID + Secret | Yes (streaming edits) | Working | [vibearound-plugin-wecom](https://github.com/jazzenchen/vibearound-plugin-wecom) |
| QQ Bot | `@vibearound/plugin-qqbot` | qq-bot-sdk | App ID + Token | No (send-only) | Working | [vibearound-plugin-qqbot](https://github.com/jazzenchen/vibearound-plugin-qqbot) |
| WhatsApp | `@vibearound/plugin-whatsapp` | baileys | Pairing code | No | Blocked upstream | [vibearound-plugin-whatsapp](https://github.com/jazzenchen/vibearound-plugin-whatsapp) |

## Per-plugin details

### Telegram

- **Platform SDK**: [grammy](https://grammy.dev/) with `@grammyjs/auto-retry` and `@grammyjs/stream`
- **Auth**: BotFather bot token
- **Capabilities**: streaming message edits, thinking display, tool-use display
- **Rendering**: block-based with `sendMessage` + `editMessageText` per block, with a typing indicator interval during agent turns

### Feishu / Lark

- **Platform SDK**: [@larksuiteoapi/node-sdk](https://github.com/larksuite/oapi-sdk-nodejs)
- **Auth**: App ID and App Secret from the Feishu Open Platform
- **Capabilities**: V2 interactive cards, card updates for streaming output, thinking and tool-use display
- **Rendering**: each output block is rendered as a V2 card that is updated in place as the block streams

### Discord

- **Platform SDK**: [discord.js](https://discord.js.org/) v14
- **Auth**: Bot token from the Discord Developer Portal
- **Capabilities**: streaming message edits, thinking display, tool-use display
- **Interaction model**: the bot responds when @mentioned in a channel (does not respond to all messages)
- **Required intents**: `Guilds`, `GuildMessages`, `MessageContent`

### Slack

- **Platform SDK**: [@slack/bolt](https://slack.dev/bolt-js/) with Socket Mode
- **Auth**: Bot token (`xoxb-`) + App token (`xapp-`) from the Slack app dashboard
- **Capabilities**: streaming message edits, thinking and tool-use display
- **Slash-command prefix**: Slack reserves `/`, so VibeAround exposes `/va` and `/vibearound` (e.g. `/va switch claude`)

### WeChat (OpenClaw Bridge)

- **Platform SDK**: OpenClaw bridge (custom protocol)
- **Auth**: QR code scan from the WeChat mobile app
- **Capabilities**: send-only (no message editing)
- **Rendering**: each output block is sent as a separate text message; awaits `startTyping()` before prompt dispatch

### DingTalk

- **Platform SDK**: `dingtalk-stream`
- **Auth**: AppKey + AppSecret from the DingTalk Open Platform (with Stream mode enabled on the app)
- **Capabilities**: streaming edits via DingTalk card updates

### WeCom (企业微信)

- **Platform SDK**: wechatferry / httpbot
- **Auth**: Bot ID + Secret
- **Capabilities**: streaming edits supported for the compatible bot transports; falls back to block-per-message for minimal transports

### QQ Bot

- **Platform SDK**: `qq-bot-sdk`
- **Auth**: App ID + App Token from the QQ Open Platform
- **Capabilities**: send-only within QQ guild channels

### WhatsApp

- **Platform SDK**: [Baileys](https://github.com/WhiskeySockets/Baileys) v7
- **Auth**: Pairing code
- **Status**: NOT FUNCTIONAL. Baileys v7 has an upstream bug that prevents device linking from completing — see [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422). The plugin is ready; pairing does not complete.

## Building your own plugin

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

Then register the channel in `settings.json`:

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

- **channelId**: identifies the conversation context on your platform (e.g. a Telegram chat ID, a Discord channel ID). The runtime uses it to route messages to the correct ACP session.
- **BlockRenderer**: handles the complexity of streaming agent output. You only need to implement `sendBlock()` and `editBlock()`.
- **Verbose config**: `show_thinking` and `show_tool_use` control whether the renderer emits thinking blocks and tool-use blocks to the user.
- **system_text**: the `channel/system_text` extension notification is how VibeAround asks the plugin to deliver a plain status message unrelated to agent output (e.g. "Switched to Claude").

## Related pages

- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Architecture](Architecture)
