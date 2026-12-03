# reactive()、深层响应与选型

> 节点 `vue.reactive` · 阶段 1 · 预计 40 min · 复习权重 4/5

`reactive()` 让对象本身成为响应式代理。它有明确局限，因此文档建议**以 `ref()` 作为声明状态的主要 API**。

## 你将掌握

- `reactive` 只能用于对象类型
- 不能随意整体替换代理对象
- 解构原始属性会丢失响应性连接
- 与 `ref` 的选型理由

## 目标 / 反目标

- **目标：** 能说明何时用 reactive、为何默认更推荐 ref。
- **反目标：** 不要求掌握 `shallowReactive` 全套性能案例。

## 常见误解

- 替换整个 reactive 对象还以为视图会更新。
- 解构后仍当响应式变量用。

## 微实验

演示解构丢响应，再改回通过代理属性修改。

## 主动回忆

- reactive 能否包原始值？
- 整体替换的风险？
- 为何推荐 ref 为主？

## 依赖与下一步

建议先掌握：`vue.ref`。Stage1 收束后进入官方「条件渲染 / 列表渲染」等基础续篇。

---

依据：[响应式基础 · reactive()](https://cn.vuejs.org/guide/essentials/reactivity-fundamentals.html)。
