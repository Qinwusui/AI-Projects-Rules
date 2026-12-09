# DevOps 与基础设施工具（Docker / K8s / CI-CD / IaC）扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **容器化（Docker / Compose）、容器编排（Kubernetes / Helm）、CI/CD、Nginx 网关、Terraform/IaC 及监控告警** 场景下的落地细则。

> **与 [gpt.md](../../gpt.md) 的关键边界声明（强制生效）**：
> [gpt.md](../../gpt.md) 中“禁止创建 `.bak` 备份”仅适用于 Git 托管源码的中间编辑。在对**非 Git 托管的线上/运行环境配置、K8s 集群资源或基础设施状态**执行变更前， **必须** 先导出当前快照/备份并确认回滚命令与 `dry-run` / `plan` diff。

## 1. 启用与按需裁剪清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确镜像仓库、目标集群/环境名称、CI 门禁命令及本地 `.env` / `*.tfvars` 忽略规则。
- **按需裁剪**：
  - 若项目仅使用 Docker/Compose，可删除 `cicd_iac_ops.md` 或保留所需章节；
  - 若项目暂不使用 Kubernetes 或 Terraform，可将对应章节标记为不适用或直接裁剪。

## 2. 子规约索引

1. **[Docker、Compose 与 Kubernetes / Helm 规约](docker_k8s.md)**
   - 禁 `:latest`、多阶段构建、非 root 容器用户、`.dockerignore` 防密钥打入镜像
   - Compose 健康检查与密钥分离
   - K8s `requests/limits`、三类探针、`securityContext`、Secret 严禁明文入 Git、`diff/dry-run` 与一键回滚
2. **[CI/CD、Nginx、Terraform/IaC 与监控告警规约](cicd_iac_ops.md)**
   - CI Action 锁版本/SHA、最小权限 `permissions`、OIDC 短期凭据
   - Nginx `nginx -t` 校验与平滑 `reload`、超时/TLS/敏感路径防护
   - Terraform 远端加密锁状态、禁 `tfstate` 入库、`fmt/validate/plan/apply` 与防手工漂移
   - 黄金指标、结构化脱敏日志与防告警风暴纪律
