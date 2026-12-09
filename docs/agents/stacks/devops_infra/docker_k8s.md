# Docker、Compose 与 Kubernetes / Helm 规约

本细则定义容器镜像构建、本地编排与 Kubernetes 集群部署的强制安全与稳定性红线。

## 1. Docker 与 Dockerfile 硬红线

- **禁止 `:latest` 标签**：在任何生产 `Dockerfile`、`docker-compose.yml` 或 K8s Manifest 中， **严禁** 使用 `:latest` 浮动标签；基础镜像与运行镜像 **必须** 锁定明确版本号或不可变 `@sha256:...` Digest。
- **多阶段构建与最小镜像**： **必须** 使用多阶段构建（Multi-stage Build），最终运行阶段仅拷贝编译产物与运行时依赖，剥离编译器、包缓存与调试工具。
- **非 root 运行**：容器运行时 **必须** 通过 `USER` 指令切换至非 root 专用低权限用户。
- **`.dockerignore` 防泄露**： **必须** 维护 `.dockerignore`，显式排除 `.git/`、`.env*`、`temp/`、本地私钥、证书及宿主机构建缓存，杜绝密钥被打入镜像层。
- **构建层优化**：将低频变更的依赖安装置于高频变更的业务代码拷贝之前，并在同一 `RUN` 指令内清理包管理器缓存。

## 2. Docker Compose 规约

- 生产或类生产 Compose 编排 **必须** 显式配置 `restart` 策略、服务 `healthcheck` 及合理的内存/CPU 资源上限。
- **严禁** 在 `docker-compose.yml` 中硬编码明文密码或 API Secret， **必须** 通过未入库的 `.env` 或外部 Secret 注入，并在仓库提供 `.env.example` 模板。

## 3. Kubernetes & Helm 刚性纪律

- **资源配额与探针强制**：所有生产 `Deployment` / `StatefulSet` **必须** 显式声明：
  - `resources.requests` 与 `resources.limits`（防止单 Pod 内存泄漏拖垮整台 Node）；
  - `readinessProbe`（未就绪不接流量）与 `livenessProbe`（慢启动服务 **必须** 补充 `startupProbe` 防反复重启死循环）。
- **安全上下文 (`securityContext`)**： **严禁** 开启 `privileged: true` 特权容器； **必须** 配置 `runAsNonRoot: true`、`allowPrivilegeEscalation: false`，并按需启用只读根文件系统与剔除多余 Linux Capabilities。
- **Secret 严禁明文入 Git**： `ConfigMap` 与 `Secret` 严格分离； **严禁** 将未加密的 K8s `Secret`（仅 Base64 编码等同明文）提交到 Git 仓库，必须使用 External Secrets / Sealed Secrets / KMS 等方案托管。
- **变更验证与回滚**：
  - 变更应用前 **必须** 执行 `helm lint`、`helm template` 及 `kubectl diff` / `kubectl apply --dry-run=server` 核对变更集；
  - 重要无状态服务 **必须** 配置 `PodDisruptionBudget` 与合理的优雅终止宽限期（`terminationGracePeriodSeconds` + `preStop`）；
  - 发布后必须核验 `kubectl rollout status` 达标，并预先备好回滚命令（`kubectl rollout undo` / `helm rollback`）。
