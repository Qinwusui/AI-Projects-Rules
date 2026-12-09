# Web 前端技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **TypeScript / 现代 Web / Vite / React / Vue** 项目上的具体落地细则。

## 1. 启用与单框架裁剪清单

- **配置核对**：启用本扩展包时， **必须** 在 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」明确包管理器（推荐 `pnpm`，或 `npm` / `yarn`）、`build` / `typecheck` / `lint` / `test` 命令及需要复制到 Worktree 的本地文件（如 `.env.local`）。
- **单框架裁剪**：
  - 若项目仅使用 **React**， **必须** 删除 `vue.md`；
  - 若项目仅使用 **Vue**， **必须** 删除 `react.md`；
  - 纯原生 TS 或其他前端框架可仅保留 `typescript_web.md`。

## 2. 子规约索引

1. **[TypeScript 与通用 Web 平台规约](typescript_web.md)**
   - `strict: true`、禁止 `any` 与非空断言 `!`、穷尽 `switch` + `never`
   - XSS 防护、前端凭据安全、`AbortController` 取消与超时边界
   - 锁定 Lockfile、静态门禁、无障碍与 `data-testid`、Lighthouse/Core Web Vitals 第四级实测
2. **[React 开发规约](react.md)**
   - 服务端状态与本地 UI 状态分离、`useEffect` 清理与防竞态
   - 列表稳定 `key`、按 Profiler 实测做 Memoization、ErrorBoundary 与 Testing Library
3. **[Vue 3 开发规约](vue.md)**
   - `<script setup lang="ts">`、强类型 `defineProps`/`defineEmits`、禁 Options API
   - 防解构丢响应式、`computed` 零副作用、Composable `onScopeDispose` 清理与 Pinia 边界
