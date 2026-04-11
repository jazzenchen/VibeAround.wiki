# 常见问题与故障排除

## 常见问题

### 插件未找到 / Channel 启动失败

**症状**：Channel 已在 settings.json 中配置，但插件未启动，或出现文件缺失的错误。

**原因**：Channel 插件路径是硬编码的。运行时期望构建好的插件位于 `~/.vibearound/plugins/<channel-name>/dist/main.js`。

**解决方法**：
1. 确认插件目录存在：`ls ~/.vibearound/plugins/<channel-name>/dist/main.js`
2. 如果缺失，从源码构建插件：
   ```bash
   cd src/plugins/<channel-name>
   bun install
   bun run build
   ```
3. 将构建好的插件复制或软链接到预期路径
4. 重启 VibeAround

### 端口已被占用（12358）

**症状**：VibeAround 启动失败，报错端口 12358 已被占用。

**原因**：另一个 VibeAround 实例已在运行，或有其他进程占用了该端口。

**解决方法**：
1. VibeAround 有重复实例检测功能，如果已有实例在运行应该会自动退出。如果没有，检查残留进程：
   ```bash
   lsof -i :12358
   ```
2. 终止占用端口的进程：
   ```bash
   kill <PID>
   ```
3. 重启 VibeAround

### WhatsApp 配对无法完成

**症状**：WhatsApp 插件启动并显示了配对码，但设备关联始终无法完成。

**原因**：这是 Baileys v7 的已知上游问题。当前版本中设备关联协议存在缺陷。

**状态**：跟踪于 [WhiskeySockets/Baileys#2422](https://github.com/WhiskeySockets/Baileys/issues/2422)。VibeAround 插件代码已完成，上游修复后即可正常工作。目前没有替代方案。

### 隧道 URL 任何人都可以访问

**症状**：任何拥有隧道 URL 的人都可以访问你的 VibeAround 仪表盘。

**缓解措施**：VibeAround 在所有 HTTP、WebSocket 和 MCP 端点上使用 bearer-token 认证。每次守护进程启动时生成一个 32 字节的令牌，存储在 `~/.vibearound/auth.json`（0600 权限）中。令牌自动注入到 Agent MCP 配置和 Web 仪表盘的初始加载 URL 中。这可以防止 DNS 重绑定攻击和未授权的跨域请求。

**额外加固**：
- 使用 Cloudflare Tunnel 配合 Cloudflare Access 添加额外的认证层
- 避免公开分享你的隧道 URL
- 如果只需要本地访问，在 settings.json 中将隧道提供商设为 `"none"`

### Agent 未找到或无法工作

**症状**：Agent 已列在 `enabled_agents` 中，但选择后无法工作。

**解决方法**：
1. npm 类 Agent（Claude Code、Gemini CLI、Codex CLI）首次使用时自动安装——检查终端是否有安装错误
2. CLI 类 Agent 需要手动安装并确保在 PATH 中可用：
   - Cursor CLI：`cursor-agent --version`
   - Kiro CLI：`kiro-cli --version`
   - Qwen Code：`qwen --version`
   - OpenCode：`opencode --version`
3. 检查 Agent 是否包含在 settings.json 的 `enabled_agents` 中
4. 尝试切换到该 Agent 并检查终端输出的错误信息

### 重启后会话丢失

**症状**：重启 VibeAround 后所有 Agent 对话都消失了。

**原因**：会话持久化尚未实现。Agent 会话保存在内存中，进程退出时会丢失。

**状态**：这是一个已知限制。会话持久化计划在未来版本中实现。

### 配置更改未生效

**症状**：你修改了 settings.json，但运行中的系统没有反映更改。

**解决方法**：
- 大多数配置更改需要重启 VibeAround
- 问问自己：更改影响的是运行时启动项（Agent、Channel、隧道）还是会话级别的设置？
- Channel 的更改始终需要重启，因为插件是在启动时生成的
- 桌面应用的设置 UI 会立即写入更改，但运行时可能需要重启才能生效

### Web 聊天连接正常但 Agent 行为异常

检查：
- 问题是关于全局默认 Agent 还是当前会话的活跃 Agent？
- 是否通过命令或选择器为该会话切换了 Agent？
- 目标 Agent 是否在配置中已启用？

注意：
- 更改默认 Agent 影响的是未来新会话的初始化
- 切换活跃 Agent 只影响当前会话

### Discord 机器人不响应

**解决方法**：
1. 确认机器人已被邀请到服务器且拥有正确权限（发送消息、读取消息历史、嵌入链接）
2. 确认在 Discord Developer Portal 的应用 Bot 设置中已启用 **Message Content Intent**
3. 机器人仅在被 **@提及** 时才会回复——不会回复所有消息
4. 检查 settings.json 中的 bot token 是否正确且未被重置

### 飞书机器人无法接收消息

**解决方法**：
1. 确认已在飞书开放平台配置了事件订阅
2. 检查 App ID 和 App Secret 与 settings.json 中的是否一致
3. 确保机器人已被添加到相关群组或已启用单聊
4. 确认事件回调 URL 可达（你可能需要隧道）

### 通过聊天切换工作区

**症状**：你想在聊天界面中切换工作区。

**状态**：`/workspaces` 聊天命令尚未实现。工作区可以通过桌面应用的工作区标签页（通过 UI 顶部的 "VibeAround | Workspaces" 切换）或直接编辑 settings.json 来管理。

### 实时预览无法加载

**症状**：Agent 调用了 `preview` 或 `md_preview`，但预览 URL 显示错误或空白页面。

**解决方法**：
1. **开发服务器未运行** — `preview` 工具代理到 localhost 上运行的开发服务器。确保在调用预览之前已启动开发服务器。
2. **端口被拒绝** — VibeAround 阻止预览代理到敏感端口（22、25、3306、5432、6379、27017 等）。如果 Agent 的开发服务器运行在这些端口上，请更换到其他端口。
3. **IPv4 与 IPv6** — 代理先尝试 `127.0.0.1`，然后回退到 `[::1]`。两者都应该自动工作。如果都不行，请检查开发服务器是否确实绑定在回环地址上。
4. **预览已过期** — 预览 URL 在 5 分钟后过期。请从 Agent 请求新的预览。
5. **Markdown 文件未找到** — 对于 `md_preview`，检查文件路径是否正确且文件存在于磁盘上。

### 斜杠命令不工作

**症状**：你输入了斜杠命令但未被识别。

**状态**：斜杠命令支持有限。目前仅实现了 `/help`。更多斜杠命令已在规划中。

## 已知限制汇总

| 限制 | 详情 |
|---|---|
| WhatsApp 不可用 | Baileys v7 设备关联的上游 bug |
| 无工作区切换命令 | 仅桌面 UI 支持；`/workspaces` 未实现 |
| 无会话持久化 | 重启后会话丢失 |
| 斜杠命令有限 | 仅支持 `/help` |
| 仅 Apple Silicon | 发布的 DMG 仅支持 aarch64；Intel Mac 需从源码构建 |

## 相关页面

- [Channel 插件](Channel-Plugins)
- [Channel 配置](Channel-Configuration)
- [配置模型](Configuration-Model)
- [隧道配置](Tunnel-Configuration)
- [架构](Architecture)
- [支持的 Agent](Supported-Agents)
