# Model Profiles 与 Agent Launch

Model profile 是 VibeAround 保存的一组 provider、模型与凭证配置。启动 Agent CLI 时，VibeAround 可以把这组凭证、模型、base URL 和配置文件应用到 Claude Code、Codex、Gemini CLI 或 OpenCode。

桌面端 **Launch** 页签就是 Agent Launch UI，也是最简单的创建方式。不使用桌面 UI 的用户，也可以在 `~/.vibearound/profiles/` 下手动创建同样的 JSON 文件。

## Model profile 控制什么

一个 model profile 可以控制：

- API provider，例如 OpenRouter、Moonshot/Kimi、DeepSeek、Gemini、Azure OpenAI 或 Custom
- 认证方式和凭证，目前通常是 `api_key`
- API 形态，也就是 JSON 里的 `api_types`
- 每种 API 形态的覆盖项，例如 `model`、`base_url`、`reasoning_effort`
- `settings.json` 里的默认启动映射：`default_profiles`

Model profile 和频道不是一回事。频道负责连接 Telegram、飞书、Slack 等 IM；model profile 负责配置 Agent CLI 的启动凭证。

## 怎么选 `api_types`

最重要的字段是 `api_types`。它决定这个 model profile 能启动哪些 Agent。

| `api_type` | 适用接口 | 可启动目标 |
|---|---|---|
| `anthropic` | Anthropic-compatible provider | Claude Code |
| `openai-responses` | OpenAI Responses API compatible provider | Codex、OpenCode |
| `openai-chat` | OpenAI Chat Completions compatible provider | Codex、OpenCode |
| `gemini` | Google Gemini API compatible provider | Gemini CLI |

如果 provider 支持多个 API type，一个 model profile 可以同时写多个。例如 Moonshot/Kimi 支持 `anthropic` 和 `openai-chat`，同一个 model profile 就可以启动 Claude Code 和 Codex。

## 直接启动 vs 本地 API proxy

VibeAround 可以用两种方式把 model profile 接到 Agent：

| 路由 | 发生了什么 | 典型场景 |
|---|---|---|
| 直接 profile 启动 | VibeAround 直接把 provider 的环境变量或 CLI 配置渲染到启动的 Agent 中 | provider 暴露的 API 形态正好是 Agent 需要的 |
| 本地 API proxy | Agent 访问 `127.0.0.1:12358`；VibeAround 解码客户端请求，转成通用事件模型，再编码给 provider，并把 provider 响应转回客户端协议 | provider API 形态和客户端不一致，或 provider 需要特殊兼容处理 |

Launch UI 会按 profile 和支持的客户端显示连接控制。Claude Code 需要 Anthropic Messages-compatible route。Codex 需要 OpenAI Responses-compatible route。如果 profile 不能原生使用，可以启用 **via proxy**，并选择 provider 实际支持的目标 API type。

### 稳定的本地 API endpoint

profile connection 对话框可以复制用于手动配置客户端的本地 endpoint。路径形态是：

```text
http://127.0.0.1:12358/va/local-api/<profile-id>/<scope>/<target-api-type>/v1
```

Anthropic-compatible 客户端复制出的 base URL 不带末尾 `/v1`，因为这类客户端会自己拼接 `/v1/messages`：

```text
http://127.0.0.1:12358/va/local-api/<profile-id>/<scope>/<target-api-type>
```

`scope` 是调用方标签，用来把不同手动客户端或项目的 proxy 状态隔离开。它长度为 1-128，只能包含 ASCII 字母、数字、`.`、`_` 或 `-`。

手动本地 API endpoint 收到请求时，VibeAround 会使用所选 profile 中保存的 API key 去请求上游 provider。客户端侧 API key 字段仍会被接受，以兼容必须填写 key 的客户端，但手动 endpoint 的上游凭证以 profile 中保存的 key 为准。

### DeepSeek 兼容处理

DeepSeek 由内置 provider adapter 处理，不再通过插件加载。DeepSeek profile 走本地 API proxy 时，VibeAround 会：

- 通过共享 AI API proxy translator 在 OpenAI Responses、OpenAI Chat Completions 与 Anthropic Messages 请求/响应之间转译
- 修复 tool-call history，确保发给 DeepSeek 前，每个 assistant tool call 后面都有匹配的 tool output
- 根据 profile settings 启用或禁用 DeepSeek `thinking`
- 在启用 replay 时保存并回放 DeepSeek `reasoning_content`，包括和 tool call 关联的 reasoning
- 对从 VibeAround 启动的 Codex，会尽量读取 Codex launch/session metadata 与 transcript path，因此即使下一次请求只带了部分 history，也能恢复更早的 tool output 与 reasoning

手动配置客户端时，建议为每个客户端或项目使用稳定 `scope`，避免 reasoning replay 和 tool-output repair 混到其他会话里。

## 内置 providers

| Provider id | 名称 | 支持的 API types | 说明 |
|---|---|---|---|
| `moonshot` | Moonshot / Kimi | `anthropic`, `openai-chat` | 可用于 Claude Code 和 Codex/OpenCode |
| `deepseek` | DeepSeek | `anthropic`, `openai-chat` | 可用于 Claude Code 和 Codex/OpenCode |
| `minimax` | MiniMax 国内 | `anthropic`, `openai-chat` | 国内 endpoint |
| `minimax-global` | MiniMax Global | `anthropic`, `openai-chat` | 国际 endpoint |
| `zai` | Z.AI / GLM | `anthropic`, `openai-chat` | 可用于 Claude Code 和 Codex/OpenCode |
| `openrouter` | OpenRouter | `openai-chat` | 只用于 Codex/OpenCode |
| `gemini` | Google Gemini | `gemini` | 只用于 Gemini CLI |
| `azure` | Azure OpenAI | `openai-responses` | 需要填写 `base_url` 和 `model` 覆盖 |
| `custom` | Custom | `anthropic`, `openai-responses`, `openai-chat` | 需要自己填写 base URL 和 model |

