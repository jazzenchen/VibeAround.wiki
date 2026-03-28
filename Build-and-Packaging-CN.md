# 构建与打包

## 主要开发流程

```bash
cd src
bun install
bun run prebuild
bun run dev
```

## 补充说明

- channel plugin 可以声明自己的 build 命令
- plugin manifest 会声明运行入口
- 构建后的用户插件从 `~/.vibearound/plugins/<channel>/dist/main.js` 加载
