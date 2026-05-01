# 认证与访问控制

当你通过隧道把 VibeAround 暴露到公网时，Web Terminal、实时预览、Web 控制台对应的公网 URL 原本任何拿到链接的人都能访问。VibeAround 通过 **配对码（pairing code）Auth 流程** 守卫这些入口 — URL 虽然公开，但只有经过配对的浏览器能真正打开。

本地 loopback 访问不同：`localhost`、`127.0.0.1`、`::1` 会被视为可信访问，不需要配对。

本页介绍配对流程、状态位置以及常见故障排查。

## 工作流程

```
浏览器                    Runtime (pair.rs)             任意 IM
───────                    ─────────────────             ──────
  │                                │                        │
  │  GET /va/pair                  │                        │
  │───────────────────────────────▶│                        │
  │                                │                        │
  │  POST /va/api/pair/start       │                        │
  │───────────────────────────────▶│                        │
  │  { code: "847291", sid: "..." }│                        │
  │◀───────────────────────────────│                        │
  │                                │                        │
  │       （浏览器显示配对码）     │                        │
  │                                │                        │
  │                                │   /pair 847291         │
  │                                │◀───────────────────────│
  │                                │                        │
  │  GET /va/api/pair/status?sid=… │                        │
  │────────────────────（轮询）───▶│                        │
  │                                │                        │
  │  { status: "verified",         │                        │
  │    token: "..." }              │                        │
  │  Set-Cookie: va_owner=...      │                        │
  │◀───────────────────────────────│                        │
  │                                │                        │
  │ （token 存入 sessionStorage     │                        │
  │   与 cookie）                  │                        │
  │                                │                        │
  │  之后所有 API 调用携带          │                        │
  │  va_owner cookie /             │                        │
  │  Authorization 头。            │                        │
```

1. **浏览器访问受保护的公网 URL** — 通过隧道打开 Web Terminal、实时预览或 Web 控制台。前端检测到没有有效的 `va_owner` cookie，调用 `POST /va/api/pair/start`。
2. **Runtime 生成一次性配对码** — 6 位数字码 + 不透明的 session ID（`sid`）。配对码 1 分钟内有效。
3. **浏览器把配对码展示给用户** — 用户从屏幕上读取。
4. **用户在任意已连接 IM 发送 `/pair <code>`** — 这是 VibeAround 系统命令，由 Runtime 直接处理，不会转发给 Agent。
5. **Runtime 标记该 session 为 verified** — 若配对码匹配活跃的 pairing session，状态翻转为已验证。
6. **浏览器持续轮询 `/va/api/pair/status?sid=…`** 直到收到 `{ status: "verified", token: ... }`。
7. **Runtime 颁发 auth token** — 放在响应体中，同时以 `HttpOnly; SameSite=Lax` cookie 形式下发（名为 `va_owner`）。前端同时把 token 存入 `sessionStorage` 供 API 调用使用。
8. **后续请求带鉴权信息** — 浏览器导航使用 cookie，API 调用使用 Header。Token 长期有效直到被撤销。

## 受保护的入口

配对门控保护公网、非 loopback 访问：

- **Web Terminal** — 开 shell、attach tmux、发送输入
- **实时预览** — 预览 URL 背后的 cookie 代理
- **Web 控制台** — `/va/api/` 下的所有 API 路由

`/va/api/pair/start` 与 `/va/api/pair/status` 有意不需要鉴权，这是浏览器启动配对的入口。

通过 `localhost`、`127.0.0.1`、`::1` 打开的本地控制台会绕过配对门控。

## `/pair` 命令

`/pair <code>` 是所有频道插件都能识别的系统命令，**永远不会** 转发给底层 Agent。Runtime：

1. 解析配对码。
2. 查找该码对应的 pairing session（若存在，且在 1 分钟有效期内）。
3. 标记为已验证。
4. 在频道中回复确认浏览器已被授权。

若配对码不匹配或已过期，频道中会直接说明原因 — 常见原因包括输入错误、使用了上一次尝试遗留的码，或者错过了 1 分钟的窗口。

## Token 生命周期

- **颁发**：配对成功后由 `/va/api/pair/status` 下发
- **存储**：HTTP-only cookie `va_owner`（浏览器导航）+ `sessionStorage`（API 调用）
- **校验**：`/va/` 下所有请求由中间件校验
- **持久化**：当前 daemon token 保存在 `~/.vibearound/auth.json`；重启会写入新的 token
- **撤销**：清除 auth 状态（见下）

Token 与隧道 URL 无绑定。换隧道 URL 时，原有浏览器仍能使用 token。

## 撤销访问

目前还没有一键 "踢掉所有人" 的按钮。常用的撤销方式：

- **重启 VibeAround** — daemon 会写入新的 `~/.vibearound/auth.json` token，旧浏览器 token 失效。
- **清除本地 token 状态** — 在 daemon 停止时删除 `~/.vibearound/auth.json`，然后重启 VibeAround。
- **关闭隧道** — 把 `tunnel.provider` 设为 `"none"` 或切换后端，旧 URL 不再解析，现有 token 暂时无意义。
- **单一浏览器** — 清除该 tunnel hostname 的 cookie 并清空 `sessionStorage`。

更细粒度的单 token 撤销在规划中。

## 常见问题

### 浏览器一直在轮询

- IM 里的 `/pair <code>` 是否收到了确认回复？
- 是否在配对码显示后 1 分钟内粘贴？
- 该 IM 频道是否真的连着？若频道 down 了，`/pair` 命令根本到不了 Runtime。

### `/pair` 返回 "code not found"

- 配对码超过 1 分钟有效期 — 刷新浏览器页拿新码。
- 用错了上次尝试的旧码 — 屏幕上最新显示的才是当前有效码。

### 没有 IM，但想从浏览器访问 Web Terminal

使用本地控制台地址：`http://127.0.0.1:12358/va/`。Loopback 访问被信任，不需要 `/pair`。公网隧道 URL 仍然需要至少一个已连接 IM 频道接收 `/pair`。

### Cookie 老是丢

`va_owner` 是 `HttpOnly; SameSite=Lax`，会在以下情形被清掉：

- 浏览器清空站点数据
- 在不同隧道域名之间切换 — 它们是不同的 origin，各自保存 cookie

## 相关页面

- [隧道配置](Tunnel-Configuration-CN)
- [产品入口](Product-Surfaces-CN)
- [运行语义](Operational-Semantics-CN)
- [配置模型](Configuration-Model-CN)
- [FAQ 和故障排除](FAQ-and-Troubleshooting-CN)
