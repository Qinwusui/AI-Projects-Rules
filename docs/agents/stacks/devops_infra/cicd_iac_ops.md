# CI/CD、Nginx、Terraform/IaC 与监控告警规约

本细则定义自动化流水线、边缘网关、基础设施即代码（IaC）及可观测性体系的工程硬约束。

## 1. CI/CD 流水线安全与门禁

- **依赖锁定**：第三方 CI Action、Runner 镜像或构建插件 **必须** 锁定明确版本 Tag 或不可变 Commit SHA，严禁引用浮动分支（如 `@main`）防止供应链投毒。
- **最小权限与短期凭据**：流水线 Token 权限（`permissions`） **必须** 遵循最小权限原则（默认只读，按需授权）；云端部署 **优先** 使用 OIDC 短期身份联合，避免长期静态 AK/SK。
- **日志脱敏与门禁不可绕过**： **严禁** 在 CI 脚本中打印环境变量或 Secret；合并受保护主分支前的单测、Lint、类型检查与安全扫描门禁 **严禁** 跳过或设为软失败掩盖问题。

## 2. Nginx 反向代理与网关规约

- **先验后载、平滑生效**：修改任何 Nginx 配置后， **必须** 先执行 `nginx -t` 验证语法无误，随后仅执行平滑重载 `nginx -s reload`（或 `systemctl reload nginx`）， **严禁** 无故 `restart` 中断现有活跃连接。
- **安全与超时基线**：
  - 显式配置连接/读取/发送超时与请求体大小限制（`client_max_body_size`）；
  - 强制使用现代 TLS 协议（TLSv1.2 / TLSv1.3）及安全响应头；
  - 对隐藏文件与敏感目录（如 `/.git`、`/.env`） **必须** 显式配置拒绝访问。

## 3. Terraform / IaC 基础设施即代码

- **远端锁定状态**：`terraform.tfstate` **必须** 存放在开启加密与并发状态锁的远端后端（如 S3 + Lock / GCS / Consul）， **严禁** 将 `*.tfstate`、`*.tfstate.*` 或含敏感凭据的 `*.tfvars` 提交入 Git。
- **版本锁定**：必须锁定 Terraform CLI、Provider（`.terraform.lock.hcl`）与外部 Module 版本。
- **标准变更流水线与防漂移**：
  - 所有变更 **必须** 严格执行 `terraform fmt -check` → `terraform validate` → `terraform plan` → 人工评审计划输出（重点审查任何 `destroy` 或 `replace` 破坏性重建）→ `terraform apply`；
  - **严禁** 绕过 IaC 直接在云控制台手工修改线上资源制造配置漂移（Drift）。

## 4. 监控、日志与告警纪律

- **黄金指标与健康检查**：核心服务 **必须** 暴露标准健康检查端点（区分存活与就绪）及四大黄金指标（延迟 Latency、流量 Traffic、错误率 Errors、饱和度 Saturation）。
- **结构化脱敏日志**：生产日志统一采用结构化格式（如 JSON）并携带请求追踪 ID（`trace_id` / `request_id`），敏感字段在采集前脱敏。
- **有效告警原则**：告警规则 **必须** 配置持续时间窗口（如 `for: 5m`）防止瞬时毛刺误报，按严重程度分级路由，并附带清晰可执行的排障 Runbook 链接。
