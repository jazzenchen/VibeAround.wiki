# 常见问题与故障排除

## 常见问题

### 插件未找到 / 频道启动失败

**现象**：`settings.json` 中已配置频道，但插件未启动或报错找不到文件。

**原因**：Runtime 期望插件入口位于 `src/plugins/<channel>/dist/main.js`（内置）或 `~/.vibearound/plugins/<channel>/dist/main.js`（用户安装）。

**修复**：

1. 确认以上入口是否存在：`ls ~/.vibearound/plugins/<channel>/dist/main.js`
2. 若缺失且是内置插件，重新执行主 prebuild 或在插件目录构建：
   ```bash
   cd src/plugins/<channel>
   bun install
   bun run build
   ```
3. 若是引导安装的插件缺失，重新运行引导向导 — 其中的安装步骤会从 npm 拉取。
4. 重启 VibeAround。

### 12358 端口被占用

**现象**：VibeAround 启动时报 12358 端口被占用。

**原因**：已有 VibeAround 实例在运行，或其他进程占用了该端口。

**修复**：

1. VibeAround 有重复实例检测，正常会自动退出；如果没退出，查找残留进程：
   ```bash
   lsof -i :12358
   ```
2. 结束该进程：
   ```bash
   kill <PID>
   ```
3. 重新启动 VibeAround。

### Web Terminal / 预览 URL 每次都要求配对码

**现象**：打开隧道 URL 时总是进入配对页。

**原因**：`va_owner` cookie 被清掉了 — 最常见是因为你在本地 URL（`127.0.0.1:12358`）和隧道 URL 之间切换，或浏览器主动清了站点数据。

**修复**：每个 origin（本地 vs 隧道）都需单独配对一次。确认浏览器未被扩展或隐私模式清空 cookie。详见 [认证与访问控制](Authentication-CN)。

### `/pair <code>` 没能授权浏览器

1. `/pair` 是否在配对码显示后 1 分钟内发出？配对码有时效。
2. IM 中是否看到确认回复？若没有，命令根本没到 Runtime — 检查频道是否连通。
3. 使用的是最新的配对码吗？刷新浏览器会生成新码，只有最新的一条有效。

### Agent 切换后上下文没有保留

**这是预期行为**。`/switch` 会启动全新的 Agent 桥接，不会在异构 CLI 之间翻译对话历史。如需连续性，使用 `/handover` / `/pickup` 把 **同一个** Agent 会话迁移到另一入口。

### WhatsApp 配对无法完成

**现象**：WhatsApp 插件启动并显示配对码，但设备绑定一直不完成。

**原因**：Baileys v7 上游 Bug。

**状态**：跟踪于 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。暂无 workaround，插件代码已就绪等待上游修复。

### Agent 找不到或不工作

**现象**：`enabled_agents` 中列出了某 Agent，但选中后无法使用。

**修复**：

1. 确认该 Agent 的 CLI 可用或可自动安装：
   - npm 分发（Claude Code、Codex、Kiro、Qwen Code）：首次使用自动 `npm install`
   - 原生（Gemini CLI、Cursor CLI、OpenCode）：按厂商官方指引安装
2. 检查 `enabled_agents` 中的键是否正确（`claude`、`codex`、`cursor`、`gemini`、`kiro`、`qwen-code`、`opencode`）
3. 尝试切换到该 Agent，查看 Services 页签或终端日志中的错误

### 重启后会话丢失

**现象**：VibeAround 重启后所有 Agent 对话消失。

**原因**：会话持久化尚未实现，Agent 会话在内存中，进程退出即丢失。

**状态**：已知限制，持久化在规划中。

**临时办法**：主动重启前先 `/handover` 拿到 pickup code，重启后 `/pickup <code>` 恢复。

### 配置更改没生效

**现象**：改了 `settings.json`，Runtime 仍按旧行为运行。

**修复**：

- 大多数配置更改需要重启。
- 频道变更一定需要重启，因为插件在启动时被拉起。
- 隧道变更可在 Services 页签重应用，无需完整重启。
- 桌面端设置 UI 写盘是即时的，但 Runtime 需要重新加载。

### Web 聊天连上了，但 Agent 行为不对

检查：

- 问题是在全局默认 Agent 上还是当前会话的活跃 Agent 上？
- 该会话是否通过 `/switch` 或选择器切换过 Agent？
- 目标 Agent 是否在配置中启用？

记住：

- 修改 `default_agent` 只影响后续新会话。
- `/switch` 只影响当前会话。

### Discord Bot 不响应

1. 确认 Bot 已被邀请到服务器并带有正确权限（`Send Messages`、`Read Message History`、`Embed Links`）。
2. 确认 Discord Developer Portal 中 **Message Content Intent** 已开启。
3. Bot 仅在被 **@ 提及** 时响应，不对所有消息响应。
4. 确认 `settings.json` 中的 Bot Token 正确且未被重置。

### 飞书 Bot 收不到消息

1. 确认飞书开放平台的事件订阅已配置。
2. 确认 App ID 与 App Secret 与 `settings.json` 一致。
3. 确认 Bot 已加入目标群或私聊已启用。
4. 确认事件回调 URL 可达（可能需要隧道）。

### Slack Bot 不响应

1. 确认 Slack 应用启用了 Socket Mode。
2. 确认 `settings.json` 中同时有 App Token（`xapp-`）和 Bot Token（`xoxb-`）。
3. Slack 会拦截 `/`，请使用 `/va` 或 `/vibearound` 作为命令前缀。
4. 确认 `/va` 已在 Slack 应用后台注册为斜杠命令。

### 从聊天界面切换工作空间

**现象**：希望从聊天中切工作空间。

**状态**：`/workspaces` 聊天命令尚未实现。请通过桌面端的工作空间页签管理，或直接编辑 `settings.json`。

### 斜杠命令没反应

1. 该命令是 [系统命令](Operational-Semantics-CN#斜杠命令) 还是 `/agent <command>`？
2. 在 Slack 中是否使用了 `/va` 或 `/vibearound` 前缀？
3. Agent 原生命令需要通过 `available_commands_update` 发现 — 若 Agent 还没上报过，可以先执行 `/help`。

## 已知限制总览

| 限制 | 详情 |
|---|---|
| WhatsApp 被上游阻塞 | Baileys v7 设备配对 Bug |
| 预编译版本仅 macOS | Linux / Windows 需从源码构建，欢迎贡献 CI |
| 会话不持久化 | VibeAround 重启后丢失 |
| 切换 Agent 会重置上下文 | 有意为之，若需连续性使用 `/handover` |
| `/workspaces` 命令 | 尚未实现，仅桌面 UI 可用 |
| 单 Token 撤销 | 尚未实现，可通过清空 `~/.vibearound/auth/` 全量撤销 |

## 相关页面

- [安装指南](Setup-Guide-CN)
- [频道插件](Channel-Plugins-CN)
- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [架构说明](Architecture-CN)
- [支持的 Agent](Supported-Agents-CN)
