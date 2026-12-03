# 通过 CDN 使用 Vue（全局构建与 ESM）

> 节点 `vue.cdn` · 阶段 1 · 预计 40 min · 复习权重 4/5

快速上手文档说明：可用 `<script>` 引入 CDN 构建，无构建步骤、设置简单，但**不能使用 SFC 语法**。

## 你将掌握

- 全局构建：`const { createApp } = Vue`
- ESM 构建：从 `vue.esm-browser.js` 导入；可用 import map 映射 `'vue'`
- ES module 需通过 `http://` 服务，不能依赖 `file://`

## 目标 / 反目标

- **目标：** 能手写无构建最小页面并理解限制。
- **反目标：** 不要求生产 CDN 优化与部署全案（见生产环境部署指南）。

## 关键要点

- 开发示例常用开发构建；生产使用需另读部署指南。
- 拆分模块时同样需要本地静态服务器。
- 极轻量渐进增强可了解 petite-vue（扩展阅读）。

## 常见误解

- CDN 页面直接写 `.vue` 文件。
- 用 file:// 打开 ESM 页面却排查「Vue 坏了」。

## 微实验

用 global 或 ESM 之一渲染 `{{ message }}`，经本地 HTTP 打开验证。

## 主动回忆

- 全局构建如何取 createApp？
- import map 解决什么问题？
- 无构建的主要限制？

## 依赖与下一步

建议先掌握：`vue.progressive`。需要 SFC / 完整 DX 时转向 create-vue。

---

依据：[快速上手 · 通过 CDN 使用 Vue](https://cn.vuejs.org/guide/quick-start.html)。
