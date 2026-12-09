# Flutter / Dart 跨端技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **Flutter / Dart** 跨端应用中的落地细则。状态管理方案（如 Riverpod / Bloc / Provider）与不可变模型库（如 Freezed）以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 启用核对清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确 Flutter/Dart SDK 版本、`flutter test`、`dart analyze` 命令、多平台签名忽略文件及统一日志门面。
- **依赖锁定**： **必须** 提交 `pubspec.yaml` 与 `pubspec.lock`，严禁使用不锁版本的 git/path 临时依赖进入主干。

## 2. Dart 类型安全与状态管理

- **健全空安全**： **严禁** 滥用空断言操作符 `!` 与 `dynamic` 绕过类型检查；外部 JSON 解析 **必须** 在数据层通过强类型模型校验转换。
- **不可变状态与单向数据流**：UI State **必须** 保持不可变；展示层 Widget **绝不** 直接持有 Repository 或执行网络/数据库操作，仅接收只读状态与事件回调。

## 3. Widget 树、生命周期与异步取消

- **独立 Widget 拆分**：可复用或复杂 UI 区块 **必须** 拆分为独立的 `StatelessWidget` / `StatefulWidget`； **禁止** 用返回 `Widget` 的巨型辅助函数替代独立 Widget（避免破坏 Element 局部更新与 `const` 优化）。
- **纯净 `build()` 与 `const` 优先**：能声明 `const` 的构造器 **必须** 加 `const`； **绝不** 在 `build()` 内发起异步请求、I/O 或高耗时计算；长列表 **必须** 使用 `ListView.builder` / `SliverList` 懒加载。
- **跨 `await` 上下文安全**：在异步 `await` 之后使用 `BuildContext`（如导航跳转、弹窗）前， **必须** 先检查 `if (!context.mounted) return;`（`State` 中检查 `mounted`）。
- **资源成对释放**：所有 `StreamSubscription`、`Timer`、`TextEditingController`、`ScrollController`、`AnimationController`、`FocusNode` **必须** 在 `State.dispose()`（或状态容器 `onDispose`）中显式 `cancel()` / `dispose()`。
- **Platform Channel 边界**：原生桥接异步返回时若对应页面已销毁， **必须** 静默丢弃回调，禁止向已卸载树写入状态。

## 4. 测试索引、门禁与第四级实测

- **稳定测试标识**：关键交互 Widget **必须** 声明稳定 `Key`（如 `ValueKey('...')`）或 `Semantics` 标签，供 Widget Test 与 Integration Test 定位。
- **提交前门禁**： **必须** 运行 `dart analyze`（零 Error 与新增 Warning）及 `flutter test`。
- **第四级性能实测**：涉及动画、长列表或启动优化时， **必须** 在真机 **Profile 模式**（禁止用 Debug 模式测性能）下使用 Flutter DevTools 采集 UI/Raster 线程帧耗时（严控超 16.6ms 掉帧）及 Memory 快照确认页面退出后对象正常回收。