## Agent Launch UI 怎么填

桌面应用中：

1. 打开 **Launch**。
2. 点击 **Add profile**。
3. 选择 provider。
4. 填一个容易识别的 label。
5. 选择支持的 API type 或 launch target。
6. 填 API key。
7. 选择或输入 model。
8. 只有需要自定义 endpoint 时才覆盖 base URL，例如 Azure OpenAI 或 Custom。
9. 保存 model profile。
10. 在 Agent Launch card 上用默认/星标按钮，把它设为某个 Agent 的默认 model profile。

常见选择：

- Claude Code + Kimi/DeepSeek/Z.AI：选 `anthropic` endpoint。
- Codex + OpenRouter/Moonshot/DeepSeek/Z.AI：选 `openai-chat` endpoint。
- Codex + Azure OpenAI：选 `openai-responses`，然后填 Azure base URL、deployment/model 和可选 reasoning effort。
- Gemini CLI + Google Gemini：选 `gemini`。

如果默认项是 proxy-backed profile，先在 profile connection 对话框里为目标 Agent 启用 proxy 并选择 provider API type，然后在该 Agent card 上使用默认/星标按钮。默认 profile 可以是直接连接，也可以是 proxy-backed。

## Model profile 文件格式

手动创建 model profile 时，文件路径是：

```text
~/.vibearound/profiles/<id>.json
```

字段说明：

| 字段 | 必填 | 说明 |
|---|---|---|
| `id` | 是 | 文件名 stem。使用小写字母、数字、`_`、`-`，最长 64 字符 |
| `label` | 是 | UI 里显示的名称 |
| `provider` | 是 | 内置 provider 表里的 provider id |
| `auth_mode` | 是 | 通常是 `api_key` |
| `api_types` | 是 | 这个 model profile 支持的 API 形态 |
| `credentials.api_key` | API key 模式必填 | provider API key |
| `overrides.<api_type>.model` | 建议填写 | 使用的 model/deployment |
| `overrides.<api_type>.base_url` | 视情况 | provider 默认值为空或需要自定义 endpoint 时填写 |
| `overrides.<api_type>.reasoning_effort` | 可选 | `openai-responses` 使用；常见值 `low`、`medium`、`high` |

Model profile 文件包含密钥，不要提交到 git。

## 示例：Moonshot/Kimi 同时用于 Claude 和 Codex

`~/.vibearound/profiles/kimi-main.json`

```json
{
  "id": "kimi-main",
  "label": "Kimi Main",
  "provider": "moonshot",
  "auth_mode": "api_key",
  "api_types": ["anthropic", "openai-chat"],
  "credentials": {
    "api_key": "YOUR_MOONSHOT_API_KEY"
  },
  "overrides": {
    "anthropic": {
      "model": "kimi-k2-0905-preview"
    },
    "openai-chat": {
      "model": "kimi-k2-0905-preview"
    }
  }
}
```

设为 Agent Launch 默认：

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "claude": "kimi-main",
    "codex": "kimi-main"
  }
}
```

## 示例：OpenRouter 用于 Codex

`~/.vibearound/profiles/openrouter-main.json`

```json
{
  "id": "openrouter-main",
  "label": "OpenRouter",
  "provider": "openrouter",
  "auth_mode": "api_key",
  "api_types": ["openai-chat"],
  "credentials": {
    "api_key": "YOUR_OPENROUTER_API_KEY"
  },
  "overrides": {
    "openai-chat": {
      "model": "anthropic/claude-sonnet-4.5"
    }
  }
}
```

设为 Agent Launch 默认：

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main"
  }
}
```

## 示例：Azure OpenAI 用于 Codex

Azure OpenAI 使用 `openai-responses`，必须填写具体 base URL 和 deployment/model。

`~/.vibearound/profiles/azure-main.json`

```json
{
  "id": "azure-main",
  "label": "Azure OpenAI",
  "provider": "azure",
  "auth_mode": "api_key",
  "api_types": ["openai-responses"],
  "credentials": {
    "api_key": "YOUR_AZURE_OPENAI_API_KEY"
  },
  "overrides": {
    "openai-responses": {
      "base_url": "https://YOUR_RESOURCE.openai.azure.com/openai/v1",
      "model": "YOUR_DEPLOYMENT_NAME",
      "reasoning_effort": "medium"
    }
  }
}
```

设为 Agent Launch 默认：

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "azure-main"
  }
}
```

## 示例：Google Gemini 用于 Gemini CLI

`~/.vibearound/profiles/gemini-main.json`

```json
{
  "id": "gemini-main",
  "label": "Gemini",
  "provider": "gemini",
  "auth_mode": "api_key",
  "api_types": ["gemini"],
  "credentials": {
    "api_key": "YOUR_GEMINI_API_KEY"
  },
  "overrides": {
    "gemini": {
      "model": "gemini-2.5-pro"
    }
  }
}
```

设为 Agent Launch 默认：

```json
{
  "default_agent": "gemini",
  "default_profiles": {
    "gemini": "gemini-main"
  }
}
```

## 相关页面

- [安装指南](Setup-Guide-CN)
- [配置模型](Configuration-Model-CN)
- [产品入口](Product-Surfaces-CN)
- [支持的 Agent](Supported-Agents-CN)
