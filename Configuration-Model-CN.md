# 配置模型

所有运行时配置保存在一个文件中：

```
~/.vibearound/settings.json
```

桌面应用的引导向导和设置界面会写入此文件。你也可以直接编辑。

## 完整参考

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "opencode", "codex", "cursor", "kiro", "qwen"],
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
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "dingtalk": {
      "app_key": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "wecom": {
      "corp_id": "...",
      "agent_id": "...",
      "secret": "...",
      "verbose": { "show_thinking": true, "show_tool_use": true }
    },
    "qqbot": {
      "app_id": "...",
      "token": "...",
      "app_secret": "...",
      "verbose": { "show_thinking": false, "show_tool_use": false }
    },
    "weixin-openclaw-bridge": {
      "verbose": { "show_thinking": false, "show_tool_use": false }
    },
    "whatsapp": {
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

## 各配置项

### Agent

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `default_agent` | string | `"claude"` | 创建新会话时使用的 Agent |
| `enabled_agents` | string[] | `["claude"]` | 可供选择的 Agent 列表。有效值：`claude`、`gemini`、`opencode`、`codex`、`cursor`、`kiro`、`qwen` |

### 工作区

工作区系统替代了旧的 `working_dir` 字段。工作区是 Agent 运行的项目文件夹。

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `workspaces` | string[] | `[]` | 用户添加的项目文件夹路径 |
| `default_workspace` | string | `""`（空） | 默认工作区的覆盖设置。为空时，运行时使用 `~/.vibearound/workspaces/<agent>-default/` |

**工作区解析方式：**

1. 如果 `default_workspace` 已设置且非空，所有 Agent 使用该目录
2. 如果 `default_workspace` 为空或不存在，每个 Agent 会获得自己的默认目录，位于 `~/.vibearound/workspaces/<agent-kind>-default/`

内置工作区目录（`~/.vibearound/workspaces/`）始终包含在可用工作区列表中，与用户添加的路径并存。

**桌面 UI**：桌面应用有一个工作区标签页（通过 UI 顶部的 "VibeAround | Workspaces" 切换），你可以在此添加项目文件夹、移除项目文件夹以及设置默认工作区。

**向后兼容**：如果旧的 `working_dir` 字段存在且新的 `workspaces` / `default_workspace` 字段不存在，`working_dir` 将被视为 `default_workspace`。

**已知限制**：工作区设置通过桌面 UI 保存，但用于在运行时切换工作区的 `/workspaces` 聊天命令尚未实现。

### Channel

`channels` 对象是插件名称到插件专属配置的映射。每个条目在初始化时传递给对应的插件进程。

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

详见 [Channel 配置](Channel-Configuration) 了解各 Channel 的设置细节。

| Channel 键名 | 必填字段 | 备注 |
|---|---|---|
| `ws` | （无） | Web 仪表盘的内置 WebSocket Channel |
| `telegram` | `bot_token` | BotFather token |
| `feishu` | `app_id`、`app_secret` | 飞书开放平台凭证 |
| `discord` | `bot_token` | Discord Developer Portal token |
| `slack` | `bot_token` | Slack bot token；使用 `/va` 命令前缀 |
| `dingtalk` | `app_key`、`app_secret` | 钉钉应用凭证；支持图片输入 |
| `wecom` | `corp_id`、`agent_id`、`secret` | 企业微信应用凭证 |
| `qqbot` | `app_id`、`token`、`app_secret` | QQ Bot 凭证 |
| `weixin-openclaw-bridge` | （无） | 运行时通过二维码认证 |
| `whatsapp` | （无） | 运行时通过配对码认证；目前不可用 |

**Verbose 选项**（所有 Channel 均可使用）：

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `verbose.show_thinking` | boolean | `false` | 在 Channel 输出中显示 Agent 思考区块 |
| `verbose.show_tool_use` | boolean | `false` | 在 Channel 输出中显示工具使用区块 |

### 隧道

隧道配置项控制 Web 仪表盘如何暴露到互联网。

```json
{
  "tunnel": {
    "provider": "cloudflare"
  }
}
```

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `tunnel.provider` | string | `"localtunnel"` | 隧道提供商。有效值：`localtunnel`、`ngrok`、`cloudflare`、`none` |

将 `provider` 设为 `"none"` 将完全禁用隧道。不会启动任何隧道进程，仪表盘仅在 localhost 上可访问。

**Ngrok 设置**（在 `tunnel.ngrok` 下）：

| 字段 | 类型 | 描述 |
|---|---|---|
| `auth_token` | string | 来自 ngrok 仪表盘的 Ngrok 认证令牌 |
| `domain` | string | 自定义 ngrok 域名（可选） |

**Cloudflare 设置**（在 `tunnel.cloudflare` 下）：

| 字段 | 类型 | 描述 |
|---|---|---|
| `tunnel_token` | string | Cloudflare Tunnel 令牌 |
| `hostname` | string | 隧道的自定义主机名 |

**Localtunnel**：无需额外配置。运行时会自动启动 `npx localtunnel --port 12358`。引导 UI 中包含 Local Tunnel 选项以便于设置。

详见 [隧道配置](Tunnel-Configuration) 了解各提供商的详细设置指南。

### Tmux

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `tmux.detach_others` | boolean | `true` | 创建新会话时断开其他 tmux 客户端 |

### 其他

| 字段 | 类型 | 默认值 | 描述 |
|---|---|---|---|
| `preview_base_url` | string | `""` | 覆盖预览/静态文件服务的基础 URL。隧道激活时，运行时自动将其设置为隧道 URL，使预览链接可远程访问。 |

## 文件位置

设置文件和所有运行时数据位于 VibeAround 数据目录下：

```
~/.vibearound/
  settings.json          # 主配置文件
  auth.json              # Bearer token（自动生成，0600 权限）
  workspaces/            # 内置工作区目录
    claude-default/      # 各 Agent 的默认工作区
    gemini-default/
    ...
  plugins/               # Channel 插件 + npm 类 Agent
    telegram/
    feishu/
    discord/
    slack/
    dingtalk/
    wecom/
    qqbot/
    weixin-openclaw-bridge/
    whatsapp/
    node_modules/        # 自动安装的 npm Agent（claude、gemini、codex）
```

## 相关页面

- [Channel 配置](Channel-Configuration)
- [Channel 插件](Channel-Plugins)
- [隧道配置](Tunnel-Configuration)
- [支持的 Agent](Supported-Agents)
- [常见问题与故障排除](FAQ-and-Troubleshooting)
