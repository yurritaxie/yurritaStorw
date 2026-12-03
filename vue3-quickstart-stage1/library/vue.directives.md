# 指令入门：参数、动态参数与修饰符

> 节点 `vue.directives` · 阶段 1 · 预计 40 min · 复习权重 4/5

指令是以 `v-` 为前缀的特殊 attribute，任务是在表达式变化时响应式更新 DOM。完整心智：**指令名 + 可选参数 + 表达式 + 可选修饰符**。

## 你将掌握

- 例子：`v-if`、`v-bind`、`v-on`、`v-html`
- 参数与简写：`:href`、`@click`
- 动态参数：`:[attrName]`、`@[eventName]`（注意语法限制）
- 修饰符：如 `@submit.prevent`

## 目标 / 反目标

- **目标：** 读懂并书写常用指令简写与 prevent 场景。
- **反目标：** 不要求自定义指令实现。

## 常见误解

- 把 `.prevent` 当成 CSS 类名。
- 在 DOM 内模板使用复杂动态参数触发 HTML 属性名限制。

## 微实验

表单 `@submit.prevent` + 链接 `:href`；可选尝试动态参数。

## 主动回忆

- 什么是指令？
- `@click` 的参数？
- `.prevent` 是什么？

## 依赖与下一步

建议先掌握：`vue.v-bind`。事件与表单细节见后续官方基础章节。

---

依据：[模板语法 · 指令](https://cn.vuejs.org/guide/essentials/template-syntax.html)。
