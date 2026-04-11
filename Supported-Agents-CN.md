# 支持的 Agent

VibeAround 支持七种编程 Agent。所有 Agent 都通过 [ACP（Agent Client Protocol）](https://agentclientprotocol.com/) 在 stdio 上通信。

## Agent 列表

| Agent | 安装方式 | 会话交接 | 状态 |
|---|---|---|---|
| Claude Code | npm（自动安装） | 支持 | 可用 |
| Gemini CLI | npm（自动安装） | 支持 | 可用 |
| Codex CLI | npm（自动安装） | 支持 | 可用 |
| Cursor CLI | 用户自行安装 | 支持 | 可用 |
| Kiro CLI | 用户自行安装 | 支持 | 可用 |
| Qwen Code | 用户自行安装 | 支持 | 可用 |
| OpenCode | 用户自行安装 | 不支持 | 可用 |

## Agent 的启动方式

npm 类 Agent（Claude Code、Gemini CLI、Codex CLI）在首次使用时自动安装到 `~/.vibearound/plugins/`。运行时从 `node_modules/.bin/` 解析入口点并通过 `node` 执行。CLI 类 Agent（Cursor CLI、Kiro CLI、Qwen Code、OpenCode）需要用户自行安装，直接从 `PATH` 调用。

所有子进程都会接收从登录 shell 探测到的增强环境变量，确保 API 密钥、NVM 路径及其他 shell 配置变量在从 Finder 或开始菜单启动应用时也可用。

每个 Agent 通过 `StdioAcpProvider` 启动，其过程如下：

1. 从 `agents.json` 解析 Agent 配置。
2. 对于 npm 类 Agent：检查 `~/.vibearound/plugins/node_modules/.bin/` 中是否存在已安装的二进制文件；若缺失则通过 `npm install` 自动安装。
3. 使用 `resolve_workspace()` 解析工作区目录。
4. 将 Agent 作为子进程启动，stdin/stdout 连接用于 JSON-RPC 2.0 通信。
5. 创建 `ACPPod` 来保存 Agent 的会话级状态。

## Agent 切换

活跃 Agent 可以按会话从任意界面切换：

- **IM 频道**：`/switch claude`、`/switch codex`、`/switch gemini`、`/switch cursor`、`/switch kiro`、`/switch qwen`、`/switch opencode`
- **Web 仪表盘**：聊天视图中的 Agent 选择器
- **默认 Agent**：在 `settings.json` 中配置

切换会终止当前 Agent 桥接，并在下一次提示时启动新 Agent。

## 会话交接

会话交接允许你将编程会话从 Agent CLI 转移到任意 IM 频道：

1. 在 Agent CLI 中调用 `vibearound` 技能（例如在 Claude Code 中输入 `/vibearound handover`）
2. Agent 读取你的会话 ID 并调用 VibeAround MCP 工具 `prepare_handover`
3. 你会得到一个 `/pickup <agent> <session-id>` 命令，在任意 IM 聊天中发送
4. IM 频道以完整上下文恢复会话

> 会话交接支持 **Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI 和 Qwen Code**。OpenCode 不支持会话交接。

## 技能与 MCP 自动集成（v0.3.0）

启动时，VibeAround 会将其 MCP 服务器端点同步到每个已启用 Agent 的配置中。每个 Agent 部署三个技能：

| 技能 | 用途 |
|---|---|
| `vibearound` | 会话交接和工作区命令 |
| `va-preview` | 启动开发服务器实时预览（返回可分享的 URL） |
| `va-md-preview` | 启动 Markdown 文件预览（返回可分享的 URL） |

### Agent 可用的 MCP 工具

| 工具 | 描述 |
|---|---|
| `prepare_handover` | 导出会话以便在 IM 中接续 |
| `register_workspace` | 注册工作区目录 |
| `preview` | 启动开发服务器实时预览（返回可分享的 URL） |
| `md_preview` | 启动 Markdown 文件预览（返回可分享的 URL） |

### 各 Agent 的集成路径

| Agent | MCP 配置位置 | 技能文件 |
|---|---|---|
| Claude Code | `~/.claude/settings.json` | `~/.claude/skills/{skill_name}/SKILL.md` |
| Gemini CLI | `~/.gemini/settings.json` | -- |
| Cursor CLI | `.cursor/rules/*.mdc` | -- |
| Kiro CLI | `.kiro/rules/*.md` | -- |

集成逻辑位于 `src/core/src/agent_integrations.rs`。

### 认证

MCP URL 通过查询参数包含 bearer token（`?token=<hex>`），因为 MCP 客户端无法注入 HTTP 头。

### 生命周期

集成携带 `metadata: vibearound` 字段用于版本追踪。它们会：
- 每次应用启动时为已启用的 Agent **安装**
- 当 Agent 在引导过程中被禁用时**移除**
- 应用版本变更时**自动更新**

## 默认 Agent 配置

在 `~/.vibearound/settings.json` 中：

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "gemini", "codex", "cursor", "kiro", "qwen", "opencode"]
}
```

- `default_agent` -- 未指定特定 Agent 时使用的 Agent。
- `enabled_agents` -- 可供选择的 Agent 列表。

## 相关页面

- [架构](Architecture)
- [运行语义](Operational-Semantics)
- [安装指南](Setup-Guide)
