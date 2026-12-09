# Vue 3 开发规约

本规约定义 Vue 3 组合式 API、响应式安全边界、Composable 清理与模板渲染规范。状态库（推荐 Pinia）与工具链以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 组件范式与强类型契约

- **强制组合式 API**：新组件与重构组件 **必须** 使用 `<script setup lang="ts">` 与 Composition API， **禁止** 新增 Options API 或使用 `mixins` 造成来源不透明。
- **类型化 Props / Emits**： **必须** 使用基于 TypeScript 类型的 `defineProps<T>()`（配合 `withDefaults`）与 `defineEmits<T>()` 声明对外契约， **禁止** 运行时数组写法声明复杂 Props。

## 2. 响应式安全与计算属性边界

- **防解构丢失响应式**： **严禁** 直接解构 `reactive()` 对象或 Store 状态导致响应式追踪断裂；需要解构时 **必须** 使用 `toRefs()` / `storeToRefs()`，或直接通过 `props.xxx` / `computed` 访问。
- **纯净 `computed`**： `computed` getter 内 **绝不** 执行网络请求、修改外部状态或任何副作用，且 **必须** 保持返回值稳定无歧义。
- **单向数据流**： **禁止** 子组件直接修改 `props` 引用或跨模块直接篡改其他 Pinia Store 的内部 `state`，状态变更 **必须** 通过 `emit` 或 Store Action 显式触发。

## 3. Composable 生命周期与异步取消

- **作用域清理**：抽离可复用逻辑至 `useXxx` Composable 时，其内部注册的事件监听、定时器、观察者与 `AbortController` **必须** 在 `onUnmounted` 或 `onScopeDispose` 中成对释放，确保组件或 EffectScope 销毁时彻底取消在途异步任务。
- **防 `watch` 竞态**：在 `watch` / `watchEffect` 中发起异步请求时， **必须** 利用回调提供的 `onCleanup` 钩子取消上一次未完成请求。

## 4. 模板安全、渲染优化与测试

- **模板安全**： **严禁** 将未经过严格消毒的外部内容传入 `v-html`。
- **列表渲染纪律**： `v-for` **必须** 绑定唯一稳定 `:key`（可变更列表禁止使用 `index`）； **严禁** 将 `v-for` 与 `v-if` 写在同一元素上（应先用 `computed` 过滤或包裹 `<template>`）。
- **大列表与测试**：超长列表采用虚拟滚动，并结合 Vue DevTools 验证组件树重渲染开销；关键交互节点绑定 `data-testid`，使用 `@vue/test-utils` / Testing Library 完成组件行为验证。
