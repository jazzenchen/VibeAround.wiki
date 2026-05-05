# 构建与打包

## 前置依赖

| 依赖 | 最低版本 |
|---|---|
| Rust | 1.82+ |
| Bun | 1.3+ |
| Node.js | 推荐 24 LTS |

macOS 还需要执行一次 `xcode-select --install`。

## 从源码构建

```bash
cd src
bun install
bun run dev
```

步骤：

1. `bun install` — 安装 JS workspace 依赖。
2. `bun run dev` — 以开发模式启动 Tauri 桌面应用。Tauri 会启动桌面 UI 的 Vite 服务和 Rust 后端。
3. 如果开发浏览器 Web 控制台，可另开终端执行 `bun run web:dev`，它在 `5180` 端口服务 `/va/` 并代理到 `12358` 后端。

`src/package.json` 中常用脚本：

| 脚本 | 用途 |
|---|---|
| `bun run dev` | 启动 Tauri 桌面应用开发模式 |
| `bun run build` | 为当前平台构建桌面应用 |
| `bun run desktop-ui:dev` | 仅启动桌面 UI Vite 服务 |
| `bun run web:dev` | 仅启动浏览器 Web 控制台 Vite 服务 |
| `bun run server:dev` | 直接运行 Rust Web/后端服务 |
| `bun run plugins:install` | 为 `src/plugins/` 下本地 checkout 的插件安装依赖 |
| `bun run plugins:build` | 构建 `src/plugins/` 下本地 checkout 的插件 |

发布构建：

```bash
cd src
bun run build
```

产物会出现在 `src/target/release/bundle/`，面向当前平台生成 bundle。macOS 生成 DMG，Linux 生成 AppImage / deb；Windows 安装包由 Windows release job 生成。

## 发布分发

预编译包发布在 [Releases 页面](https://github.com/jazzenchen/VibeAround/releases)：

| 平台 | 已发布包 |
|---|---|
| macOS | Apple Silicon DMG |
| Windows | x64 setup 可执行文件、MSI 与免安装 ZIP |
| Linux / Ubuntu | x64 AppImage 与 deb |

源码构建仍适用于开发、本地测试和未覆盖架构。

## 发布流程

VibeAround 的 release tag 从 `dev` 分支打出。

1. 在 `dev` 上 bump version，提交后在该 commit 上创建 `vX.Y.Z` tag。
2. 推送 tag。`.github/workflows/release.yml` 会在 GitHub Actions 中构建 Windows x64 与 Ubuntu/Linux x64 包。
3. Windows job 上传 setup 可执行文件、MSI 和免安装 ZIP。ZIP 中包含 `VibeAround.exe`、`vibearound-hook.exe`、打包后的 Web 控制台和应用图标。
4. Linux job 上传 AppImage 与 deb。
5. macOS 在本地执行 `./build.sh --arch native --bundles app,dmg`。本地脚本会对 DMG 签名、notarize、staple，并在上传前做校验。
6. 将自动生成的 draft release 文案替换为面向用户的 release notes，附上 macOS DMG，然后发布。

Windows 和 Linux 放在 GitHub Actions 构建，是为了在原生平台环境里生成对应 bundle 和 hook sidecar。macOS 签名与 notarization 保持本地执行，因为它依赖 release 机器上的 Apple 签名配置。

## 插件构建

频道插件位于独立仓库，引导流程会把它们安装到 `~/.vibearound/plugins/<name>/`。如果你在 `src/plugins/<name>/` 下本地开发插件，可这样构建：

```bash
cd src/plugins/<name>
npm install
npm run build
```

或在 `src/` 下使用辅助脚本：

```bash
bun run plugins:install
bun run plugins:build
```

每个插件构建后都会生成宿主运行时加载的 `dist/main.js` 入口。

公共 SDK（[@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)）发布到 npm，每个插件把它作为依赖。每个插件在 GitHub `jazzenchen/` 下有自己的仓库。

## 开发工作流

典型的开发节奏：

1. 在 `src/` 执行 `bun run dev` 启动整个栈。
2. Tauri 桌面端打开，桌面 UI 支持热更新。
3. 开发浏览器 Web 控制台时另开 `bun run web:dev`。
4. Rust 变更需重启，UI 变更自动刷新。
5. 插件变更需要重新构建插件并重启宿主。

### 插件开发

新建一个频道插件：

1. 在 `src/plugins/<name>/` 或 `~/.vibearound/plugins/<name>/` 下新建目录。
2. 安装 SDK：`npm install @vibearound/plugin-channel-sdk`。
3. 编写 `plugin.json` 清单，声明插件 id、名称、runtime、入口、能力、配置 schema。
4. 基于 SDK 的基类和 `BlockRenderer` 实现插件。
5. 执行 `npm run build` 并重启宿主。

完整指南见 [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk)，完整示例见 [频道插件](Channel-Plugins-CN) 的插件骨架部分。

## 跨平台状态

| 平台 | 源码构建 | 预编译版本 |
|---|---|---|
| macOS | ✅ | ✅（Apple Silicon DMG） |
| Linux | ✅ | ✅（x64 AppImage / deb） |
| Windows | ✅ | ✅（x64 setup / MSI / 免安装 ZIP） |

应用整体跨平台，但少量行为按平台实现。桌面 Agent Launch 在 macOS 支持 Terminal.app 与 iTerm2，在 Windows 支持 PowerShell，在 Linux 会通过 `xdg-terminal-exec`、`x-terminal-emulator`、GNOME Terminal、Konsole、XFCE Terminal、xterm、Kitty、Alacritty 或 WezTerm 等常见终端拉起。

## 相关页面

- [安装指南](Setup-Guide-CN)
- [架构说明](Architecture-CN)
- [频道插件](Channel-Plugins-CN)
