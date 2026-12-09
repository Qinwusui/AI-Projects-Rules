# 项目核心纪律与 AI 协作总则

本文件为项目 AI 协作与工程治理的顶层规范总纲（唯一事实源）。AI 与开发者 **必须** 严格遵守本文件定义的协作纪律，并通过模块化细则索引遵循各技术维度的规范要求。

> **新项目接入提示**：将本文件与 `docs/agents/` 整包复制到目标仓库根目录后，可直接让 AI 阅读并执行 [AI 一键初始化指引](docs/agents/SETUP_BY_AI.md)，自动扫描项目特征并填充下方的「项目覆写配置区」。

## 1. 规约强制力定义

- **`必须`**：强制遵守，不得违反。
- **`绝不`**：严格禁止使用或编写，不得违反。
- **`禁止`**：严格禁止使用或编写，不得违反。
- **`总是`**：在任何情况下均应持续遵守，不得违反。
- **特殊例外处理机制**：针对具体业务、实现或代码，如果存在确实必须违反上述约定的特殊情况， **必须** 立即停止直接修改，采用交互式问答告知用户冲突点、原因及可用替代方案，由用户确认后方可执行。

## 2. 项目覆写配置区 (Project Profile)

本配置区为项目级参数的唯一覆写入口，未覆写时直接采用默认值。所有子规约均引用本表配置。

| 配置项 | 当前项目值（默认值） | 说明 |
| :--- | :--- | :--- |
| **受保护主分支** | `main` | 受保护主干分支（如 `main`、`master`、`prod`），严禁直接修改或提交 |
| **Worktree 复制的忽略文件** | `.env`, `.env.local`, `local.properties` | 创建 Git Worktree 后需从主工作区按需复制的本地环境/SDK 配置文件 |
| **默认构建验证命令** | `./gradlew testDebugUnitTest`（按项目实际命令覆写） | 长任务或日常编译验证时的基准命令，无需每次重复询问 |
| **默认静态检查 (Lint) 命令** | `./gradlew lint`（按项目实际命令覆写） | 提交前针对受影响模块执行的静态检查命令 |
| **统一日志设施与脱敏入口** | 项目统一 Logger / 脱敏工具类（禁止 `println`/原生调试打印） | 业务与核心模块必须使用的日志封装入口 |
| **启用的技术栈扩展** | 按需从第 7.3 节 11 套内置扩展中启用（未启用目录可删除） | 根据项目实际技术栈启用或移除 `docs/agents/stacks/` 下的对应目录 |
| **项目领域硬契约索引** | 按需在 `docs/agents/contracts/` 下新增（参考 [领域契约模板](docs/agents/templates/domain_contract.md)） | 核心状态机、队列、资金/安全等不可妥协的业务硬契约 |
| **临时文件目录** | `temp/` | 调试、排错、中间产物统一存放目录（必须配置在 `.gitignore` 中） |

## 3. 交互与响应规范 (Answers)

- 回答时 **必须** 使用简短、准确的中文。
- 严格控制 Token 用量， **禁止** 在控制台输出大量冗长代码。
- 涉及文件与代码符号时， **必须** 使用可点击的 Markdown 链接（例如 `[AGENTS.md](AGENTS.md)`）。

## 4. 意图分析与全量交互式问答 (Commands & Intents)

- **全量严格执行**：不论任务大小，只要出现新名词、新功能或重构倾向，一律 **必须** 先停下来进行多选问答交互确认。
- **意图消除模糊**：用户向你提出指令时， **必须** 在深入执行前分析意图。对于任何不明确的指令， **必须** 通过交互式问答以选项形式让用户确认， **严禁** 猜测用户意图。
- **新概念/新名词稳定性评估**：用户在会话中提出新概念或上下文中不存在的名称时， **必须** 先检查其使用范围与作用，具备发散思维，通过交互式问答提示潜在风险与建议方案。
- **重构与新增功能推演**：提出重构或新增功能时， **必须** 检查现有工程的适配度及类似可复用逻辑，通过交互式问答提出影响面与应对方案后再执行。

## 5. 主分支保护与 Git Worktree 隔离

- 开始任何代码改动前， **必须** 先阅读 [编码纪律与 Git 工作流规约](docs/agents/coding_git.md) 与 [架构与状态管理规约](docs/agents/architecture.md)。
- **主分支铁律**：以「项目覆写配置区」中的受保护主分支为准， **严禁直接在受保护主分支上修改、提交或推送代码**。
- **自动 Worktree 检出**：
  - AI 在修改代码前， **必须** 自动创建 Git Worktree 并检出对应分支，实现工作区绝对隔离。
  - 创建 Worktree 后， **必须** 将「项目覆写配置区」声明且存在的本地忽略文件复制到新 Worktree，确保构建与运行环境正常。
  - 分支命名规范（统一 `<类型>/<任务名_YYYYMMDD>`）：
    - 功能开发：`feat/<任务名_YYYYMMDD>`
    - 缺陷修复：`fix/<任务名_YYYYMMDD>`
    - 紧急修复：`hotfix/<任务名_YYYYMMDD>`
    - 架构重构：`refactor/<任务名_YYYYMMDD>`
    - 发布准备：`release/<任务名_YYYYMMDD>`
    - 其他任务：`other/<任务名_YYYYMMDD>`

## 6. AI 工具链与自适应降级 (Tools & MCP)

