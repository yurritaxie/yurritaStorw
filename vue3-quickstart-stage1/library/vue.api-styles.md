# 选项式 API 与组合式 API

> 节点 `vue.api-styles` · 阶段 1 · 预计 40 min · 复习权重 4/5

Vue 组件可用**选项式 API**或**组合式 API**书写。二者是同一底层系统的两套接口；选项式实际上建立在组合式之上。

## 你将掌握

- Options：`data` / `methods` / 生命周期，经 `this` 访问
- Composition：导入 API 函数；SFC 中常配 `<script setup>`
- 官方建议：完整 SPA + 构建更推荐组合式 + SFC；低复杂度/无构建可用选项式

## 目标 / 反目标

- **目标：** 能读懂并互译最小计数器的两种写法。
- **反目标：** 不要求深入组合式可复用模式（composables）设计。

## 常见误解

- 以为学一种就不能读另一种。
- 以为是两套互斥运行时。

## 微实验

同一计数器用两种风格各写一版并列表对应关系。

## 主动回忆

- Options 状态/方法放哪？
- `<script setup>` 如何把变量给模板？
- SPA 场景更推荐什么？

## 依赖与下一步

建议先掌握：`vue.what-is`。create-vue 默认示例走组合式，故后续节点以此为主。

---

依据：[简介 · API 风格](https://cn.vuejs.org/guide/introduction.html)。
