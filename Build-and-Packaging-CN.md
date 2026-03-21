# 构建与打包

本页说明几个主要构建目标之间的关系。

除非特别说明，以下命令都默认在 `src/` 目录下执行。

## 四个主要目标

| Target | 开发命令 | 构建命令 | 输出 / 被谁使用 |
|---|---|---|---|
| `desktop-tray` | `bun run desktop-tray:dev` | `bun run desktop-tray:build` | `desktop-tray/dist` → 被 `desktop` 使用 |
| `web` | `bun run web:dev` | `bun run web:build` | `web/dist` → 被 `server` 和 `desktop` 使用 |
| `server` | `bun run server:dev` | `bun run server:build` | Rust server binary |
| `desktop` | `bun run desktop:dev` | `bun run desktop:build` | desktop binary 或 Tauri bundle |

## 路径关系

### Desktop 到 tray

Desktop app 通过 Tauri 配置消费 `desktop-tray/dist`。

### Desktop 到 web

在运行时，desktop app 期望 `src/web/dist` 已存在，以便内置 server 提供 dashboard 静态资源。

### Server 到 web

当从 `src/` 启动时，server 默认也会从 `web/dist` 提供构建后的前端资源。

## 一次性构建前端

```bash
bun run build
```

这会构建系统其余部分需要使用的前端产物。

## Desktop 打包

```bash
bun run desktop:build
```

这会先执行预设的 pre-build 步骤，再打包桌面应用。

## 实际建议

在打包或运行集成入口前，请先确认所需前端产物已经存在。

尤其是：

- `src/web/dist`
- `src/desktop-tray/dist`

## 相关页面

- [安装与运行指南](Setup-Guide-CN)
- [架构说明](Architecture-CN)
