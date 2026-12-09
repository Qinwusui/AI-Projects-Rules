# Java / Spring Boot 后端技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **Java (17+/21+) / Spring Boot** 服务端工程中的落地细则。构建工具（Maven/Gradle）、ORM（JPA/MyBatis）与测试框架以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 启用核对清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确 JDK 版本、默认构建/单测命令（如 `./mvnw test` 或 `./gradlew test`）、静态检查（Checkstyle / SpotBugs / ErrorProne）及统一日志脱敏门面（SLF4J + Logback/Log4j2）。
- **本地忽略文件**：确保 `application-local.yml`、`*.env` 不入库，按需复制到 Worktree。

## 2. 分层隔离与依赖注入红线

- **严格单向分层**：`Controller`（接口与校验）→ `Service`（业务编排/领域逻辑）→ `Repository`（持久化），禁止跨层逆向依赖。
- **Entity 禁外溢**： **严禁** 将数据库 Entity（JPA / MyBatis PO）直接作为 Controller 的请求入参或响应出参暴露， **必须** 通过独立的 Request DTO 与 Response VO 在边界完成转换（防范字段越权绑定 Mass Assignment 与懒加载序列化异常）。
- **构造器注入强制令**： **必须** 使用构造器注入并将依赖字段声明为 `private final`； **严禁** 使用字段注入 `@Autowired`； **绝不** 静态持有 Spring Bean 或出现循环依赖。

## 3. 事务与并发防差错纪律

- **`@Transactional` 硬规则**：
  - 声明式事务 **必须** 显式指定 `rollbackFor = Exception.class` 与清晰传播行为，防止受检异常漏回滚。
  - **严禁** 在同一类内部通过 `this.method()` 自调用触发 `@Transactional` 或 `@Async`，导致 Spring AOP 代理失效。
  - **严禁** 在数据库事务边界内发起远程 HTTP/RPC 慢调用、大文件 I/O 或长耗时等待，防止数据库连接池被拖垮耗尽。
- **线程池与上下文隔离**：
  - **绝不** 使用 `Executors.newFixedThreadPool`、`newCachedThreadPool` 等无界队列或无上限线程池； **必须** 使用显式配置的 `ThreadPoolExecutor` / Spring `ThreadPoolTaskExecutor`（明确核心/最大线程数、有界队列容量与拒绝策略）。
  - 跨线程传递认证/链路追踪上下文（`ThreadLocal` / MDC）时，任务结束 **必须** 在 `finally` 中 `clear()`，防止线程复用导致上下文污染与内存泄漏。
- **资源释放**：所有流、连接与游标 **必须** 使用 `try-with-resources` 释放。

## 4. 接口安全、日志与验证门禁

- **入参校验与统一异常**：Controller 入参 **必须** 使用 Bean Validation（`@Valid` / `@Validated`）校验；全局异常处理器（`@RestControllerAdvice`）返回统一错误码， **严禁** 向外部客户端泄露堆栈信息或 SQL 原文。
- **SQL 注入红线**： **严禁** 在任何场景下字符串拼接 SQL，一律使用参数化查询 / 预编译占位符。
- **日志纪律**：统一使用 SLF4J 日志门面， **严禁** `System.out.println` / `e.printStackTrace()`；敏感字段（密码、Token、证件号、手机号） **必须** 脱敏后再输出。
- **测试与第四级度量**：业务单测配合切片测试（`@WebMvcTest`）或容器化集成测试（Testcontainers）；触发第四级性能重构时， **必须** 使用 `JFR`（Java Flight Recorder）/ `Async-Profiler` / `JMH` 采集优化前后同口径延迟分位数（P50/P99）、GC 停顿与内存分配基线。
