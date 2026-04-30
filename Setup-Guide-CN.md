# 安装与运行指南

## 安装方式

按你的使用方式选择：

- **桌面用户** — 从 [Releases 页面](https://github.com/jazzenchen/VibeAround/releases) 下载对应系统的预编译包。
- **源码开发** — 安装 Rust、Bun、Node.js，然后从 `src/` 启动 Tauri 开发栈。
- **插件开发** — 还需要对应频道插件仓库与 npm SDK。

当前预编译包覆盖：

| 系统 | 包 | 说明 |
|---|---|---|
| macOS | DMG | Apple Silicon 版本 |
| Windows | x64 setup / MSI | 安装桌面应用 |
| Linux / Ubuntu | x64 AppImage / deb | AppImage 可直接运行，deb 走系统包管理器安装 |

每个 Agent 仍然需要自己的 CLI 凭证或登录态。VibeAround 可以按需安装部分 ACP adapter，但不替代各厂商的认证。

## 运行环境

使用预编译 App 时：

- **推荐 Node.js 24 LTS** — 频道插件与 npm 安装的 ACP adapter 会用到；Node 20+ 可能仍可工作，但当前文档目标是 24。
- **Agent CLI / 登录态** — 按你要使用的 Agent 准备，见 [支持的 Agent](Supported-Agents-CN)。
- **频道凭证** — 按 IM 平台准备 Bot Token、应用凭证或二维码登录。

源码开发需要：

| 依赖 | 版本 | 说明 |
|---|---|---|
| Rust | 1.82+ | 编译 `core`、`server` 与 Tauri 外壳 |
| Bun | 1.3+ | 运行 JS workspace 与 Vite 构建 |
| Node.js | 推荐 24 LTS | 提供 `node` 与 `npm` 给插件和 ACP 安装流程 |

macOS 还需要执行一次 `xcode-select --install`。Linux 需要安装发行版对应的 WebKitGTK/Tauri 系统依赖。

## 安装预编译包

### macOS

从 Releases 页面下载最新 DMG，打开后将 VibeAround 拖入 `/Applications`。首次启动会打开引导向导。

### Windows

从 Releases 页面下载 setup 可执行文件或 MSI 并运行。首次启动会打开引导向导。

### Linux / Ubuntu

任选一种包：

```bash
chmod +x VibeAround_*_amd64.AppImage
./VibeAround_*_amd64.AppImage
```

或：

```bash
sudo apt install ./VibeAround_*_amd64.deb
```

## 从源码运行

```bash
cd src
bun install
bun run dev
```

`bun run dev` 会以开发模式启动 Tauri 桌面应用。桌面 UI 由 Vite 承载，Rust daemon 默认监听 `http://127.0.0.1:12358`。

如果正在开发浏览器 Web 控制台，另开一个终端启动：

```bash
cd src
bun run web:dev
```

然后打开 `http://127.0.0.1:5180/va/`。`5180` 只是 Web Vite 开发端口，它会把 API 与 WebSocket 代理到 `12358` 后端。

源码构建与打包细节见 [构建与打包](Build-and-Packaging-CN)。

## 首次引导

首次启动桌面应用时，会自动进入引导向导：

1. **Quick Launch** — 选择启用的 Agent、默认 Agent，并可选创建第三方 API profile。
2. **频道** — 配置要激活的 IM 插件：Telegram、飞书/Lark、Discord、Slack、微信、钉钉、企业微信、QQ 频道。
3. **隧道** — 选择 ngrok、localtunnel、Cloudflare 或 "None"。隧道会把 Web 控制台和预览暴露到 localhost 之外。
4. **确认** — 安装所需的 Agent 集成、频道插件、MCP 配置与 Skill。

引导完成后，桌面应用会启动已配置服务。**Launch** 用于 CLI 启动与 API profile，**Status** 查看运行状态，**Previews** 查看活跃预览链接，**Workspaces** 管理项目路径。

## 保护公网 URL

本地浏览器访问 `localhost`、`127.0.0.1`、`::1` 不需要配对。启用隧道后，公网 Web 控制台与预览 URL 由配对码保护。首次公网访问时浏览器会显示 6 位配对码，将 `/pair <code>` 发送到任意已连接 IM 即可授权该浏览器。完整流程见 [认证与访问控制](Authentication-CN)。

## 安装后的配置

所有运行时配置位于 `~/.vibearound/settings.json`。桌面应用会写入这个文件，你也可以直接编辑。

### 频道

频道插件会从两个位置被发现：

1. **开发插件** — `src/plugins/<name>/`，当你把插件仓库 checkout 到本地时使用
2. **用户插件** — `~/.vibearound/plugins/<name>/`，由引导安装或手动添加

每个插件目录包含 `plugin.json` 清单和 `dist/main.js` 入口。插件通过 stdio 上的 ACP（JSON-RPC 2.0）与宿主通信。

插件源码仓库位于 GitHub `jazzenchen/` 组织下，公共 SDK 发布为 [@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)。

### Quick Launch profiles

已保存的 profile 位于 `~/.vibearound/profiles/<id>.json`。profile 存储 provider 信息、认证方式、凭证、模型/base URL 覆盖。启动偏好位于 `~/.vibearound/launcher.json`；渲染后的 profile 状态写入 `~/.vibearound/profile-state/`。

### 工作空间

`workspaces` 数组是项目路径列表，`default_workspace`（如果设置）会作为启动/会话工作目录。为空时，VibeAround 使用 `~/.vibearound/workspaces/`。可在桌面应用的 **工作空间** 页签管理。

### 隧道

在 `settings.json` 中设置 `tunnel.provider`，可选值：`"none"`、`"localtunnel"`、`"ngrok"`、`"cloudflare"`。详见 [隧道配置](Tunnel-Configuration-CN)。

### settings.json 示例

```json
{
  "default_agent": "claude",
  "enabled_agents": ["claude", "codex", "cursor", "gemini", "kiro", "qwen-code", "opencode"],
  "default_profiles": {
    "codex": "openrouter-main"
  },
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
