# Tunnel 配置指南

Tunnel 用于把本地 web dashboard 暴露到公网 URL。

以下场景会用到 tunnel：

- 从本地网络外访问 dashboard
- 在没有局域网直连条件的移动设备上访问 dashboard
- 为远程工作流提供稳定的公网入口

## Tunnel 在运行时中的角色

Tunnel 不是一个独立的 product surface，它是 web dashboard 的访问层。

这意味着 tunnel 配置主要影响：

- dashboard 如何被远程访问
- 公网入口是稳定的还是临时的
- 移动端和跨网络访问是否方便

它不会改变底层的 session 模型或 agent 语义。

## 支持的 providers

当前文档覆盖这些 providers：

- Localtunnel
- Ngrok
- Cloudflare Tunnel

## 选择 provider

在 `~/.vibearound/settings.json` 中配置：

```json
{
  "tunnel": {
    "provider": "localtunnel"
  }
}
```

## Localtunnel

Localtunnel 适合快速拿到一个公网 URL。

### 特点

- 配置最少
- 每次重启 URL 可能变化
- 根据服务行为，可能需要额外的访问密码步骤

### 适用场景

适合：

- 快速测试
- 临时分享
- 希望用最低配置成本起步

## Ngrok

如果你需要更稳定的远程入口，并且已经在使用 ngrok 生态，Ngrok 是更方便的选择。

### 特点

- 稳定性较好
- 基于 token 配置
- 视 ngrok 套餐与配置而定，可以支持固定域名

示例：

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

### 适用场景

适合：

- 希望获得更便捷的托管式 tunnel 体验
- 希望比快速测试方案更稳定
- 希望更容易获得可重复使用的公网入口

## Cloudflare Tunnel

如果你要长期运行，或者需要自定义域名，Cloudflare Tunnel 更合适。

### 特点

- 公网 hostname 稳定
- 正常情况下没有密码中间页
- 适合常驻型部署

示例：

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

### 适用场景

适合：

- 想要稳定的域名型接入
- 需要长期运行或常驻访问
- 希望获得更强的运维一致性

## 运维建议

选择 provider 时，可以这样理解：

- 快速测试用 Localtunnel
- 想要便捷托管体验用 Ngrok
- 想要稳定域名和长期运行用 Cloudflare Tunnel

排查 tunnel 问题时，建议优先问这些问题：

- 这是 provider 配置问题，还是 dashboard/runtime 本身的问题？
- provider 对应的必填字段是否齐全？
- 当前预期的公网 URL 是临时的，还是稳定的？
- 当前选择的 provider 是否真的符合使用场景？

## 相关页面

- [安装与运行指南](Setup-Guide-CN)
- [配置模型](Configuration-Model-CN)
- [FAQ / Troubleshooting](FAQ-and-Troubleshooting-CN)
