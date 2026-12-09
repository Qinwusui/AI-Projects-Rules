# TypeScript 与通用 Web 平台规约

本细则补充 [通用架构规约](../../architecture.md) 与 [通用编码纪律](../../coding_git.md) 在现代 Web 前端工程中的硬性约束。具体工具链与框架以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. TypeScript 类型安全红线

- **严格模式**：`tsconfig.json` **必须** 开启 `"strict": true`（含 `noImplicitAny`、`strictNullChecks`）。
- **禁止 `any` 与非空断言 `!`**： **绝不** 使用 `any` 绕过类型检查， **绝不** 使用非空断言 `!` 掩盖空值隐患。来源不明的外部数据（API 响应、URL 参数、本地存储） **必须** 声明为 `unknown`，并在边界处使用运行时 Schema 校验（如 Zod / Valibot，以项目覆写区为准）收窄类型。
- **公共契约显式导出**：公共函数、Hooks/Composables 与 API Client **必须** 显式声明入参、返回值类型并导出 `interface` / `type`。
- **穷尽分支**：联合类型与状态机在 `switch` 中 **必须** 穷尽所有分支，并在 `default` 分支使用 `never` 断言，确保新增状态时编译期立即报错。

## 2. Web 安全与异步取消纪律

- **XSS 防护**： **严禁** 将未经过严格净化的外部字符串写入 `innerHTML`、`dangerouslySetInnerHTML`、`v-html` 或动态 `eval` / `new Function`。
- **凭据与敏感信息**： **严禁** 在前端代码或客户端环境变量中硬编码密钥/Private Key； **禁止** 将高危会话凭据明文暴露在易受 XSS 窃取的存储中而无同源/HttpOnly 防护；错误日志上报前 **必须** 脱敏。
- **请求取消与超时**：所有异步 HTTP 请求 **必须** 支持 `AbortController` 取消并配置合理超时；组件卸载、路由切换或筛选条件变更时 **必须** 中止在途旧请求，禁止旧请求晚到覆盖新状态（竞态脏写）。

## 3. 包管理、构建与测试门禁

- **唯一包管理器与 Lockfile**：项目 **必须** 锁定单一包管理器与 Lockfile（推荐 `pnpm` + `pnpm-lock.yaml`）， **严禁** 混用 `npm` / `yarn` / `pnpm` 生成多份锁文件。
- **静态检查零新增**：提交前 **必须** 对受影响范围执行类型检查（`tsc --noEmit`）与 Lint/格式化检查（如 ESLint + Prettier 或 Biome），Error 必须本地清零。
- **无障碍与稳定测试索引**：交互元素 **必须** 使用语义化 HTML（`<button>` / `<a>` / `<label>`）并保证键盘可达与必要 ARIA 属性；自动化测试定位统一使用 `data-testid` 或 ARIA Role， **严禁** 依赖易变的 CSS 类名或视觉层级选择器。

## 4. 第四级性能优化实测标准

触发 [构建与测试验证规约](../../build_test.md) 第四级强制度量时，Web 项目 **必须** 提供优化前后同口径实测数据：

1. **Core Web Vitals**：使用 Lighthouse 或 Chrome DevTools Performance 对比 `LCP`、`INP`、`CLS` 绝对数值；
2. **产物体积**：输出构建产物分包（Bundle / Chunk）Gzip/Brotli 大小对比；
3. **内存泄漏**：使用 Chrome DevTools Memory Heap Snapshot 验证路由/弹窗多次进出后无 Detached DOM 与游离监听器残留。
