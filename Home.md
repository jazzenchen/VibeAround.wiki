# VibeAround Wiki

Keep your AI coding agents around.

Launch Claude Code, Codex CLI, Gemini CLI, Pi Agent, and more from one place — side by side, connected, reachable, and ready to work across web, mobile, and messaging. VibeAround keeps provider profiles, workspaces, sessions, web access, and messaging channels organized around the machine where your code actually lives.

Latest release: [v0.6.5](https://github.com/jazzenchen/VibeAround/releases/tag/v0.6.5)

## Start Here

| Page | Use it for |
|---|---|
| [Setup Guide](Setup-Guide) | Install VibeAround, finish onboarding, and launch your first agent |
| [Product Surfaces](Product-Surfaces) | Understand desktop Launch, Web Chat, Web Terminal, Previews, and messaging channels |
| [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch) | Configure provider profiles, model lists, fake IDs, API bridge routes, workspaces, sessions, and terminals |
| [Supported Agents](Supported-Agents) | See which agents support direct launch, resume, profiles, and handover |
| [Channel Plugins](Channel-Plugins) | Install and operate Telegram, Feishu/Lark, Discord, Slack, WeChat, DingTalk, WeCom, and QQ Bot |
| [Configuration Model](Configuration-Model) | Learn where settings, profiles, workspaces, channels, tunnels, and local auth live |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Fix common launch, bridge, channel, tunnel, and packaging problems |

## What VibeAround Does

- Launch local coding agents with a selected profile, terminal, workspace, and session.
- Connect third-party provider APIs through saved profiles, model lists, custom model names, and local bridge routes.
- Route model traffic through local API bridge profiles when an agent and provider speak different API shapes.
- Expose Web Chat, Web Terminal, and Preview URLs for local sessions.
- Let messaging channels talk to the same local runtime.
- Reach local sessions from web, mobile, and messaging without relying on a vendor's subscription-only remote feature.
- Keep provider credentials and agent execution local by default.

## Screenshots

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-launch-cn.webp" width="88%" alt="VibeAround desktop Launch page" />
</p>

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/screenshots/web-chat.webp" width="49%" alt="VibeAround Web Chat and browser dashboard" />
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/screenshots/model-bridge-terminals.webp" width="49%" alt="Codex terminals launched with bridged model profiles" />
</p>

<p align="center">
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-provider-catalog-cn.webp" width="49%" alt="Provider catalog with supported API shapes" />
  <img src="https://pub-806a1b8456464ce7a6c110f84946697e.r2.dev/documents/v0.6.5/current-app/app-workspace-selector-cn.webp" width="49%" alt="Workspace selector with fixed new workspace action" />
</p>

## Core Ideas

| Concept | Meaning |
|---|---|
| Agent | A local coding CLI such as Claude Code or Codex CLI |
| Profile | A saved provider connection, model list, API type, and optional bridge route |
| Workspace | A local project folder used as launch context |
| Session | A new or resumed agent conversation/terminal run |
| API bridge | The local translator between OpenAI Responses, OpenAI Chat, Anthropic Messages, and Gemini Generate Content |
| Channel | A messaging integration that forwards prompts to the local runtime |
| Tunnel | A public URL for Web Chat, Web Terminal, or previews, protected by pairing |

## English Pages

- [Setup Guide](Setup-Guide)
- [Product Surfaces](Product-Surfaces)
- [Supported Agents](Supported-Agents)
- [Model Profiles and Agent Launch](Model-Profiles-and-Agent-Launch)
- [Channel Plugins](Channel-Plugins)
- [Channel Configuration](Channel-Configuration)
- [Configuration Model](Configuration-Model)
- [Tunnel Configuration](Tunnel-Configuration)
- [Authentication](Authentication)
- [Architecture](Architecture)
- [Operational Semantics](Operational-Semantics)
- [Build and Packaging](Build-and-Packaging)
- [Tmux Guide](Tmux-Guide)
- [FAQ and Troubleshooting](FAQ-and-Troubleshooting)

## Chinese Pages

- [Wiki 首页](Home-CN)
- [安装指南](Setup-Guide-CN)
- [产品入口](Product-Surfaces-CN)
- [支持的 Agent](Supported-Agents-CN)
- [Model Profiles 与 Agent Launch](Model-Profiles-and-Agent-Launch-CN)
- [频道插件](Channel-Plugins-CN)
- [频道配置](Channel-Configuration-CN)
- [配置模型](Configuration-Model-CN)
- [Tunnel 配置](Tunnel-Configuration-CN)
- [认证与访问控制](Authentication-CN)
- [架构说明](Architecture-CN)
- [运行语义](Operational-Semantics-CN)
- [构建与打包](Build-and-Packaging-CN)
- [Tmux 指南](Tmux-Guide-CN)
- [FAQ 与故障排除](FAQ-and-Troubleshooting-CN)
