# 安装与运行指南

本页用于说明当前 VibeAround 架构下的安装、配置与运行方式。

## 前置依赖

- Rust 1.78+
- Bun 1.3+
- Node.js 18+（用于频道插件）
- `tmux`（推荐，用于跨设备会话持久化）

## 构建与启动

```bash
cd src
bun install
bun run prebuild
bun run dev
```

启动后可从托盘菜单打开 Web 控制台。终端日志中会输出 tunnel URL 与访问密码。

## 配置文件位置

当前版本从以下路径读取配置：

- `~/.vibearound/settings.json`

不再直接使用仓库中的 `src/settings.json`。仓库内配置仅作开发种子用途。

## IM 频道插件

VibeAround 将每个 IM 频道作为独立 Node.js 插件进程运行，并通过 stdio JSON-RPC 2.0 与 Host 通信。

### 插件加载路径

对于 `~/.vibearound/settings.json` 中启用的每个频道，Host 会尝试加载：

- `~/.vibearound/plugins/<channel_name>/dist/main.js`

示例：

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

### 官方插件源码（git 仓库）

官方频道插件源码维护在独立仓库中：

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

从源码构建：

```bash
# Telegram
git clone https://github.com/jazzenchen/vibearound-plugin-telegram.git
cd vibearound-plugin-telegram
npm install
npm run build

# Feishu
git clone https://github.com/jazzenchen/vibearound-plugin-feishu.git
cd vibearound-plugin-feishu
npm install
npm run build
```

安装到运行时目录：

- 复制 `vibearound-plugin-telegram` 到 `~/.vibearound/plugins/telegram`
- 复制 `vibearound-plugin-feishu` 到 `~/.vibearound/plugins/feishu`

请确认目标目录下都存在 `dist/main.js`。

### 凭据配置

编辑 `~/.vibearound/settings.json`：

```json
{
  "channels": {
    "telegram": {
      "bot_token": "PASTE_BOT_TOKEN_HERE"
    },
    "feishu": {
      "app_id": "PASTE_APP_ID_HERE",
      "app_secret": "PASTE_APP_SECRET_HERE"
    }
  }
}
```

## Tunnel 配置

在 `~/.vibearound/settings.json` 中配置 tunnel provider：

- `cloudflare`
- `ngrok`
- `localtunnel`（若你的运行环境已启用）

不同 provider 的详细步骤请见 Tunnel 专项 Wiki 页面。

## Roadmap 说明

下一步重点架构演进是 CLI 插件化：将各类 agent CLI 适配器也改为类似频道插件的可加载形态。
