# `<script setup>` 语法入门

> 节点 `vue.script-setup` · 阶段 1 · 预计 35 min · 复习权重 5/5

`<script setup>` 是单文件组件中配合组合式 API 的编译期语法糖：顶层的导入、变量与函数可直接用于模板，免去繁琐的 `return`。

## 你将掌握

- 为何它比手写 `setup()` 返回对象更省事
- 脚本中操作 ref 仍需 `.value`，模板顶层自动解包
- 无 SFC 时仍可在 `setup()` 选项使用组合式 API

## 目标 / 反目标

- **目标：** 能把简单 Options 组件改写成 `<script setup>`。
- **反目标：** 不要求 `defineProps` / `defineEmits` 等进阶宏（后续阶段）。

## 常见误解

- 脚本里忘记 `.value`。
- 以为它是运行时新全局 API。

## 微实验

改写计数/开关组件，确认行为一致。

## 主动回忆

- 相对 `setup()` return 的便利？
- 脚本 vs 模板如何对待 ref？
- 没有 SFC 能否用组合式？

## 依赖与下一步

建议先掌握：`vue.sfc`、`vue.api-styles`。接着：`vue.ref`。

---

依据：[响应式基础 · `<script setup>`](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html)、[简介](https://cn.vuejs.org/guide/introduction.html)。
