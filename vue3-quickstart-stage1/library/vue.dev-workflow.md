# 安装依赖、开发服务器与生产构建

> 节点 `vue.dev-workflow` · 阶段 1 · 预计 30 min · 复习权重 5/5

项目创建后：`cd` → 安装依赖 → `npm run dev` 启动开发服务器。发布前：`npm run build`，产物默认在 `./dist`。

## 你将掌握

- 包管理器等价命令（npm / pnpm / yarn / bun）
- dev 与 build 的职责切分
- 热更新是开发体验的一部分，不等于生产部署

## 目标 / 反目标

- **目标：** 本地跑通开发与一次生产构建。
- **反目标：** 不要求配置 Nginx/CDN 部署细节（另见生产环境部署指南）。

## 常见误解

- 把 dev server 当长期对外生产服务。
- 只会点浏览器预览，从未 build。

## 微实验

改文案看更新；执行 build 并查看 dist。

## 主动回忆

- 启动 dev 的三步？
- build 产物目录？
- dev vs build？

## 依赖与下一步

建议先掌握：`vue.create-vue`。接着：`vue.create-app`、`vue.tooling`。

---

依据：[快速上手](https://cn.vuejs.org/guide/quick-start.html)。
