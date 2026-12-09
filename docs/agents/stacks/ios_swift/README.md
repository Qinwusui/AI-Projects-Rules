# iOS / Swift / SwiftUI 原生技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **iOS / Swift (5.9+/6) / SwiftUI / UIKit** 原生工程中的落地细则。依赖管理工具（SPM `Package.resolved` / CocoaPods）与 Linter（SwiftLint）以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 启用核对清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确 Xcode 版本、目标 Scheme/Destination、`xcodebuild test` 与 `swiftlint` 命令，以及本地签名/配置文件忽略项。

## 2. Swift 类型安全与内存防泄漏

- **值类型优先与防强解包**：数据模型与状态 **优先** 使用 `struct` 与 `enum`； **严禁** 在业务代码中使用 `!` 强制解包或 `try!` 强行忽略错误（仅允许在极少数不可恢复的资源启动断言处）。
- **防循环引用**：逃逸闭包（Escaping Closure）与委托（Delegate） **必须** 显式处理内存持有关系（使用 `[weak self]` 或 `weak var delegate`），严禁因隐式强引用导致 ViewController / ViewModel 无法释放。

## 3. Swift Concurrency 与 SwiftUI 状态所有权

- **结构化并发与 `@MainActor`**：
  - 优先使用结构化并发（`async/await`、`TaskGroup`），避免滥用脱离上下文的 `Task.detached`。
  - 所有 UI 状态更新与 Observable 状态变更 **必须** 隔离在 `@MainActor`。
  - 页面或任务发起的持久化 `Task` **必须** 持有句柄并在视图/对象销毁（如 `.task` 修饰符自动取消或 `deinit` 中 `task.cancel()`）时显式取消；长循环任务内部 **必须** 检查 `Task.checkCancellation()` 或 `Task.isCancelled`。
- **SwiftUI 状态所有权边界**：
  - 严格区分 `@State` / `@StateObject` / `@Observable`（视图自己创建并拥有生命周期）与 `@Binding` / `@ObservedObject`（外部注入）。 **绝不** 在子视图内对外部传入对象使用 `@StateObject` 或对自建对象使用 `@ObservedObject`（会导致每次父视图重绘时重新初始化实例并丢失状态）。
  - SwiftUI `body` 计算属性内 **严禁** 执行同步 I/O 或重计算；长列表 **必须** 使用 `LazyVStack` / `List` 并提供稳定 `Identifiable` ID。

## 4. 构建、自动化标识与第四级实测

- **依赖锁定**：SPM 工程 **必须** 提交 `Package.resolved`；CocoaPods 工程 **必须** 提交 `Podfile.lock`。
- **日志与测试标识**：统一使用 `OSLog` (`Logger`)， **严禁** 业务代码遗留 `print()` 且敏感凭据必须脱敏（利用 `privacy: .private`）；关键 UI 元素 **必须** 设置 `.accessibilityIdentifier("...")` 供 XCUITest 稳定查找。
- **第四级性能实测**：触发第四级性能重构时， **必须** 在真机 Release/Profile 配置下使用 **Xcode Instruments**（`Time Profiler`、`Leaks`、`Allocations`、`SwiftUI` / `Core Animation`）验证主线程无长阻塞、帧率稳定且页面退出后内存对象零残留。
