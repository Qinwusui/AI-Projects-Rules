# AI-Projects-Rules

一套面向 AI 辅助编程与多 Agent 协作的**跨项目工程治理与开发规约套件**，采用「**全技术栈通用内核 + 可选技术栈扩展**」设计，帮助团队将严谨的架构纪律、Git Worktree 隔离、编码防差错红线与四级交付验证体系直接复用到任意新项目或存量项目中。

## 核心作用与设计理念

在 AI 参与日常开发的工程中，常见痛点是“规范约束靠口头、AI 猜测意图直接改代码、跨分支/主干污染、过度自审或跳过验证门禁”。本仓库通过可机器直接执行的 Markdown 规约体系解决以下问题：

1. **同等刚性与例外交互机制**：明确定义 `必须 / 绝不 / 禁止 / 总是` 强制力等级；任何特殊情况需破例时，强制 AI 停止并采用交互式问答提供选项，由开发者决策。
2. **意图澄清防猜测**：遇到新名词、新功能、重构倾向或不明确指令时，强制先停下来进行多选问答与影响面推演，严禁靠猜改代码。
3. **主分支保护与 Git Worktree 自动隔离**：严禁直接在受保护主分支修改或提交；改动代码前自动创建独立 Worktree 并检出 `<类型>/<任务名_YYYYMMDD>` 分支（统一覆盖 `feat / fix / hotfix / refactor / release / other`），自动复制 `.env`、`local.properties` 等本地忽略文件。
4. **架构演进与防熵增守则**：沉淀技术准入三问、存量历史模块豁免与渐进绞杀红线（禁在存量堆新业务）、宿主作用域与异步取消联动、契约先于实现与反向质询三问。
5. **构建确定性与四级交付验证**：规范增量缓存优先、`clean` 触发边界、Windows PowerShell UTF-8 防乱码、单测 → UI/集成自动化 → 真机/人工 Checklist → 性能重构同口径实测基线。
6. **按需读取 (Progressive Disclosure) 防上下文膨胀**：将 11 套技术栈列表下沉至二级路由 [stacks/INDEX.md](docs/agents/stacks/INDEX.md)，根目录 [AGENTS.md](AGENTS.md) 仅保留极简总纲与「任务/后缀触发路由表」，明确**纯问答 0 额外读取**、**白名单隔离**及**禁止全量预读**硬禁令，避免无关技术栈与模板占用 AI 上下文窗口。
7. **唯一事实源与多 AI 工具兼容**：以根目录 [AGENTS.md](AGENTS.md) 的「项目覆写配置区」为唯一事实源，配合 [AI 一键接入指南](docs/agents/SETUP_BY_AI.md) 为 Codex / Antigravity / Claude Code / Cursor 提供按需桥接片段。

## 目录结构

```text
.
├── AGENTS.md                                      # 顶层总纲（唯一事实源 + 项目覆写配置区 + 模块索引）
├── README.md                                      # 本仓库说明（套用到其他项目时请勿覆盖目标项目自带 README）
├── .gitignore                                     # 预置 /temp/、.worktrees/ 与常见凭据/构建忽略规则
└── docs/agents/
    ├── SETUP_BY_AI.md                             # 新项目 3 步接入、AI 一键扫描适配指令、多工具桥接片段
    ├── architecture.md                            # 通用架构原则、技术准入三问、存量渐进绞杀、宿主作用域取消
    ├── coding_git.md                              # 主分支保护、Worktree 隔离、通用编码/脱敏/注释、Lint 门禁、PR 规范
    ├── build_test.md                              # 构建缓存、确定性发版、UTF-8 防乱码、四级验证门禁、并发原则
    ├── gpt.md                                     # GPT 系列模型去冗余单通规范（中文，不豁免构建/测试/Lint 门禁）
    ├── gpt_en.md                                  # GPT Execution Mode Rules（英文，不豁免门禁）
    ├── templates/
    │   ├── domain_contract.md                     # 通用领域/状态机/队列契约模板
    │   └── stack_extension.md                     # 新增其他技术栈扩展的编写骨架
    └── stacks/                                    # 可选技术栈扩展（内置 11 套，按需读取与裁剪）
        ├── INDEX.md                               # 二级技术栈路由清单（特征文件/后缀 -> 目标栈，白名单已配时禁读）
        ├── android_kotlin/                        # Android / Kotlin / Compose / Koin / Gradle（含 4 份子细则）
        │   └── README.md
        ├── web_frontend/                          # Web 前端（含 typescript_web.md、react.md、vue.md）
        │   └── README.md
        ├── java_spring/                           # Java / Spring Boot 后端
        │   └── README.md
        ├── go_backend/                            # Go 后端 / CLI
        │   └── README.md
        ├── python/                                # Python 后端 / 脚本 / AI 工程
        │   └── README.md
        ├── flutter_dart/                          # Flutter / Dart 跨端
        │   └── README.md
        ├── ios_swift/                             # iOS / Swift / SwiftUI 原生
        │   └── README.md
        ├── lua/                                   # Lua 5.x / LuaJIT / OpenResty / 热更 / 嵌入式
        │   └── README.md
        ├── platformio_embedded/                   # PlatformIO 嵌入式 (C/C++)
        │   └── README.md
        ├── linux_ops/                             # Linux 运维与 Shell 脚本
        │   └── README.md
        └── devops_infra/                          # Docker / K8s / Helm / CI-CD / Nginx / Terraform / 监控
            └── README.md
```

## 快速套用到其他项目

1. **复制规约文件**：将本仓库根目录的 [AGENTS.md](AGENTS.md) 与 `docs/agents/` 目录完整复制到目标项目根目录（**注意不要覆盖目标项目自己的 `README.md`**）。
2. **确认忽略规则**：确保目标项目的 `.gitignore` 包含 `/temp/` 与 `.worktrees/`（可直接参考本仓库的 [.gitignore](.gitignore)）。
3. **触发 AI 一键初始化**：在目标项目中打开 AI 编程助手，发送 [AI 一键接入指南](docs/agents/SETUP_BY_AI.md) 第 2 节的初始化指令，由 AI 自动扫描仓库、通过交互问答确认配置、回填 `AGENTS.md`「项目覆写配置区」，并按需裁剪或基于 [技术栈扩展模板](docs/agents/templates/stack_extension.md) 新增对应技术栈规范。
