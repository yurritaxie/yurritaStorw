# 响应式基础：ref()

> 节点 `vue.ref` · 阶段 1 · 预计 40 min · 复习权重 5/5

组合式 API 推荐用 `ref()` 声明响应式状态。`ref` 返回带 `.value` 的对象；Vue 借此追踪读取并在修改时触发更新。

## 你将掌握

- 脚本：`count.value`
- 模板顶层自动解包
- 为何普通 `let` 无法自动驱动视图

## 目标 / 反目标

- **目标：** 独立写出 `<script setup>` 计数器并解释 `.value`。
- **反目标：** 不要求深入响应式底层实现或 `shallowRef` 性能调优。

## 关键要点

- 默认深层响应：改嵌套对象/数组也能触发更新
- DOM 更新异步批量；需要等待时可用 `nextTick`

## 常见误解

- 对 ref 对象直接 `count++`。
- 改普通变量期望模板更新。

## 微实验

实现 increment，并在函数内打印 `count.value`。

## 主动回忆

- 脚本如何读写 ref？
- 模板为何常省略 `.value`？
- `.value` 对追踪的意义？

## 依赖与下一步

建议先掌握：`vue.script-setup`。接着：`vue.reactive`。

---

依据：[响应式基础](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html)。
