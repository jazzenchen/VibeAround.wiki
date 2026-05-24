# 产品入口

VibeAround 有多个入口，它们都连接到同一个本地 runtime。

## 桌面应用

Tauri 桌面应用是主要控制面。

| 区域 | 作用 |
|---|---|
| Launch | 选择 agent、profile、terminal、workspace、session，启动或 resume |
| Status | 查看 agents、channels、tunnels、dashboard 的运行状态 |
| Previews | 查看当前 preview 链接 |
| Settings | 管理 agents、channels、tunnels、proxy、语言和更新 |
| Onboarding | 首次配置 agents、profiles、channel plugins 和 tunnel |

## Launch

Launch 是进入本地 Agent 的最快路径。顶部区域选择：

- agent
- selected profile
- terminal
- workspace
- session

下面的 profile 网格用于紧凑展示已保存的 provider profiles。**Direct** 表示使用 Agent 自己的登录态。Bridge profile 可以暴露模型列表，并为 Agent 转换 API 形态。

## Web Dashboard

Dashboard 由本地 runtime 在 `/va/` 下提供。

| 入口 | 作用 |
|---|---|
| Web Chat | 浏览器里和本地 Agent 对话，支持附件、streaming、thinking/tool 显示 |
| Web Terminal | 浏览器 PTY，适合本地 shell 和 tmux 流程 |
| Previews | dev server、Markdown、HTML 的短时效链接 |
| Sessions | 查看 workspace/session，用于 resume 本地工作 |

## IM 频道

频道让消息平台连接同一个本地 runtime。适合手机查看进展、发送短指令、handover。

支持频道：

- Telegram
- 飞书 / Lark
- Discord
- Slack
- 微信（OpenClaw-compatible bridge）
- 钉钉
- 企业微信
- QQ Bot

## 公网访问

Loopback 访问默认信任。公网 tunnel 访问需要 pairing：

1. 打开公网 URL。
2. 浏览器显示 pairing code。
3. 通过已连接频道发送 code。
4. 浏览器获得本地 auth cookie。

见 [认证与访问控制](Authentication-CN) 和 [Tunnel 配置](Tunnel-Configuration-CN)。
