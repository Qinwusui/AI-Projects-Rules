# 新项目接入与 AI 一键初始化指南

本指南说明如何将本套工程规约套件快速接入任意新项目，并指导目标项目的 AI 自动完成仓库扫描、配置回填与技术栈裁剪。

## 1. 开发者 3 步快速接入

1. **整包复制**：将 `AGENTS.md` 与 `docs/agents/` 目录完整复制到目标项目的仓库根目录（注意仅复制 `AGENTS.md` 与 `docs/agents/`，不要覆盖目标项目现有的 `README.md`）。
2. **确认忽略规则**：确保目标项目的 `.gitignore` 已包含 `temp/`（以及如 `.worktrees/` 等本地临时目录）。
3. **触发 AI 初始化**：在目标项目中打开 AI 编程助手，发送第 2 节的「AI 一键初始化指令」，通过交互式问答确认后即可投入使用。

## 2. 给目标项目 AI 的一键初始化指令

将以下指令直接发送给目标项目中的 AI 助手执行：

```text
请严格按照 `AGENTS.md` 和 `docs/agents/SETUP_BY_AI.md` 初始化本项目的 AI 工程规约：
1. 只读扫描当前仓库：
   - 检查 Git 主分支名称（main / master / prod 等）及分支保护现状；
   - 检查 .gitignore 中需要复制到 Worktree 的本地配置文件（如 .env、local.properties 等）；
   - 识别项目技术栈、构建工具、测试命令、Lint/静态分析命令、模块分层目录、日志设施、序列化与 DI 框架；
   - 检查是否已存在其他 AI 规则文件（如 CLAUDE.md、.cursor/rules 等）。
2. 先用交互式多选问答向我逐项确认：
   - 受保护主分支与默认构建/测试/Lint 命令；
   - 需要保留或移除的 docs/agents/stacks/ 技术栈扩展（当前内置 11 套：android_kotlin、web_frontend、java_spring、go_backend、python、flutter_dart、ios_swift、lua、platformio_embedded、linux_ops、devops_infra；若命中多框架子包如 web_frontend，进一步确认仅保留 react.md 或 vue.md；若未内置，基于 docs/agents/templates/stack_extension.md 新建）；
   - 是否需要启用其他 AI 工具桥接文件。
3. 经我确认后：
   - 回填 `AGENTS.md` 中的「项目覆写配置区 (Project Profile)」与模块索引；
   - 清理所有未启用的技术栈扩展目录（以及多框架包内未使用的子文档）；
   - 如核心业务存在复杂状态机或不可妥协的队列/一致性约束，提示我后续可基于 `docs/agents/templates/domain_contract.md` 建立领域契约。
```

## 3. 多 AI 工具桥接片段（以 `AGENTS.md` 为唯一事实源）

为避免多份规则文件同时维护产生漂移， **禁止** 将规约正文复制到多个 AI 工具配置文件中。其他 AI 工具配置文件 **必须** 仅作为极简指针指向 [AGENTS.md](../../AGENTS.md)。

### 3.1 Claude Code (`CLAUDE.md`)

```markdown
# Claude Code 项目入口

本仓库以根目录 [AGENTS.md](AGENTS.md) 及 `docs/agents/` 作为唯一工程规约事实源。
在执行任何分析、修改、构建或提交前，必须完整阅读并严格遵守 [AGENTS.md](AGENTS.md) 及其索引的所有细则。
```

### 3.2 Cursor (`.cursor/rules/agents.mdc`)

```markdown
---
description: 加载项目唯一工程规约事实源 AGENTS.md
globs: "**/*"
alwaysApply: true
---

本项目所有编码、架构、Git Worktree 隔离、构建验证与交互规范均以仓库根目录 `AGENTS.md` 及其引用的 `docs/agents/` 文档为准。执行任何任务前必须先阅读并严格遵守 `AGENTS.md`。
```

### 3.3 GitHub Copilot / Windsurf / 其他助手

在对应自定义指令文件中写入：

```markdown
请始终优先阅读并严格遵守仓库根目录的 `AGENTS.md` 及其 `docs/agents/` 下的模块化工程规约。遇到不明确需求、新名词或架构重构时，必须先通过交互式问答与用户确认。
```
