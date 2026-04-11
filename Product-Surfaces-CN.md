# 产品界面

VibeAround 有意设计为多界面。同一个 Rust 运行时可从桌面应用、Web 仪表盘和 IM Channel 插件访问。每个界面针对不同的使用场景。

## 桌面应用（Tauri）

桌面应用是设置和运行时管理的主要控制界面。它有三个主要标签页：

### 引导标签页

首次启动时显示。引导用户完成：

- 选择要启用的 Agent 并选择默认 Agent
- 配置 Channel 插件（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ Bot）及其各自的认证流程
- 选择隧道提供商或选择 "None" 禁用隧道
- 检查工作区配置

### 服务标签页

引导完成后，这是默认视图。显示所有服务的运行状态：Agent、Channel 插件和隧道。每个服务显示其状态，可在此进行监控。

### 工作区标签页

管理 Agent 使用的工作区目录：

- 查看所有已配置的工作区（内置和用户添加的）
- 添加新的工作区路径
- 移除工作区
- 设置默认工作区

`settings.json` 中的 `workspaces` 数组和 `default_workspace` 字段通过此标签页更新。

### 系统托盘

桌面应用在系统托盘中放置图标，用于快速操作而无需打开完整窗口。

## Web 仪表盘

日常使用的主要工作空间，在 `http://127.0.0.1:12358` 上提供服务。

功能：

- **终端** -- 浏览器中的完整终端会话
- **Tmux 会话** -- tmux 风格的会话管理（详见 [Tmux 指南](Tmux-Guide)）
- **Agent 聊天** -- 与活跃 Agent 的交互式聊天，支持流式输出、工具使用展示和思考区块
- **Agent 切换** -- 在全部 7 个可用 Agent 之间按会话切换
- **实时预览** -- Agent 可生成预览页面，通过仪表盘访问：
  - *服务器预览*：Agent 调用 `preview` MCP 工具暴露本地开发服务器。仪表盘将其包装在 iframe 页面中，工具栏显示页面标题、端口号、倒计时和刷新按钮。反向代理将流量路由到 `localhost`。
  - *Markdown 预览*：Agent 调用 `md_preview` MCP 工具渲染 GitHub 风格的 Markdown 页面，工具栏显示标题、工作区和文件名、倒计时。
  - 预览 URL 在 5 分钟后过期。
  - 配置隧道后，预览 URL 可远程访问，包括从移动设备访问。
  - Agent 在构建 Web 应用或创建 Markdown 内容后会主动提供预览。

Web 仪表盘是配置远程访问时隧道提供商暴露的界面。

## IM Channel

IM Channel 提供从即时通讯平台远程访问 Agent 的能力。每个 Channel 都是使用 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk) 构建的独立 Node.js 插件。

### 插件模型

每个插件：

- 在 `jazzenchen/` 下有自己的 GitHub 仓库
- 通过 stdio 上的 ACP 与 Rust 宿主通信
- 使用 SDK 中的 `BlockRenderer` 将 Agent 输出转换为平台适配的消息
- 通过 `sendChain` 序列化消息投递以保证正确顺序
- 在 `plugin.json` 中声明其能力（消息编辑、交互式卡片、表情反应、媒体）

### 可用 Channel

| Channel | 认证方式 | 消息编辑 | 状态 |
|---|---|---|---|
| Telegram | Bot token | 支持（流式编辑） | 可用 |
| 飞书 / Lark | 应用凭证 | 支持（交互式卡片） | 可用 |
| Discord | Bot token | 支持（流式编辑） | 可用 |
| 微信 | 二维码登录 | 不支持（仅发送） | 可用 |
| WhatsApp | 配对码 | 不支持（仅发送） | 因 Baileys 上游问题被阻塞 |

### 能力

不同平台暴露不同的能力：

- **流式编辑** -- Telegram 和 Discord 在 Agent 流式输出时实时更新消息
- **交互式卡片** -- 飞书使用基于卡片的消息格式实现更丰富的展示
- **仅发送** -- 微信和 WhatsApp 发送完整消息，不支持实时编辑

## 移动端

Web 仪表盘是响应式的，可在移动浏览器上使用。通过隧道 URL 访问时，提供移动端友好的 Agent 聊天和终端会话界面。没有单独的原生移动应用。

## 相关页面

- [架构](Architecture)
- [Channel 插件](Channel-Plugins)
- [隧道配置](Tunnel-Configuration)
- [Tmux 指南](Tmux-Guide)
