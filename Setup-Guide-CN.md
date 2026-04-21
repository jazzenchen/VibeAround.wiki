# 安装与运行指南

## 环境要求

| 依赖 | 最低版本 | 说明 |
|---|---|---|
| Rust | 1.82+ | 编译 Rust 核心服务与桌面外壳 |
| Node.js | 20+ | 运行频道插件，并提供 `npm` 用于安装插件 |
| Bun | 1.3+ | Web UI 构建与插件开发脚本 |

macOS 还需要执行一次 `xcode-select --install`。

若尚未安装，请参考各自官网的安装指引：[Rust](https://rust-lang.org/tools/install/)、[Bun](https://bun.com/)、[Node.js](https://nodejs.org/en/download/)。

启用的每个 Agent 都需要对应的 CLI。通过 npm 分发的 Agent（Claude Code、Codex、Qwen Code、Kiro CLI）在首次使用时会自动安装。完整列表和调用方式见 [支持的 Agent](Supported-Agents-CN)。

## 安装

### 使用预编译 DMG（macOS）

从 [Releases 页面](https://github.com/jazzenchen/VibeAround/releases) 下载最新的 DMG，将应用拖入 `/Applications`。首次启动会打开引导向导。

### 从源码构建（macOS / Linux / Windows）

```bash
cd src
bun install
bun run prebuild
bun run dev
```

这会编译 Rust 核心、构建 Web UI、构建内置频道插件，并以开发模式启动 Tauri 桌面应用。

目前预编译版本仅 macOS 提供。Linux 和 Windows 用户仍可从源码构建 — 欢迎贡献跨平台 CI。

打包、发布与插件构建的详细信息见 [构建与打包](Build-and-Packaging-CN)。

## 首次引导

首次启动桌面应用时，会自动进入引导向导：

1. **Agents** — 选择要启用的 Agent 和默认 Agent。候选项：Claude Code、Gemini CLI、Codex CLI、Cursor CLI、Kiro CLI、Qwen Code、OpenCode。
2. **频道** — 配置要激活的 IM 频道插件（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ 频道）。每个频道有各自的鉴权方式（Bot Token、应用凭证、二维码登录）。
3. **隧道** — 选择一个隧道后端（ngrok、localtunnel、Cloudflare）让 Web Terminal 和实时预览可以从手机或任意浏览器访问，或选择 "None" 仅保留本地访问。
4. **工作空间** — 默认工作空间会自动创建在 `~/.vibearound/workspaces/{agent}-default`。之后可在工作空间页签添加自定义路径。

引导完成后，桌面应用会切到 Services 页签并启动所有已配置的服务。

## 保护公网 URL

启用隧道后，Web Terminal 与实时预览的 URL 由配对码保护。首次访问时浏览器会显示一个 6 位配对码，将 `/pair <code>` 发送到任意已连接的 IM 即可完成授权。完整流程见 [认证与访问控制](Authentication-CN)。

## 安装后的配置

所有运行时配置位于 `~/.vibearound/settings.json`。桌面应用会写入这个文件，你也可以直接编辑。

### 频道

频道插件会从两个位置被发现：

1. **内置插件** — `src/plugins/<name>/`（随仓库分发）
2. **用户插件** — `~/.vibearound/plugins/<name>/`（通过引导或手动安装）

每个插件目录包含 `plugin.json` 清单和 `dist/main.js` 入口。插件通过 stdio 上的 ACP（JSON-RPC 2.0）与宿主通信。

插件源码仓库位于 GitHub `jazzenchen/` 组织下，公共 SDK 发布为 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)。

### 工作空间

`workspaces` 数组是项目路径列表，`default_workspace`（如果设置）会覆盖每个 Agent 的默认路径。可在桌面应用的 **工作空间** 页签管理。

### 隧道

在 `settings.json` 中设置 `tunnel.provider`，可选值：`"none"`、`"localtunnel"`、`"ngrok"`、`"cloudflare"`。详见 [隧道配置](Tunnel-Configuration-CN)。

### settings.json 示例

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "workspaces": ["/path/to/your/project"],
  "default_workspace": "",
  "channels": {
    "telegram": { "bot_token": "..." },
    "feishu": { "app_id": "...", "app_secret": "..." },
    "discord": { "bot_token": "..." },
    "slack": { "bot_token": "...", "app_token": "..." }
  },
  "tunnel": {
    "provider": "cloudflare",
    "cloudflare": { "tunnel_token": "...", "hostname": "..." }
  }
}
```

## 相关页面

- [架构说明](Architecture-CN)
- [支持的 Agent](Supported-Agents-CN)
- [频道插件](Channel-Plugins-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [构建与打包](Build-and-Packaging-CN)
