# 支持的 Agent

VibeAround 支持 7 个编程 Agent，全部通过 [ACP (Agent Client Protocol)](https://agentclientprotocol.com/) 在 stdio 上通信。

## Agent 矩阵

| Agent | ACP 传输 | 会话接力 | 安装行为 | 状态 |
|---|---|---|---|---|
| Claude Code | npm ACP adapter `@agentclientprotocol/claude-agent-acp` | ✅ | ACP adapter 自动安装；Claude 登录仍需用户完成 | 可用 |
| Gemini CLI | `gemini --experimental-acp` | ✅ | 需自行安装 Gemini CLI | 可用 |
| Codex CLI | npm ACP adapter `@zed-industries/codex-acp` | ✅ | ACP adapter 自动安装；Codex 登录仍需用户完成 | 可用 |
| Cursor CLI | `cursor-agent acp` | ✅ | 缺失时可执行注册的安装命令 | 可用 |
| Kiro CLI | `kiro-cli acp` | ✅ | 缺失时可执行注册的安装命令 | 可用 |
| Qwen Code | `qwen --acp` | ✅ | 需自行安装 Qwen Code | 可用 |
| OpenCode | `opencode acp` | ❌ | 需自行安装 OpenCode | 可用 |

**安装行为** — VibeAround 可以按需安装 ACP adapter 或执行注册的安装命令，但每个 Agent 自己的账号、登录态、Token 仍归该 Agent 管理。

**会话接力** — 指 Agent 的会话 ID 能否被导出并在另一入口恢复。机制详见 [运行语义](Operational-Semantics-CN)。

## Agent 启动流程

所有 Agent 都由 `StdioAcpProvider` 启动，流程：

1. 从 Agent 注册表中解析出该 Agent 的配置。
2. 如果是 npm 分发的 ACP adapter，检查 `~/.vibearound/plugins/node_modules/.bin/`，缺失则自动执行 `npm install`。
3. 通过 `resolve_workspace(agent_kind)` 解析工作空间。
4. 以子进程方式启动 Agent，stdin/stdout 连接到 ACP（JSON-RPC 2.0）。
5. 在 ACP hub 中创建 `ACPPod` 以持有该路由的状态。

所有子进程都会继承从登录 Shell 探测到的丰富环境变量，因此即使从 Finder 或开始菜单启动应用，API Key、NVM 路径、Shell profile 中的其他变量也能正常可用。

## 切换 Agent

任何入口都可以为当前会话切换 Agent：

- **IM 频道 / Web 聊天**：`/switch claude`、`/switch codex`、`/switch cursor`、`/switch gemini`、`/switch kiro`、`/switch qwen-code`、`/switch opencode`
- **默认 Agent**：在 `settings.json` 中配置

`/switch` 会终止当前 Agent 桥接进程，并在下一条 Prompt 时启动新 Agent。新 Agent 以全新上下文启动，旧会话内容不会传递。

## 会话接力

会话接力让你把同一个编程会话在终端 Agent 和 IM 频道之间来回迁移：

1. 在终端执行 `/handover`（或对支持 Skill 的 Agent 执行 `/vibearound handover`）。
2. Agent 输出一个 2 分钟内有效的 `/pickup <code>` 令牌。
3. 把 `/pickup <code>` 粘贴到任意已连接的 IM 频道，即可带着完整上下文继续。
4. 在 IM 中再次执行 `/handover`，会话即可回到终端。

支持 Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI 与 Qwen Code。OpenCode 目前未暴露可恢复的会话句柄。

## Agent 集成

当某个 Agent 在引导中被启用后，VibeAround 会向该 Agent 的全局配置注入两项集成：

| 集成 | 作用 |
|---|---|
| MCP 端点 | 向 Agent 暴露 VibeAround 工具（会话接力、会话查询、预览启动等） |
| Skill 文件 | 向支持 `SKILL.md` 的 Agent 添加 `/vibearound handover` 技能 |

集成会在每次启动时为已启用 Agent 写入，禁用后移除，VibeAround 版本变更时自动更新。集成记录带有 `metadata: vibearound` 字段用于版本跟踪。

### 注入的 Skill

| Skill | 用途 |
|---|---|
| `vibearound` | 会话接力与工作空间命令 |
| `va-session` | 为预览/接力辅助流程解析当前 session ID |
| `va-preview` | 启动 dev server 的实时预览（返回可分享 URL） |
| `va-md-preview` | 启动 Markdown 文件预览（返回可分享 URL） |

### 暴露给 Agent 的 MCP 工具

| 工具 | 说明 |
|---|---|
| `get_session_id` | 根据 channel/chat 元数据解析当前 VibeAround session ID |
| `prepare_handover` | 导出会话以便在 IM 中 pickup |
| `register_workspace` | 注册一个工作空间目录 |
| `preview` | 启动 dev server 的实时预览（返回可分享 URL） |
| `md_preview` | 启动 Markdown 文件预览（返回可分享 URL） |

### 每个 Agent 的集成路径

| Agent | MCP 配置 | Skill 文件 |
|---|---|---|
| Claude Code | `~/.claude.json` 与 legacy `~/.claude/settings.json` | `~/.claude/skills/vibearound/SKILL.md` |
| Gemini CLI | `~/.gemini/settings.json` | `~/.gemini/skills/vibearound/SKILL.md` |
| Codex CLI | `~/.codex/config.toml` | `~/.codex/skills/vibearound/SKILL.md` |
| Cursor CLI | `~/.cursor/mcp.json` | `~/.cursor/rules/vibearound.mdc` |
| Kiro CLI | `~/.kiro/settings/mcp.json` | `~/.kiro/steering/vibearound.md` |
| Qwen Code | `~/.qwen/settings.json` | `~/.qwen/skills/vibearound/SKILL.md` |
| OpenCode | — | — |

## 默认 Agent 配置

在 `~/.vibearound/settings.json` 中：

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"]
}
```

- `default_agent` — 当入口未指定 Agent 时使用。
- `enabled_agents` — 可用于 `/switch` 与选择器的 Agent 列表。合法值：`claude`、`codex`、`cursor`、`gemini`、`kiro`、`qwen-code`、`opencode`。

## 相关页面

- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [安装指南](Setup-Guide-CN)
