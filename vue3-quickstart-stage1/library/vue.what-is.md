# 什么是 Vue：声明式渲染与响应性

> 节点 `vue.what-is` · 阶段 1 · 预计 30 min · 复习权重 5/5

Vue（发音 /vjuː/，近于 view）是用于构建用户界面的 JavaScript 框架。它基于标准 HTML、CSS 与 JavaScript，提供**声明式**、**组件化**的模型。中文文档快速上手与简介将其核心概括为两点：声明式渲染与响应性。

## 你将掌握

- 能说明 Vue 解决的是「状态 ↔ UI」的关系描述，而不是手写零散 DOM 操作
- 能把 `createApp(...).mount('#app')` 认作应用入口心智
- 能在最小计数器里指出「声明」与「响应」分别体现在哪

## 目标 / 反目标

- **目标：** 建立正确的 Vue 入门心智模型。
- **反目标：** 不要求掌握 Router、Pinia、SSR 或组件通信进阶。

## 关键要点

- **声明式渲染：** 用模板描述最终 HTML 与状态的关系。
- **响应性：** 状态变化时，框架推导并更新相关 DOM。
- 学习指南默认你已基本熟悉 HTML/CSS/JS。

## 常见误解

- 把 Vue 当成 jQuery 式命令式 DOM 工具包。
- 认为必须先装齐生态才算「开始学 Vue」。

## 微实验

在演练场或 CDN 页运行计数器，确认点击后数字更新且你未手动改 DOM 文本。

## 主动回忆

- 两个核心功能是什么？
- createApp 与 mount 各自做什么？
- 为什么零基础不建议直接从框架入门？

## 依赖与下一步

无前置节点。建议接着看「渐进式框架」与「CDN / create-vue」两条线。

---

依据：[简介](https://cn.vuejs.org/guide/introduction.html)、[快速上手](https://cn.vuejs.org/guide/quick-start.html)。
