# 构建与打包

## 前置依赖

| 依赖 | 最低版本 |
|---|---|
| Rust | 1.82+ |
| Node.js | 20+ |
| Bun | 1.3+ |

macOS 还需要执行一次 `xcode-select --install`。

## 从源码构建

```bash
cd src
bun install
bun run prebuild
bun run dev
```

步骤：

1. `bun install` — 安装 Web UI 与内置插件的 Node.js 依赖。
2. `bun run prebuild` — 执行代码生成与预构建任务（Tailwind、类型生成、插件构建）。
3. `bun run dev` — 编译 Rust 核心、构建 Web UI，并以开发模式启动 Tauri 桌面端。

发布构建：

```bash
cd src
bun run build
```

产物会出现在 `src/target/release/bundle/`。macOS 生成 DMG，Linux 生成 AppImage / deb，Windows 生成 MSI。

## 发布分发

macOS 的预编译 DMG 发布在 [Releases 页面](https://github.com/jazzenchen/VibeAround/releases)。Linux 与 Windows 用户目前需要自行从源码构建 — 欢迎贡献跨平台 CI。

## 插件构建

每个内置频道插件都有自己的构建步骤。开发时：

```bash
cd src/plugins/<name>
bun install
bun run build
```

会生成宿主运行时加载的 `dist/main.js` 入口。

公共 SDK（[@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)）发布到 npm，每个插件把它作为依赖。每个插件在 GitHub `jazzenchen/` 下有自己的仓库。

内置插件（Telegram、飞书、Discord、Slack、微信、钉钉、企业微信、QQ 频道、WhatsApp）会随主构建的 prebuild 一同构建。

## 开发工作流

典型的开发节奏：

1. 在 `src/` 执行 `bun run dev` 启动整个栈。
2. Tauri 桌面端打开，Web UI 支持热更新。
3. Rust 变更需重启，Web UI 变更自动刷新。
4. 插件变更需要在插件目录执行 `bun run build` 并重启宿主。

### 插件开发

新建一个频道插件：

1. 在 `src/plugins/<name>/` 或 `~/.vibearound/plugins/<name>/` 下新建目录。
2. 安装 SDK：`npm install @vibearound/plugin-channel-sdk`。
3. 编写 `plugin.json` 清单，声明插件 id、名称、runtime、入口、能力、配置 schema。
4. 基于 SDK 的基类和 `BlockRenderer` 实现插件。
5. 执行 `bun run build` 并重启宿主。

完整指南见 [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)，完整示例见 [频道插件](Channel-Plugins-CN) 的插件骨架部分。

## 跨平台状态

| 平台 | 源码构建 | 预编译版本 |
|---|---|---|
| macOS | ✅ | ✅（Releases 页的 DMG） |
| Linux | ✅ | — |
| Windows | ✅ | — |

代码库没有平台特定的阻塞项。Linux / Windows 的 DMG / MSI / AppImage 构建 CI 在规划中，是很好的首次贡献入口。

## 相关页面

- [安装指南](Setup-Guide-CN)
- [架构说明](Architecture-CN)
- [频道插件](Channel-Plugins-CN)
