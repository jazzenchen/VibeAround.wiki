# 构建与打包

## 前置依赖

| 依赖 | 最低版本 |
|---|---|
| Rust | 1.82+ |
| Node.js | 20+ |
| Bun | 1.3+ |

## 从源码构建

```bash
cd src
bun install
bun run prebuild
bun run dev
```

以上步骤执行了以下操作：

1. `bun install` -- 安装 Web UI 和插件所需的所有 Node.js 依赖。
2. `bun run prebuild` -- 运行代码生成和预构建任务（例如编译 Tailwind、生成类型定义）。
3. `bun run dev` -- 编译 Rust 核心、构建 Web UI，并以开发模式启动 Tauri 桌面应用。

## 插件构建

每个 Channel 插件都有自己的构建步骤。在开发时构建插件：

```bash
cd src/plugins/<name>
bun install
bun run build
```

这将生成 `dist/main.js` 入口文件，运行时会在启动时加载该文件。

共享 SDK（[@vibearound/plugin-channel-sdk](https://www.npmjs.com/package/@vibearound/plugin-channel-sdk)）已发布到 npm，各插件将其作为依赖使用。每个插件在 `jazzenchen/` 下都有自己的 GitHub 仓库。

内置插件（Telegram、飞书、Discord、Slack、钉钉、企业微信、QQ Bot、微信、WhatsApp）作为主预构建步骤的一部分进行构建。

## 发布构建

Apple Silicon（aarch64）的预构建发布 DMG 可在 [GitHub Releases](https://github.com/jazzenchen/VibeAround/releases) 页面下载。每个发布版本均经过 Apple Developer ID 签名、公证和装订。

从源码构建发布 DMG：

```bash
cd src
./build.sh
```

`build.sh` 脚本运行 `cargo tauri build`，然后签名、公证和装订 DMG。输出位于 `src/target/release/bundle/dmg/VibeAround_<version>_aarch64.dmg`。

发布构建的前置条件：
- Keychain 中已安装 Apple Developer ID 证书
- `apple-sign.config` 中配置了公证凭证（Apple ID、团队 ID、应用专用密码）

## 开发工作流

典型的开发流程：

1. 在 `src/` 目录下运行 `bun run dev` 以启动全栈服务。
2. Tauri 桌面应用会打开，Web UI 支持热重载。
3. Rust 代码的更改需要重启；Web UI 的更改会自动重新加载。
4. 插件的更改需要重新构建插件（在插件目录中运行 `bun run build`）并重启宿主。

### 插件开发

开发新的 Channel 插件时：

1. 在 `src/plugins/<name>/` 或 `~/.vibearound/plugins/<name>/` 下创建新目录。
2. 安装 SDK：`npm install @vibearound/plugin-channel-sdk`。
3. 创建 `plugin.json` 清单文件，声明插件的 id、名称、运行时、入口文件、能力和配置 schema。
4. 使用 SDK 提供的基类和 `BlockRenderer` 实现插件。
5. 使用 `bun run build` 构建并重启宿主。

详见 [SDK README](https://github.com/jazzenchen/vibearound-plugin-channel-sdk) 获取完整指南。

## 相关页面

- [安装指南](Setup-Guide)
- [架构](Architecture)
- [Channel 插件](Channel-Plugins)
