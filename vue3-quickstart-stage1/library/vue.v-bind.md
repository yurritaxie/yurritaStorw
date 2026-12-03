# v-bind 与 Attribute 绑定

> 节点 `vue.v-bind` · 阶段 1 · 预计 35 min · 复习权重 4/5

双大括号不能用在 HTML attribute 上。响应式绑定 attribute 使用 `v-bind`，常用简写 `:`。

## 你将掌握

- `v-bind:id` / `:id`
- `null`/`undefined` 时移除 attribute
- 布尔 attribute 行为；`v-bind="obj"` 批量绑定
- Vue 3.4+ 同名简写 `:id`（当属性名与变量同名）

## 目标 / 反目标

- **目标：** 会绑定动态 id/disabled/class 等常见 attribute。
- **反目标：** 不要求 class/style 对象语法的全部边角（可后读官方进阶段）。

## 常见误解

- 在 attribute 里写 Mustache。
- 以为 `:` 前缀会原样出现在最终 DOM。

## 微实验

用 `:disabled` 与对象形式绑定，观察 DevTools 中 attribute 变化。

## 主动回忆

- 动态 id 怎么写？
- null 绑定时？
- 不带参数的 v-bind？

## 依赖与下一步

建议先掌握：`vue.template-text`。接着：`vue.directives`。

---

依据：[模板语法 · Attribute 绑定](https://cn.vuejs.org/guide/essentials/template-syntax.html)。