- **创建子代理约束**：创建子代理时， **必须** 继承主代理的模型和推理强度， **禁止** 显式覆盖。
- **工具链自适应双轨降级**：
  - 解耦规约，不硬编码具体第三方 MCP 工具名称。
  - 若运行环境中已挂载 IDE / MCP 扩展能力， **必须** 优先使用其高级功能（如符号查找、语义搜索、重构与工程构建）。
  - 若当前环境无 MCP 或工具不可用， **必须** 自动无缝降级使用命令行与原生文件操作工具，保证开发与验证任务不中断。

## 7. 模块化规约索引 (Docs Index)

工程开发、架构与交付细则按职责模块化下沉至 `docs/agents/` 目录，开发与审查时 **必须** 严格对照执行：

### 7.1 通用内核规约
1. **[AI 一键初始化与多工具接入指南](docs/agents/SETUP_BY_AI.md)**：新项目快速接入、AI 自动扫描回填配置区、多 AI 工具桥接片段。
2. **[架构与状态管理规约](docs/agents/architecture.md)**：技术准入三问、通用分层与单向依赖、存量豁免与渐进绞杀、宿主生命周期与异步取消、架构师反熵增守则。
3. **[编码纪律与 Git 工作流规约](docs/agents/coding_git.md)**：主分支保护与 Worktree 隔离、统一分支规范、导入/防破坏/类型安全/日志脱敏/资源释放/注释纪律、提交前 Lint 零新增门禁、PR 单一职责与 `temp/` 清理。
4. **[构建与测试验证规约](docs/agents/build_test.md)**：构建基准与确定性发版、跨平台 UTF-8 编码防乱码、增量缓存与 `clean` 边界、四级交付验证机制、通用异步并发原则。
5. **[GPT 系列模型执行规范](docs/agents/gpt.md)** / **[GPT Execution Mode Rules](docs/agents/gpt_en.md)**：消除长任务过度自审与冗余 I/O 校验（仅去冗余，不豁免编译/测试/Lint 门禁）。

### 7.2 通用契约与扩展模板
6. **[领域与状态机契约模板](docs/agents/templates/domain_contract.md)**：沉淀单一事实来源、状态枚举、硬约束、禁令、故障恢复与回归索引的标准骨架。
7. **[技术栈扩展编写模板](docs/agents/templates/stack_extension.md)**：为其他技术栈（Web/Go/Java/Python/iOS 等）新增扩展规约的标准骨架。

### 7.3 可选技术栈扩展（按项目实际启用）
8. **客户端与跨端**
   - **[Android / Kotlin 技术栈扩展](docs/agents/stacks/android_kotlin/README.md)**：Android 分层/MVI/KMP/WebView 桥、Jetpack Compose、Koin/SPI、Gradle 多变体与协程/性能实测。
   - **[Web 前端技术栈扩展](docs/agents/stacks/web_frontend/README.md)**：TypeScript 严格类型/XSS 防护/AbortController、React Hooks 与渲染优化、Vue 3 `<script setup>` 与响应式边界。
   - **[Flutter / Dart 跨端技术栈扩展](docs/agents/stacks/flutter_dart/README.md)**：健全空安全、不可变状态、Widget 拆分、`mounted` 安全与 Profile 真机实测。
   - **[iOS / Swift / SwiftUI 原生技术栈扩展](docs/agents/stacks/ios_swift/README.md)**：值类型与防循环引用、`@MainActor` 与结构化并发、SwiftUI 状态所有权与 Instruments 实测。
9. **后端与脚本**
   - **[Java / Spring Boot 后端扩展](docs/agents/stacks/java_spring/README.md)**：Entity/DTO 隔离、构造器注入、`@Transactional` 防失效、有界线程池、SLF4J 脱敏与 JFR/JMH 基线。
   - **[Go 后端技术栈扩展](docs/agents/stacks/go_backend/README.md)**：`cmd/internal/pkg` 分层、`ctx` 第一参数、防 Goroutine 泄漏与优雅停机、错误处理、`-race` 与 `pprof`。
   - **[Python 后端与工程化扩展](docs/agents/stacks/python/README.md)**：虚拟环境与锁文件、全量类型注解、禁协程阻塞事件循环、Schema/ORM 隔离、`ruff/mypy/pytest`。
   - **[Lua 技术栈扩展](docs/agents/stacks/lua/README.md)**：严格 `local`、版本兼容、数组空洞禁令、`pcall` 边界、热路径零短命分配及 OpenResty/游戏/嵌入式宿主边界。
10. **嵌入式与运维基础设施**
    - **[PlatformIO 嵌入式 (C/C++) 扩展](docs/agents/stacks/platformio_embedded/README.md)**：HAL 解耦、`native` 单测、ISR 五禁令、防 `millis()` 回绕、静态内存、Flash 磨损保护与锁版本。
    - **[Linux 运维与 Shell 脚本扩展](docs/agents/stacks/linux_ops/README.md)**：`set -euo pipefail`、`shellcheck`、生产变更先备份防失联（豁免 `gpt.md` 禁备份条款）、`systemd` 与最小权限。
    - **[DevOps 与基础设施工具扩展](docs/agents/stacks/devops_infra/README.md)**：Docker/Compose（禁 `:latest`/非 root）、K8s/Helm（配额/探针/Secret 防明文）、CI/CD、Nginx、Terraform/IaC 与监控告警。
