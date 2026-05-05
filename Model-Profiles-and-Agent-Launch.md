# Model Profiles and Agent Launch

Model profiles are saved provider and model credentials that VibeAround can apply when launching an agent CLI. They are useful when you want Claude Code, Codex, Gemini CLI, or OpenCode to start with a specific third-party API provider, model, base URL, and key.

The desktop **Launch** tab is the Agent Launch UI and is the easiest way to create model profiles. Server-only users can create the same files manually under `~/.vibearound/profiles/`.

## What a model profile controls

A model profile can provide:

- API provider metadata, such as OpenRouter, Moonshot/Kimi, DeepSeek, Gemini, Azure OpenAI, or Custom
- Auth mode and credentials, currently usually `api_key`
- API shape, called `api_types` in the JSON file
- Optional per-API overrides such as `model`, `base_url`, and `reasoning_effort`
- Default launch mapping through `settings.json` `default_profiles`

Model profiles are not the same as channels. Channels connect VibeAround to IM platforms; model profiles configure agent CLI launches.

## Choosing `api_types`

The most important field is `api_types`. It decides which agent launch targets a model profile can support.

| `api_type` | Use it for | Launch targets |
|---|---|---|
| `anthropic` | Anthropic-compatible providers | Claude Code |
| `openai-responses` | OpenAI Responses API compatible providers | Codex, OpenCode |
| `openai-chat` | OpenAI Chat Completions compatible providers | Codex, OpenCode |
| `gemini` | Google Gemini API compatible providers | Gemini CLI |

A model profile can include more than one API type if the provider supports them. For example, Moonshot/Kimi supports both `anthropic` and `openai-chat`, so one model profile can launch Claude Code and Codex.

## Direct launch vs local API proxy

VibeAround can connect a model profile to an agent in two ways:

| Route | What happens | Typical use |
|---|---|---|
| Direct profile launch | VibeAround renders the provider's environment variables or CLI config directly into the launched agent | The provider exposes the exact API shape the agent expects |
| Local API proxy | The agent talks to `127.0.0.1:12358`; VibeAround decodes the client request, translates it into a universal event model, re-encodes it for the provider, and translates the provider response back | The provider API shape differs from the client, or the provider needs special compatibility handling |

The Launch UI shows connection controls per profile and per supported client. Claude Code expects an Anthropic Messages-compatible route. Codex expects an OpenAI Responses-compatible route. If a profile cannot be used natively, enable **via proxy** and pick the target API type the provider actually supports.

### Stable local API endpoints

The profile connection dialog can copy a local endpoint for manual client configuration. The path shape is:

```text
http://127.0.0.1:12358/va/local-api/<profile-id>/<scope>/<target-api-type>/v1
```

For Anthropic-compatible clients, the copied base URL omits the trailing `/v1` because those clients append `/v1/messages` themselves:

```text
http://127.0.0.1:12358/va/local-api/<profile-id>/<scope>/<target-api-type>
```

`scope` is a caller label used to keep proxy state separate between manual clients or projects. It must be 1-128 characters and contain only ASCII letters, digits, `.`, `_`, or `-`.

When a request enters a manual local API endpoint, VibeAround uses the API key stored in the selected profile for the upstream provider request. Client-side API key fields are still accepted for clients that require one, but the stored profile credential is the source of truth for manual endpoints.

### DeepSeek compatibility

DeepSeek is handled by the built-in provider adapter rather than a plugin. When a DeepSeek profile is routed through the local API proxy, VibeAround:

- converts OpenAI Responses, OpenAI Chat Completions, and Anthropic Messages requests/responses through the shared AI API proxy translators
- repairs tool-call history so every assistant tool call is followed by the matching tool output before the request reaches DeepSeek
- enables or disables DeepSeek `thinking` according to the profile settings
- stores and replays DeepSeek `reasoning_content` when replay is enabled, including reasoning attached to tool calls
- for Codex launches started from VibeAround, reads the Codex launch/session metadata and transcript path when available, so older tool outputs and reasoning can be recovered even if the next request only contains partial history

