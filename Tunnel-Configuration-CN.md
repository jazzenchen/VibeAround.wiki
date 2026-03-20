# Tunnel 配置指南

VibeAround 通过 tunnel 将本地 web dashboard（端口 `5182`）暴露到公网。以下场景需要 tunnel：

- 从外部网络访问 web dashboard
- 飞书 webhook 回调（飞书需要推送事件到你的公网 URL）
- 分享预览链接

支持三种 provider：**Localtunnel**（默认）、**Ngrok** 和 **Cloudflare Tunnel**。

---

## 选择 Provider

在 `~/.vibearound/settings.json` 中设置 `tunnel.provider`：

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

可选值：`"localtunnel"`（默认）、`"ngrok"`、`"cloudflare"`。

---

## Localtunnel

默认 provider，零配置即可使用。

### 工作原理

VibeAround 启动 `npx localtunnel --port 5182`，从 stdout 解析公网 URL。URL 是随机的，每次重启都会变。

### 前置条件

- 安装 Node.js / npx

### 配置

不需要额外配置，设置 provider 或直接省略即可：

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

### Tunnel 密码

Localtunnel 有防滥用机制：访问者需要输入"密码"，即你服务器的公网 IP。VibeAround 会自动从 `https://loca.lt/mytunnelpassword` 获取并输出到终端。

### 局限性

- URL 每次重启都变（没有固定域名）
- 首次访问需要输入 tunnel 密码
- 偶尔不稳定——免费服务可能较慢或宕机

---

## Ngrok

稳定、快速，支持固定域名。使用 [ngrok Rust SDK](https://github.com/ngrok/ngrok-rust)，不需要安装 CLI。

### 前置条件

1. 在 [ngrok.com](https://ngrok.com) 注册
2. 从 [ngrok dashboard](https://dashboard.ngrok.com/get-started/your-authtoken) 获取 auth token
3. （可选）在 ngrok dashboard 中预留一个静态域名

### 配置

最简配置（每次随机 URL）：

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN"
    }
  }
}
```

使用固定域名（URL 重启后不变）：

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-reserved-domain.ngrok-free.app"
    }
  }
}
```

### 注意

- 免费计划包含一个静态域名
- 如果 `domain` 与你 ngrok 账户中预留的域名不匹配，tunnel 会启动失败
- ngrok 通过 Rust SDK 在进程内连接，不是独立的 CLI 进程

---

## Cloudflare Tunnel

适合生产环境。固定域名、无密码提示、全球 CDN 加速。需要 Cloudflare 账户和域名。

### 前置条件

1. 拥有 Cloudflare 账户和一个域名（DNS 托管在 Cloudflare）
2. 安装 `cloudflared`：
   ```bash
   # macOS
   brew install cloudflared

   # Linux
   # 参考 https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
   ```
3. 在 [Cloudflare Zero Trust 控制台](https://one.dash.cloudflare.com/) 创建 tunnel：
   - 进入 **Networks → Connectors → Create a tunnel**
   - 选择 **Cloudflared** 连接器
   - 按提示安装
4. 获取 tunnel token（二选一）：
   - 在 Connectors 的 Overview 页面，找到 `sudo cloudflared service install <base64字符串>`，那串 base64 就是 token
   - 或者命令行：
     ```bash
     cloudflared tunnel login
     cloudflared tunnel token <tunnel名称>
     ```
5. 为 tunnel 配置 **Public Hostname**：
   - 在 tunnel 列表中点击刚创建的 tunnel 右侧三个点按钮，进入配置
   - 在 **Published application routes** 中添加路由
   - Subdomain：如 `va`
   - Domain：你的 Cloudflare 域名
   - Service Type：`HTTP`，URL：`localhost:5182`

### 配置

```json
{
  "tunnel": {
    "provider": "cloudflare",
    "cloudflare": {
      "tunnel_token": "YOUR_CLOUDFLARE_TUNNEL_TOKEN",
      "hostname": "vibe.yourdomain.com"
    }
  }
}
```

- `tunnel_token` — 来自 `cloudflared tunnel run --token <TOKEN>` 的 token（长 base64 字符串）
- `hostname` — 你在 Cloudflare 控制台配置的公网主机名（如 `vibe.yourdomain.com`）

### 工作原理

VibeAround 启动 `cloudflared tunnel run --token <TOKEN>` 子进程。公网 URL 从 `hostname` 配置构建，因为 Cloudflare Named Tunnel 的 URL 是固定的。

### 注意

- `tunnel_token` 和 `hostname` 都是必填项——缺少任一项 tunnel 都无法启动
- hostname 必须与 Cloudflare 控制台中 Public Hostname 的配置一致
- Cloudflare Tunnel 免费（包含在免费计划中）

---

## Preview Base URL

如果你希望预览链接（在 IM 消息中分享的）使用特定 URL 而非自动检测的 tunnel URL：

```json
{
  "preview_base_url": "https://your-custom-domain.com"
}
```

这会覆盖 tunnel URL 用于生成预览链接。适用于在 tunnel 前面有反向代理或自定义域名的场景。

---

## 对比

| 特性 | Cloudflare Tunnel | Ngrok (免费版) | Localtunnel |
|---|---|---|---|
| 稳定性 | ⭐⭐⭐⭐⭐ 极高 | ⭐⭐⭐⭐ 较高 | ⭐⭐ 极差（经常宕机） |
| 流量/带宽 | 不限（限非大文件流媒体） | 每月 1 GB 带宽限制 | 不限（但速度极慢） |
| 请求频率限制 | 极高（基本遇不到） | 限制极严（几十个并发就报错） | 无硬性限制 |
| 自定义域名 | ✅ 免费绑定自己的顶级域名 | ❌ 只能用官方分配的固定长域名 | ✅ 支持自定义二级前缀 |
| 使用门槛 | 较高（需域名、需配置 Token） | 极低（一行命令直接跑） | 极低（需 Node 环境） |
| HTTPS 证书 | 自动签发，永久免费 | 自动提供 | 自动提供（但证书常报错） |
| 密码/中间页 | 无 | 免费版有提示页 | 有（IP 验证） |
| 需要 CLI | 是（`cloudflared`） | 否（Rust SDK） | npx (Node.js) |

### 推荐

- **快速测试** → Localtunnel（零配置）
- **日常使用 + 飞书** → Ngrok 或 Cloudflare（稳定 URL 用于 webhook）
- **生产环境 / 长期运行** → Cloudflare Tunnel（免费、快速、无中间页）
