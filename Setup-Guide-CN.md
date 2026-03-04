# 安装与运行指南

## 环境要求

- Bun 1.3+
- Rust 1.78+（如需更新：`rustup update stable`）

## 安装路径

克隆仓库后，以 `src/` 目录作为工作路径：

```
VibeAround/src/
```

## 配置

所有运行时配置（tunnel、Telegram、飞书、工作目录）读取自 `src/settings.json`。该文件已被 git 忽略。请将 `src/settings.json.example` 复制为 `src/settings.json` 并填入所需的值。

详细配置请参阅 [Channel 配置指南](Channel-Configuration-CN) 和 [Tunnel 配置指南](Tunnel-Configuration-CN)。

### settings.json 结构

| 配置路径 | 描述 |
|---------|------|
| `tunnel.provider` | `"localtunnel"`（默认）、`"ngrok"` 或 `"cloudflare"` |
| `tunnel.ngrok.auth_token` | Ngrok 认证 Token（provider 为 ngrok 时必填） |
| `tunnel.ngrok.domain` | 可选的保留 ngrok 域名（如 `myapp.ngrok.io`） |
| `tunnel.cloudflared.tunnel_token` | Cloudflare tunnel token |
| `tunnel.cloudflared.hostname` | Cloudflare 公网主机名（如 `vibe.yourdomain.com`） |
| `preview_base_url` | 可选的预览链接基础 URL（覆盖 tunnel URL） |
| `channels.telegram.bot_token` | Telegram bot token（来自 [@BotFather](https://t.me/BotFather)）；留空则禁用 |
| `channels.telegram.streaming.enable` | 启用流式输出（默认 `false`） |
| `channels.telegram.streaming.edit_interval_ms` | 流式输出时消息编辑最小间隔毫秒数（默认 `100`） |
| `channels.telegram.verbose.show_thinking` | 显示 agent 思考过程（默认 `false`） |
| `channels.telegram.verbose.show_tool_use` | 显示工具调用记录（默认 `false`） |
| `channels.feishu.app_id` | 飞书应用 ID（来自开放平台）；留空则禁用 |
| `channels.feishu.app_secret` | 飞书应用密钥 |
| `channels.feishu.streaming.enable` | 启用流式输出（默认 `false`） |
| `channels.feishu.streaming.edit_interval_ms` | 流式输出时消息编辑最小间隔毫秒数（默认 `200`） |
| `channels.feishu.verbose.show_thinking` | 显示 agent 思考过程（默认 `false`） |
| `channels.feishu.verbose.show_tool_use` | 显示工具调用记录（默认 `false`） |
| `tmux.detach_others` | 附加 tmux 会话时分离其他客户端（默认 `true`） |
| `working_dir` | 任务工作区根目录，绝对路径。默认 `~/VibeAround` |
| `default_agent` | 默认 agent：`claude`、`gemini`、`opencode`、`codex`（默认 `claude`） |

### 最简配置示例（Telegram + Localtunnel）

```json
{
  "tunnel": { "provider": "localtunnel" },
  "channels": {
    "telegram": { "bot_token": "YOUR_TELEGRAM_BOT_TOKEN" }
  }
}
```

### 完整配置示例（飞书 + Ngrok + 流式输出）

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-reserved.ngrok.io"
    }
  },
  "channels": {
    "telegram": {
      "bot_token": "YOUR_TELEGRAM_BOT_TOKEN",
      "streaming": { "enable": true, "edit_interval_ms": 100 }
    },
    "feishu": {
      "app_id": "YOUR_FEISHU_APP_ID",
      "app_secret": "YOUR_FEISHU_APP_SECRET",
      "streaming": { "enable": true, "edit_interval_ms": 200 }
    }
  }
}
```

## 操作步骤（首次运行或拉取更新后）

### 1. 安装依赖

```bash
cd src
bun install
```

### 2. 构建 Web 控制台和托盘 UI

```bash
bun run prebuild
```

依次执行 `desktop-tray:build` 和 `web:build`，生成 `web/dist` 和 `desktop-tray/dist`。

### 3. 运行应用

```bash
bun run dev
```

启动 Tauri 桌面端进程（系统托盘、Web 服务器、tunnel、IM 机器人）。

启动后：

- 托盘菜单 → **Open Web Dashboard** 打开浏览器，地址 `http://127.0.0.1:5182`
- Tunnel URL 和密码会输出在终端
- 托盘菜单 → **Open tunnel URL** 打开公网控制台链接

如果使用飞书，需要从这一步获取 tunnel URL 来配置 webhook。

### 日常使用

- 通常只需 `bun run dev`
- 修改了 `web/` 或 `desktop-tray/` 代码后：先 `bun run prebuild`
- 打包完整桌面应用：`bun run build`

## 无桌面端运行（独立服务器模式）

不启动托盘和 tunnel，仅本地 HTTP 服务器：

```bash
cd src
bun run prebuild   # 确保 web/dist 存在
bun run server:dev
```

控制台地址 `http://127.0.0.1:5182`。不会启动 tunnel 和 IM 机器人。
