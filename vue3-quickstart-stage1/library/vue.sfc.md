# 单文件组件（SFC）结构与价值

> 节点 `vue.sfc` · 阶段 1 · 预计 40 min · 复习权重 5/5

`*.vue` 单文件组件把模板、逻辑与样式封装在同一文件：`<script>`、`<template>`、`<style>`。这是启用构建工具的 Vue 项目的官方推荐组织方式。

## 你将掌握

- SFC 三块结构与职责
- 必须经编译（如 Vite / `@vue/compiler-sfc`）变为标准 JS 模块与 CSS
- 收益：内聚、预编译模板、作用域 CSS、HMR、更好的 IDE 支持等

## 目标 / 反目标

- **目标：** 会新建并注册一个局部 SFC 组件。
- **反目标：** 不要求自定义 loader 或手写 compiler 配置。

## 常见误解

- 教条地认为 HTML/CSS/JS 必须按文件类型分成三层才算分离关注点。
- 在无构建环境期望直接加载 `.vue`。

## 微实验

新建 `HelloWorld.vue`，在 `App.vue` 引入，并尝试 `scoped` 样式。

## 主动回忆

- 三块分别是什么？
- 为何不能直接当静态文件打开？
- 举两条 SFC 优点？

## 依赖与下一步

建议先掌握：`vue.create-app`、`vue.api-styles`。接着：`vue.script-setup`、模板语法。

---

依据：[单文件组件](https://cn.vuejs.org/guide/scaling-up/sfc.html)、[简介](https://cn.vuejs.org/guide/introduction.html)。
