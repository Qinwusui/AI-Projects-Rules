# DevOps 与基础设施工具（Docker / K8s / CI-CD / IaC）扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **容器化（Docker / Compose）、容器编排（Kubernetes / Helm）、CI/CD、Nginx 网关、Terraform/IaC 及监控告警** 场景下的落地细则。

> **按需读取硬约束**： **严禁** 一次性预读全部子细则；仅按当前修改的配置文件类型读取对应子文档。

> **与 [gpt.md](../../gpt.md) 的关键边界声明（强制生效）**：
> [gpt.md](../../gpt.md) 中“禁止创建 `.bak` 备份”仅适用于 Git 托管源码的中间编辑。在对**非 Git 托管的线上/运行环境配置、K8s 集群资源或基础设施状态**执行变更前， **必须** 先导出当前快照/备份并确认回滚命令与 `dry-run` / `plan` diff。

## 1. 启用与按需裁剪清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确镜像仓库、目标集群/环境名称、CI 门禁命令及本地 `.env` / `*.tfvars` 忽略规则。
- **按需裁剪**：若项目仅使用 Docker/Compose，可删除 `cicd_iac_ops.md`；若不使用 K8s 或 Terraform，可在对应子文档中裁剪不适用章节。

## 2. 子细则触发路由表

| 触发条件（何时才读） | 精确读取目标 | 核心内容 |
| :--- | :--- | :--- |
| 编写/修改 `Dockerfile*`、`docker-compose*.yml`、`.dockerignore`、K8s Manifest 或 Helm Chart | [docker_k8s.md](docker_k8s.md) | 禁 `:latest`、多阶段构建、非 root、K8s 配额/探针/Secret 安全、`diff/dry-run` 与回滚 |
| 编写/修改 CI/CD 流水线、Nginx 配置、`*.tf`（Terraform/IaC）或监控/告警规则 | [cicd_iac_ops.md](cicd_iac_ops.md) | CI 锁 SHA/OIDC、`nginx -t` + `reload`、Terraform 远端锁状态与防漂移、黄金指标 |
