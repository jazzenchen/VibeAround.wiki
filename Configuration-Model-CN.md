# 配置模型

所有运行时配置保存在一个文件中：

```
~/.vibearound/settings.json
```

桌面端的引导向导与工作空间页签会写入该文件，你也可以直接编辑。

## 完整示例

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "default_profiles": {
    "codex": "openrouter-main"
  },
  "workspaces": ["/path/to/project-a", "/path/to/project-b"],
  "default_workspace": "/path/to/project-a",
  "channels": {
    "ws": {
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "telegram": {
      "bot_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "feishu": {
      "app_id": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "discord": {
      "bot_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "slack": {
      "bot_token": "...",
      "app_token": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    },
    "dingtalk": {
      "app_key": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "wecom": {
      "bot_id": "...",
      "bot_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "qqbot": {
      "app_id": "...",
      "app_token": "...",
      "verbose": { "show_thinking": false, "show_tool_use": false }
    }
  },
  "tunnel": {
    "provider": "cloudflare",
    "ngrok": {
      "auth_token": "...",
      "domain": "your-subdomain.ngrok-free.app"
    },
    "cloudflare": {
      "tunnel_token": "...",
      "hostname": "your-hostname.example.com"
    }
  },
  "preview_base_url": "",
  "tmux": {
    "detach_others": true
  }
}
```

## 字段说明

### Agents

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `default_agent` | string | `"claude"` | 新会话默认使用的 Agent |
| `enabled_agents` | string[] | 全部已注册 Agent | 可供选择的 Agent 列表。合法值：`claude`、`codex`、`cursor`、`gemini`、`kiro`、`qwen-code`、`opencode` |
| `default_profiles` | object | `{}` | 可选的 agent id 到已保存 model profile id 映射，用于 Agent Launch 和带 model profile 的会话 |

### Workspaces

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `workspaces` | string[] | `[]` | 用户添加的项目目录路径 |
| `default_workspace` | string | `""` | 默认工作空间的覆盖。为空时使用 `~/.vibearound/workspaces/` |

**工作空间解析：**

1. 若 `default_workspace` 非空，会话和启动使用该路径。
2. 否则 VibeAround 使用内置工作空间根目录：`~/.vibearound/workspaces/`。

内置工作空间目录（`~/.vibearound/workspaces/`）始终在可用列表中，和用户添加的路径共存。

**桌面 UI**：Workspaces 页签可以添加 / 删除路径和设置默认。

**向后兼容**：若旧的 `working_dir` 字段存在且新的 `workspaces` / `default_workspace` 均缺失，`working_dir` 会被视为 `default_workspace`。

### Channels

`channels` 对象是 plugin 名称到 plugin 配置的映射，初始化时会传给对应的 plugin。

各频道的具体配置见 [频道配置](Channel-Configuration-CN)。

| 频道键 | 必填字段 | 说明 |
|---|---|---|
| `ws` | （无） | Web Chat 使用的内置 WebSocket 频道 |
| `telegram` | `bot_token` | BotFather 颁发的 Token |
| `feishu` | `app_id`、`app_secret` | 飞书开放平台凭证 |
| `discord` | `bot_token` | Discord Developer Portal 颁发的 Token |
| `slack` | `bot_token`、`app_token` | Bot Token + App-Level Token（Socket Mode） |
| `weixin-openclaw-bridge` | （无） | 运行时二维码鉴权 |
| `dingtalk` | `app_key`、`app_secret` | 开启 Stream 模式的钉钉应用 |
| `wecom` | `bot_id`、`bot_secret` | 企业微信自建机器人 |
| `qqbot` | `app_id`、`app_token` | QQ 开放平台凭证 |

**Verbose 选项**（所有频道通用）：

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `verbose.show_thinking` | boolean | `false` | 在频道输出中显示 Agent thinking 块 |
| `verbose.show_tool_use` | boolean | `false` | 在频道输出中显示 tool-use 块 |

### Tunnel

Tunnel 段控制 Web 控制台、Web Terminal 与实时预览 URL 如何暴露到公网。

```json
{
  "tunnel": {
    "provider": "cloudflare"
  }
}
```

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `tunnel.provider` | string | `"none"` | 隧道后端。合法值：`none`、`localtunnel`、`ngrok`、`cloudflare` |

设置 `provider` 为 `"none"` 表示完全禁用隧道，不会启动隧道进程，Web 入口仅本地可达。

**Ngrok 设置**（`tunnel.ngrok`）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `auth_token` | string | ngrok 控制台颁发的 Auth Token |
| `domain` | string | 自定义 ngrok 域名（可选） |

**Cloudflare 设置**（`tunnel.cloudflare`）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `tunnel_token` | string | Cloudflare Tunnel Token |
| `hostname` | string | Tunnel 自定义域名 |

**Localtunnel**：无需额外配置，Runtime 会自动启动 `npx localtunnel --port 12358`。

各后端的详细配置见 [隧道配置](Tunnel-Configuration-CN)。

### Model profiles 与启动偏好

已保存的 model profile 不直接嵌在 `settings.json` 中，而是以独立文件保存在 `~/.vibearound/profiles/`。

model profile JSON 字段说明、provider/API type 对照表与手动配置示例见 [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)。

`settings.json` 只保存默认映射：

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main",
    "claude": "kimi-main"
  }
}
```

相关文件：

| 路径 | 作用 |
|---|---|
| `~/.vibearound/profiles/<id>.json` | 已保存的 model profile 定义与凭证 |
| `~/.vibearound/profile-state/<id>/` | 带 model profile 的 Agent Launch 渲染出的配置文件 |
| `~/.vibearound/launcher.json` | 首选终端应用与启动 workspace |

内置 provider catalog 目前包含 Moonshot/Kimi、DeepSeek、OpenRouter、MiniMax、Z.AI/GLM、Google Gemini、Azure OpenAI 和 Custom。

### Tmux

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `tmux.detach_others` | boolean | `true` | 新会话创建时 detach 其他 tmux 客户端 |

### 其他

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `preview_base_url` | string | `""` | Runtime 在生成可分享的 Preview / Web Terminal URL 时的 base URL 覆盖。留空则自动使用隧道地址。 |

## Auth 数据

Web/MCP 访问的认证状态不在 `settings.json` 中。当前 daemon token 会在每次 server 启动时写入 `~/.vibearound/auth.json`，公网浏览器配对成功后会使用该 token 下发 `va_owner` cookie。配对 session 本身是短时内存状态。详见 [认证与访问控制](Authentication-CN)。

## 目录结构

```
~/.vibearound/
  settings.json          # 主配置
  auth.json              # 当前 daemon auth token + port
  launcher.json          # 终端 + 启动 workspace 偏好
  profiles/              # 已保存 model profiles
    openrouter-main.json
  profile-state/         # 带 model profile 的 Agent Launch 渲染出的配置/env 文件
  workspaces/            # 内置工作空间目录
  plugins/               # 频道插件二进制
    telegram/
    feishu/
    discord/
    slack/
    weixin-openclaw-bridge/
    dingtalk/
    wecom/
    qqbot/
    node_modules/        # 自动安装的 npm ACP adapters
  logs/
    onboarding/          # 引导安装日志
```

## 相关页面

- [频道配置](Channel-Configuration-CN)
- [频道插件](Channel-Plugins-CN)
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [支持的 Agent](Supported-Agents-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
