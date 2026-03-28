# 安装与运行指南

## 开发运行

```bash
cd src
bun install
bun run prebuild
bun run dev
```

## 首次启动

1. 打开 desktop app。
2. 完成 onboarding。
3. 选择启用的 agents 和默认 agent。
4. 如有需要，配置 tunnel 与 channels。
5. 打开 web dashboard 开始使用。

## 运行时配置

主配置文件：

- `~/.vibearound/settings.json`

## Channel 插件

Channel 插件从两个位置自动发现：

1. **项目插件** — `src/plugins/<name>/`（内置，随仓库分发）
2. **用户插件** — `~/.vibearound/plugins/<name>/`（用户安装）

每个插件目录需包含：

- `plugin.json` — 清单文件，声明 id、name、runtime、入口、capabilities 和配置模型
- `dist/main.js` — 构建产物（Node.js，作为子进程启动）

插件通过 ACP（JSON-RPC 2.0 over stdio）与宿主通信。宿主在启动时自动发现所有插件，并启动在 `settings.json` 中配置了对应 channel 的插件。

开发时构建插件：

```bash
cd src/plugins/<name>
bun install
bun run build
```

## 补充说明

- channel 的接入方式取决于启用的插件。
- 有些 channel 使用静态凭据（bot token、app credentials）。
- 有些 channel 会在 onboarding 中暴露二维码登录流程。
- 插件的 capabilities（交互卡片、reactions、media 等）在 `plugin.json` 中声明，在 onboarding 中展示。
