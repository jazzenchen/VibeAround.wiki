# 产品入口说明

VibeAround 是一套系统，通过多个面向用户的入口提供能力。每个入口解决不同的访问场景，但共享同一套运行时和配置。

## Desktop app

Desktop app 是产品的操作外壳。

它主要负责：

- onboarding
- 展示运行时状态
- 提供托盘操作
- 打开 web dashboard
- 负责本地桌面端的打包与分发

对于首次安装和初始化，desktop app 是最直接的入口。

## Web dashboard

Web dashboard 是日常使用中的主要工作界面。

它包含：

- terminal access
- 基于 tmux 的 session access
- web chat
- 运行时查看与控制入口

Web dashboard 可以从桌面浏览器和移动端浏览器访问。

## IM channels

IM channels 将系统延伸到 Telegram、飞书等聊天入口。

适合这些场景：

- 轻量级状态查看
- 以移动端为主的访问方式
- 异步交互
- 在现有消息工具里快速操作

IM channels 以插件形式运行，由宿主运行时统一管理。

## 各入口之间的关系

这些入口是同一套系统的不同入口，而不是彼此独立的产品。

它们共享：

- 同一套配置模型
- 同一套 agent 选择模型
- 同一套 session 模型
- 同一套以 channel 为核心的消息路由架构

## 推荐使用方式

一个典型工作流通常是：

1. 用 desktop 完成安装与运行时管理
2. 用 web dashboard 执行日常主要工作
3. 用 IM channels 做轻量级远程访问

## 相关页面

- [架构说明](Architecture-CN)
- [配置模型](Configuration-Model-CN)
- [支持的智能体](Supported-Agents-CN)
- [运行语义](Operational-Semantics-CN)
