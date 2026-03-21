# 安装与运行指南

本页说明如何在本地机器上安装、配置并启动 VibeAround。

## 前置依赖

请先安装以下依赖：

- Rust 1.78 或更高版本
- Bun 1.3 或更高版本
- Node.js 18 或更高版本
- `tmux`（推荐，用于持久化会话）

## 仓库结构说明

大多数运行与构建操作都在 `src/` 目录下完成。

```bash
cd src
```

## 安装依赖

```bash
bun install
```

## 预构建前端资源

```bash
bun run prebuild
```

这一步会准备桌面端与服务端运行所需的前端资源。

## 启动开发环境

```bash
bun run dev
```

通常会同时启动：

- desktop tray frontend
- web frontend
- Rust server
- desktop app shell

## 首次运行流程

启动后建议按以下顺序操作：

1. 打开桌面应用
2. 完成 onboarding
3. 选择启用哪些 agents，并设置默认 agent
4. 从托盘或 desktop UI 打开 web dashboard

## 配置文件路径

运行时实际生效的配置文件位于：

- `~/.vibearound/settings.json`

这是当前运行时的唯一主要配置来源。仓库内的配置文件不作为最终用户的运行时配置入口。

## 运行时目录

常见运行时路径包括：

- 配置文件：`~/.vibearound/settings.json`
- channel 插件：`~/.vibearound/plugins/<channel>/dist/main.js`
- 用户数据与应用状态：位于 `~/.vibearound/` 下

## 安装 channel 插件

Channel 插件是独立的运行时组件。官方插件仓库：

- [vibearound-plugin-telegram](https://github.com/jazzenchen/vibearound-plugin-telegram)
- [vibearound-plugin-feishu](https://github.com/jazzenchen/vibearound-plugin-feishu)

插件需要先构建，再放到以下路径：

- `~/.vibearound/plugins/telegram/dist/main.js`
- `~/.vibearound/plugins/feishu/dist/main.js`

详细步骤见 [Channel 配置指南](Channel-Configuration-CN)。

## Tunnel 配置

如果你希望从本地网络之外访问 dashboard，需要配置 tunnel provider。

当前支持：

- Localtunnel
- Ngrok
- Cloudflare Tunnel

详见 [Tunnel 配置指南](Tunnel-Configuration-CN)。

## 建议验收项

安装完成后，建议检查以下项目：

- desktop app 可以正常打开
- web dashboard 可以正常加载
- 可以创建 terminal session
- 至少有一个已启用的 agent 可用
- 如已配置，channel plugins 可以成功启动
- 如已配置，tunnel 能正常暴露 dashboard URL

## 相关页面

- [产品入口说明](Product-Surfaces-CN)
- [架构说明](Architecture-CN)
- [配置模型](Configuration-Model-CN)
- [构建与打包](Build-and-Packaging-CN)
