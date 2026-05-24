# 频道插件

频道插件把消息平台连接到本地 VibeAround runtime。它们是由桌面应用和 runtime 管理的独立 Node.js package。

## 支持的频道

| 频道 | 配置方式 | 说明 |
|---|---|---|
| Telegram | Bot token | 适合个人移动端 bot |
| 飞书 / Lark | App credentials | 企业聊天和富卡片 |
| Discord | Bot token | Server channel 和 DM |
| Slack | Bot token + Socket Mode app token | Workspace 消息和 `/va` 命令 |
| 微信 | OpenClaw-compatible QR login | 个人微信 bridge |
| 钉钉 | Stream API credentials | 企业聊天 |
| 企业微信 | WebSocket bot credentials | 企业微信流程 |
| QQ Bot | App ID 和 token | QQ guild bot |

## Runtime 模型

1. VibeAround 把 plugin 作为 subprocess 启动。
2. Host 和 plugin 通过 stdio JSON-RPC 通信。
3. Plugin 接收平台事件，并把 prompt 转发给 VibeAround。
4. VibeAround 把 prompt 路由到选中的本地 agent/session。
5. Plugin 把 agent 输出渲染回消息平台。

## 输出渲染

Plugin 会根据平台能力适配：

- 文本块
- thinking blocks，取决于 verbosity
- tool-use blocks，取决于 verbosity
- 平台支持时的附件或文件
- streaming edit 或 send-only 消息

## 安装

桌面应用可以在 onboarding 或 Settings 中安装频道插件。开发 checkout 也可以从 `src/plugins/<name>` 运行。

用户安装路径：

```text
~/.vibearound/plugins/<plugin-id>/
```

## 命令

常见命令：

```text
/new
/switch codex
/switch claude
/handover
/pickup <code>
/profile
/agent
```

Slack 使用 `/va` 前缀：

```text
/va switch codex
/va handover
```

## 安全

频道不会把执行环境搬到消息平台。它们只把 prompt 转发到本地 VibeAround runtime。Agent 仍然运行在用户电脑上，权限也来自本地环境。

凭证配置见 [频道配置](Channel-Configuration-CN)。
