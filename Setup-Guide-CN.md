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

## 补充说明

- channel 的接入方式取决于启用的插件。
- 有些 channel 使用静态凭据。
- 有些 channel 会在 onboarding 中暴露二维码登录流程。