For manually configured clients, use a stable `scope` per client or project so reasoning replay and tool-output repair do not mix unrelated sessions.

## Built-in providers

| Provider id | Label | Supported API types | Notes |
|---|---|---|---|
| `moonshot` | Moonshot / Kimi | `anthropic`, `openai-chat` | Works with Claude Code and Codex/OpenCode |
| `deepseek` | DeepSeek | `anthropic`, `openai-chat` | Works with Claude Code and Codex/OpenCode |
| `minimax` | MiniMax (domestic) | `anthropic`, `openai-chat` | China endpoint |
| `minimax-global` | MiniMax (Global) | `anthropic`, `openai-chat` | Global endpoint |
| `zai` | Z.AI / GLM | `anthropic`, `openai-chat` | Works with Claude Code and Codex/OpenCode |
| `openrouter` | OpenRouter | `openai-chat` | Codex/OpenCode only |
| `gemini` | Google Gemini | `gemini` | Gemini CLI only |
| `azure` | Azure OpenAI | `openai-responses` | Requires `base_url` and `model` overrides |
| `custom` | Custom | `anthropic`, `openai-responses`, `openai-chat` | Requires the base URL and model you want to use |

## Filling the Agent Launch UI

In the desktop app:

1. Open **Launch**.
2. Click **Add profile**.
3. Pick a provider.
4. Fill a human-readable label.
5. Pick the supported API type or launch target.
6. Fill the API key.
7. Choose or type a model.
8. Override the base URL only when needed, such as Azure OpenAI or Custom.
9. Save the model profile.
10. Use the star/default control on an Agent Launch card to make it the default model profile for that agent.

Good defaults:

- Claude Code with Kimi/DeepSeek/Z.AI: choose an `anthropic` endpoint.
- Codex with OpenRouter/Moonshot/DeepSeek/Z.AI: choose an `openai-chat` endpoint.
- Codex with Azure OpenAI: choose `openai-responses`, then fill Azure base URL, deployment/model, and optional reasoning effort.
- Gemini CLI with Google Gemini: choose `gemini`.

For proxy-backed defaults, open the profile connection dialog, enable proxy for the target agent, pick the provider API type, then use the star/default control on that agent card. The default profile can be direct or proxy-backed.

## Model profile file format

Manual model profiles are JSON files at:

```text
~/.vibearound/profiles/<id>.json
```

Fields:

| Field | Required | Description |
|---|---|---|
| `id` | yes | Filename stem. Use lowercase letters, numbers, `_`, or `-`; max 64 chars |
| `label` | yes | Display name in the UI |
| `provider` | yes | Provider id from the built-in provider table |
| `auth_mode` | yes | Usually `api_key` |
| `api_types` | yes | API shapes this model profile supports |
| `credentials.api_key` | yes for API key auth | Provider API key |
| `overrides.<api_type>.model` | recommended | Model/deployment to use |
| `overrides.<api_type>.base_url` | sometimes | Required when the provider default is empty or you need a custom endpoint |
| `overrides.<api_type>.reasoning_effort` | optional | Used by `openai-responses`; common values are `low`, `medium`, `high` |

Model profile files contain secrets. Keep them out of git.

## Example: Moonshot/Kimi for Claude and Codex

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

Use it as the default for Agent Launch:

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "claude": "kimi-main",
    "codex": "kimi-main"
  }
}
```

## Example: OpenRouter for Codex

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

Use it as the default for Agent Launch:

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main"
  }
}
```

## Example: Azure OpenAI for Codex

Azure OpenAI uses the `openai-responses` API type and requires a concrete base URL and deployment/model name.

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

Use it as the default for Agent Launch:

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "azure-main"
  }
}
```

## Example: Google Gemini for Gemini CLI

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

Use it as the default for Agent Launch:

```json
{
  "default_agent": "gemini",
  "default_profiles": {
    "gemini": "gemini-main"
  }
}
```

## Related pages

- [Setup Guide](Setup-Guide)
- [Configuration Model](Configuration-Model)
- [Product Surfaces](Product-Surfaces)
- [Supported Agents](Supported-Agents)
