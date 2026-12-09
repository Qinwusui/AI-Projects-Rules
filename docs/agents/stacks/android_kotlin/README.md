# Android / Kotlin 技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **Android / Kotlin / Jetpack Compose / KMP / Koin / Gradle** 项目上的具体落地细则。非 Android/Kotlin 项目接入时，可安全删除整个 `docs/agents/stacks/android_kotlin/` 目录。

## 1. 启用核对清单

在 Android/Kotlin 项目中启用本扩展包时， **必须** 同步核对 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」的以下配置：

- **Worktree 复制的忽略文件**：确认包含 `local.properties`（否则新 Worktree 无法识别 Android SDK Location），以及必要的签名/本地配置（如 `keystore.properties`）。
- **默认构建与 Lint 命令**：例如 `.\gradlew.bat assembleDebug`（Windows）或 `./gradlew assembleDebug`（POSIX），以及对应模块的 `lintDebug` / `testDebugUnitTest`。
- **统一日志与 UI 基础设施**：在项目中明确统一的日志门面类、Material 主题入口、图片加载封装与开关等基础封装组件名称。

## 2. 子规约索引

1. **[Android 分层、MVI、KMP 与 Kotlin 编码细则](architecture_mvi_kmp.md)**
   - `app/`、`feature/`、`shared/`、`core/`、`di/`、`router/` 分层映射
   - MVI 三要素（State/Intent/Effect）与 ViewModel 隔离
   - KMP/CMP `commonMain` 纯净性边界与 `kotlinx.serialization`
   - WebView / 原生桥宿主作用域与取消规范
   - Kotlin 作用域函数、`.use {}`、KDoc 与 `suspendCancellableCoroutine` 取消细节
2. **[Jetpack Compose UI 开发规约](ui_compose.md)**
   - 统一主题、基础封装组件与图片缓存防重组
   - 不可变集合、`remember(key)`、`derivedStateOf`
   - `Modifier.testTag` 语义索引、`@Preview` 与参数默认值分级
   - `collectAsStateWithLifecycle()` 与 `DisposableEffect`
   - Edge-to-Edge 全屏与转场尺寸取值陷阱
3. **[Koin 依赖注入与 SPI 规约](di_koin_spi.md)**
   - Koin 统一容器与 `META-INF/services` SPI 动态注册
   - `DIQualifier.kt` 限定符命名规范与构造器注入
   - ViewModel 获取方式与构造器匹配防崩溃规范（`by viewModel()` vs `by viewModels()`）
   - 懒加载破环与全局容器访问禁令
4. **[Gradle 构建、Kotlin 协程与性能实测规约](gradle_coroutines.md)**
   - 多 Flavor / ABI 编译基准、按需配置激活与 workers 并发度
   - `aapt2 dump badging` 发版标签校验与确定性构建时间
   - Kotlin 协程/Flow/Mutex 刚性纪律
   - Android 第四级性能度量实测工具链（Macrobenchmark、LayoutInspector、Memory Profiler、Perfetto）
