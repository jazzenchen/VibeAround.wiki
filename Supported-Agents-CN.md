# 支持的 Agent

Agent 是 VibeAround 启动或接入的本地编程 CLI。

| Agent | 直连启动 | Resume | Profile 路由 | 说明 |
|---|---:|---:|---:|---|
| Claude Code | 支持 | 支持 | 支持 | 原生 Claude 登录态或 Anthropic Messages bridge |
| Codex CLI | 支持 | 支持 | 支持 | 原生登录态或 OpenAI Responses bridge |
| Pi | 支持 | 支持 | 支持 | 使用 Pi agent 集成和可用的 profile route |
| Gemini CLI | 支持 | 支持 | 支持 | 原生 Gemini 或 Gemini API profile |
| OpenCode | 支持 | 部分支持 | 支持 | 优先走 OpenAI-compatible route |
| Cursor CLI | 支持 | 支持 | 不支持 | Direct CLI mode |
| Kiro CLI | 支持 | 支持 | 不支持 | Direct CLI mode |
| Qwen Code | 支持 | 支持 | 不支持 | Direct CLI mode |

## Direct 与 Profile Launch

**Direct** 使用 Agent 自己的登录态和配置。如果你已经登录过 CLI，这是最稳的默认方式。

**Profile launch** 使用保存好的 provider profile。根据 Agent 和 Provider 的组合，VibeAround 会直接传 provider 配置，或者启动本地 API bridge endpoint 并让 Agent 连到这个本地 endpoint。

## Resume

Launch 的 Session 下拉里第一个选项是 **New session**。选择它表示新开会话。选择历史 session 时，会在 Agent 支持的情况下走 resume 逻辑。

## Handover

Handover 让终端/web session 可以转到 IM 频道继续，也可以让 IM session 指回一个本地 workspace。

常见命令：

```text
/handover
/pickup <code>
/switch codex
/switch claude
```

Slack 会占用 slash command，所以 Slack 使用 `/va ...` 风格命令。

## Skills 与 MCP 注入

当 Agent 支持全局配置时，VibeAround 可以注入：

- VibeAround MCP endpoint
- preview helpers
- handover helpers
- web/dashboard helpers

具体写入哪个文件取决于 Agent 自己的配置模型。
