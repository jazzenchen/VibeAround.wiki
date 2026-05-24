# 配置模型

VibeAround 把运行配置存放在用户 home 目录。项目仓库不需要包含 VibeAround 配置。

## 主要路径

| 路径 | 作用 |
|---|---|
| `~/.vibearound/settings.json` | 主应用配置 |
| `~/.vibearound/profiles/*.json` | Provider profile 定义和凭证 |
| `~/.vibearound/workspaces/` | 默认 workspace 区域 |
| `~/.vibearound/plugins/` | 已安装频道插件 |
| `~/.vibearound/auth/` | 本地 auth token 和浏览器 pairing 状态 |
| `~/.vibearound/logs/` | 开启时的 runtime logs |

## Settings Sections

| Section | 含义 |
|---|---|
| `agents` | 启用的 agents 和 agent preferences |
| `channels` | IM 频道插件凭证 |
| `tunnel` | 公网 tunnel provider 和选项 |
| `proxy` | 供 API bridge opt-in 使用的 HTTP proxy |
| `launcher` | selected agent、terminal、workspace、session、default profiles |
| `ui` | 语言和桌面 UI preferences |
| `updates` | 更新检查配置 |

## Profiles

Profiles 以 JSON 文件存放，方便 provider route 独立演进。Profile 可以包含：

- provider id
- display label
- credentials
- supported API types
- model list
- context metadata
- bridge connections
- provider options

凭证应只保存在本地。

## Workspaces

Workspace 是本地目录。Launch 会保存最近使用的 workspace，并可以设置默认 workspace。Workspace path 不会写入项目文件。

## Sessions

Session 来自 Agent 和 VibeAround runtime metadata。**New session** 始终可用。当 Agent 支持并可发现时，会显示已有 session 用于 resume。

## 手动修改

优先使用桌面 Settings 和 Launch 页面。如果手动改 JSON：

1. 停止 VibeAround，或者通过 Settings 重启服务。
2. 保证 JSON 合法。
3. 不要提交包含凭证的文件。
4. 某些启动时读取的配置需要重启 VibeAround。
