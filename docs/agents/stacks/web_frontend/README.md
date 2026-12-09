# Web 前端技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **TypeScript / 现代 Web / Vite / React / Vue** 项目上的具体落地细则。

> **按需读取硬约束**： **严禁** 同时读取 `react.md` 与 `vue.md`；仅按下方路由表读取当前项目实际使用的框架与任务层面细则。

## 1. 启用与单框架裁剪清单

- **配置核对**：启用本扩展包时， **必须** 在 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」明确包管理器（推荐 `pnpm`，或 `npm` / `yarn`）、`build` / `typecheck` / `lint` / `test` 命令及需要复制到 Worktree 的本地文件（如 `.env.local`）。
- **单框架裁剪**：
  - 若项目仅使用 **React**， **必须** 删除 `vue.md`；
  - 若项目仅使用 **Vue**， **必须** 删除 `react.md`；
  - 纯原生 TS 或其他前端框架可仅保留 `typescript_web.md`。

## 2. 子细则触发路由表

| 触发条件（何时才读） | 精确读取目标 | 核心内容 |
| :--- | :--- | :--- |
| 编写/修改 TS 类型、工具函数、网络请求、`tsconfig`、包管理、XSS/安全或 Web 性能实测 | [typescript_web.md](typescript_web.md) | `strict: true`、禁 `any`/`!`、XSS 防护、`AbortController`、Lockfile、Lighthouse |
| 编写/修改 React 组件（`*.tsx` / `*.jsx`）、Hooks、服务端状态或 ErrorBoundary | [react.md](react.md) | 状态分层、`useEffect` 清理、稳定 `key`、按需 Memo、ErrorBoundary |
| 编写/修改 Vue 3 组件（`*.vue`）、Composables 或 Pinia Store | [vue.md](vue.md) | `<script setup lang="ts">`、防解构丢响应式、`onScopeDispose` 清理、`v-for` 规范 |
