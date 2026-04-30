# 隧道配置

隧道把 VibeAround 的 Web 入口（Web Terminal、实时预览、Web 控制台）暴露到公网 URL。这是"随时随地 vibe coding"能成立的基础 — 没有隧道，手机就没法访问你刚起的 localhost dev server。

隧道设置不改变会话或 Agent 的语义，只是 Web 入口的访问层。

## 隧道能做什么

隧道配置好并连接后，以下入口可通过公网 URL 访问：

- **Web Terminal** — 任意浏览器里的完整 shell
- **实时预览** — 开发服务器与渲染后的 Markdown/HTML 的短时效链接
- **Web Chat** — 内置的 Agent 聊天入口

公网 URL 由配对码 Auth 层保护 — 拿到 URL 的人仍需一次性配对码才能解锁浏览器。详见 [认证与访问控制](Authentication-CN)。

## 支持的后端

| 后端 | Key | 适用场景 |
|---|---|---|
| None（禁用） | `"none"` | 仅本机使用 |
| Localtunnel | `"localtunnel"` | 快速测试，无需账号 |
| Ngrok | `"ngrok"` | 托管、稳定、基于 Token |
| Cloudflare Tunnel | `"cloudflare"` | 长期运行、自定义域名、始终在线 |

## 选择后端

在 `~/.vibearound/settings.json` 中设置 `tunnel.provider`：

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

也可以在桌面端引导中选择，或在 Status 页签切换。

## None（禁用）

```json
{
  "tunnel": {
    "provider": "none"
  }
}
```

不启动任何隧道进程，Web 入口仅在本机 loopback 可达，例如 `http://127.0.0.1:12358/va/`。适合只在同一台机器上使用浏览器，或远程只依赖 IM 频道的场景。

## Localtunnel

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

- 无需账号或 Token
- URL 会在每次重启时变化
- Localtunnel 可能弹出密码确认页 — 输入页面上提示的公网 IP 即可

Runtime 会自动启动 `npx localtunnel --port 12358`。

## Ngrok

```json
{
  "tunnel": {
    "provider": "ngrok",
    "ngrok": {
      "auth_token": "YOUR_NGROK_AUTH_TOKEN",
      "domain": "your-subdomain.ngrok-free.app"
    }
  }
}
```

- 稳定性好，基于 Token
- 按 ngrok 套餐支持自定义/固定域名
- `domain` 可选 — 不填则使用 ngrok 随机分配的 URL

## Cloudflare Tunnel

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

- 在你自己的域名下拿到稳定的公网入口
- 无密码确认页
- 适合长期运行、始终在线的场景

在 Cloudflare Zero Trust 控制台创建 Tunnel，复制 tunnel token，并把 DNS 记录指向它。

## 分发 URL 的构造方式

Runtime 在向外发放 URL（Web Terminal、实时预览等）时，base 按以下顺序选取：

1. 若 `settings.json` 设置了 `preview_base_url`，使用该值
2. 否则使用当前隧道的公网 URL
3. 否则回退到 `http://127.0.0.1:12358`（本机 loopback）

只有在你希望 Runtime 经由特定外部域名分发 URL 时才需要设置 `preview_base_url` — 例如用自己的反向代理在前面套一层 VibeAround。

## 运行指引

选择后端：

- **仅本机浏览器** → `"none"`
- **临时分享，不在乎 URL 稳定性** → `"localtunnel"`
- **方便 + 稳定** → `"ngrok"`（带 Auth Token）
- **长期运行、自定义域名** → `"cloudflare"`

排查隧道问题：

- 是后端配置问题，还是控制台 / Runtime 问题？
- 所选后端的必填字段是否齐全？
- 所选后端下得到的 URL 应当是临时的还是稳定的？
- 当前后端是否符合你期望的使用方式？

## 相关页面

- [安装指南](Setup-Guide-CN)
- [配置模型](Configuration-Model-CN)
- [认证与访问控制](Authentication-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
