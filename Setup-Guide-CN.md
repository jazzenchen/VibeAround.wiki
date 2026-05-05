# 安装与运行指南

## 安装方式

按你的使用方式选择：

- **桌面用户** — 从 [Releases 页面](https://github.com/jazzenchen/VibeAround/releases) 下载对应系统的预编译包。
- **源码开发** — 安装 Rust、Bun、Node.js，然后从 `src/` 启动 Tauri 开发栈。
- **插件开发** — 还需要对应频道插件仓库与 npm SDK。

当前预编译包覆盖：

| 系统 | 包 | 说明 |
|---|---|---|
| macOS | DMG | Apple Silicon 版本，已签名和 notarize |
| Windows | x64 setup / MSI / 免安装 ZIP | 安装包会注册桌面应用；ZIP 可解压后直接运行 |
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

从 Releases 页面下载 setup 可执行文件或 MSI 并运行。若不想安装，可以下载免安装 ZIP，解压后运行目录中的 `VibeAround.exe`。免安装 ZIP 也包含终端启动和 handover 流程会用到的 `vibearound-hook.exe` sidecar。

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

### v0.5.5 直接下载

| 平台 | 资产 |
|---|---|
| macOS Apple Silicon | [VibeAround_0.5.5_arm64.dmg](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_arm64.dmg) |
| Windows x64 setup | [VibeAround_0.5.5_x64-setup.exe](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64-setup.exe) |
| Windows x64 MSI | [VibeAround_0.5.5_x64_en-US.msi](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_x64_en-US.msi) |
| Windows 免安装 ZIP | [VibeAround-win-0.5.5-portable.zip](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround-win-0.5.5-portable.zip) |
| Linux AppImage | [VibeAround_0.5.5_amd64.AppImage](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.AppImage) |
| Linux deb | [VibeAround_0.5.5_amd64.deb](https://github.com/jazzenchen/VibeAround/releases/download/v0.5.5/VibeAround_0.5.5_amd64.deb) |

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

## 仅运行 server

VibeAround 可以不启动 Tauri 桌面应用，只运行 standalone server。这个模式适合 headless 机器、SSH 环境，或者希望直接维护配置文件的用户。

源码运行：

```bash
cd src
bun install
bun run web:build
bun run server:dev
```

standalone server 使用和桌面应用相同的 runtime。它会读取 `~/.vibearound/settings.json`，在 `http://127.0.0.1:12358/va/` 提供 Web 控制台，启动已配置的频道插件，并启动已配置的隧道后端。

手动模式需要自己处理：

1. 创建或编辑 `~/.vibearound/settings.json`。
2. 把启用的频道插件安装到 `~/.vibearound/plugins/<channel>/`。
3. 安装或登录要使用的 Agent CLI。
4. 如果希望 Agent 调用 VibeAround 的 preview、Markdown preview、workspace 注册或 handover 工具，手动把 MCP/skill 集成写入 Agent 配置。
5. 如果不使用 Agent Launch UI，但希望使用带 model profile 的 Agent Launch，手动创建 model profile JSON 文件。

### 最小 server-only 配置

```json
{
  "default_agent": "codex",
  "enabled_agents": ["codex", "claude"],
  "workspaces": ["/path/to/project"],
  "default_workspace": "/path/to/project",
  "channels": {},
  "tunnel": {
    "provider": "none"
  }
}
```

只为实际安装的插件添加 `channels` 配置。各频道字段见 [频道配置](Channel-Configuration-CN)。

### 手动安装频道插件

以 Telegram 为例：

```bash
mkdir -p ~/.vibearound/plugins
git clone https://github.com/jazzenchen/vibearound-plugin-telegram ~/.vibearound/plugins/telegram
cd ~/.vibearound/plugins/telegram
npm install
npm run build
```

然后添加频道配置：

```json
{
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN"
    }
  }
}
```

### 手动 MCP / skill 集成

桌面端引导通常会自动把 MCP 配置和 skills 写入已启用 Agent。server-only 模式下，可以先跑一次桌面端引导，也可以手动添加 MCP endpoint。

同一台机器上的本地 Agent 使用：

```text
http://127.0.0.1:12358/va/mcp
```

如果不是 loopback 访问，server 启动后从 `~/.vibearound/auth.json` 读取当前 token：

```text
http://127.0.0.1:12358/va/mcp?token=<token>
```

各 Agent 的配置格式不同，配置路径见 [支持的 Agent](Supported-Agents-CN#每个-agent-的集成路径)。两个常见示例：

```json
{
  "mcpServers": {
    "vibearound": {
      "type": "http",
      "url": "http://127.0.0.1:12358/va/mcp"
    }
  }
}
```

```toml
[mcp_servers.vibearound]
url = "http://127.0.0.1:12358/va/mcp"
```

### 手动创建 model profiles

已保存的 model profile 位于 `~/.vibearound/profiles/<id>.json`。完整字段说明、provider 矩阵，以及 Claude Code、Codex、Gemini CLI、OpenCode 的常见示例见 [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)。一个最小 OpenRouter profile 示例：

```json
{
  "id": "openrouter-main",
  "label": "OpenRouter",
  "provider": "openrouter",
  "auth_mode": "api_key",
  "api_types": ["openai-chat"],
  "credentials": {
    "api_key": "YOUR_API_KEY"
  },
  "overrides": {
    "openai-chat": {
      "model": "openai/gpt-4.1"
    }
  }
}
```

然后在 `settings.json` 中把 Agent 指向它：

```json
{
  "default_agent": "codex",
  "default_profiles": {
    "codex": "openrouter-main"
  }
}
```

## 首次引导

首次启动桌面应用时，会自动进入引导向导：

1. **Agent Launch** — 选择启用的 Agent、默认 Agent，并可选创建第三方 model profile。
2. **频道** — 配置要激活的 IM 插件：Telegram、飞书/Lark、Discord、Slack、微信、钉钉、企业微信、QQ 频道。
3. **隧道** — 选择 ngrok、localtunnel、Cloudflare 或 "None"。隧道会把 Web 控制台和预览暴露到 localhost 之外。
4. **确认** — 安装所需的 Agent 集成、频道插件、MCP 配置与 Skill。

引导完成后，桌面应用会启动已配置服务。**Launch** 用于 Agent Launch 与 model profile，**Status** 查看运行状态，**Previews** 查看活跃预览链接，**Workspaces** 管理项目路径。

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

### Agent Launch 使用的 model profiles

已保存的 model profile 位于 `~/.vibearound/profiles/<id>.json`。model profile 存储 provider 信息、认证方式、凭证、支持的 API type，以及模型/base URL 覆盖。启动偏好位于 `~/.vibearound/launcher.json`；渲染后的 profile 状态写入 `~/.vibearound/profile-state/`。model profile 格式和常见 provider 示例见 [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)。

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
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
- [频道插件](Channel-Plugins-CN)
- [隧道配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [构建与打包](Build-and-Packaging-CN)
