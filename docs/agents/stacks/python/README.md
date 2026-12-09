# Python 后端与工程化技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **Python（3.10+）服务端（如 FastAPI）、脚本与 AI/数据处理工程** 中的落地细则。包管理器（推荐 `uv` + `pyproject.toml` + `uv.lock`，或 Poetry/pip-tools）以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 启用核对清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确 Python 版本、虚拟环境路径（`.venv/`）、测试命令（`pytest`）、静态检查命令（`ruff check` + `mypy`/`pyright`）及 `.env` 复制项。
- **环境隔离铁律**： **严禁** 在宿主机系统全局 Python 环境中直接安装项目依赖，所有执行与测试 **必须** 在项目独立虚拟环境中进行。

## 2. 依赖锁定与类型安全

- **依赖锁文件**： **必须** 使用 `pyproject.toml` 配合锁文件（如 `uv.lock` / `poetry.lock`）锁定全量传递依赖版本， **禁止** 无版本号范围的裸 `pip install`。
- **全量类型注解**：所有公共函数、方法签名、返回值及核心数据结构 **必须** 声明完整 Type Hints，并通过静态类型检查器（`mypy` / `pyright`）零新增错误门禁。
- **编码防差错红线**：
  - **严禁** 裸 `except:` 或吞掉 `asyncio.CancelledError`、`KeyboardInterrupt`、`SystemExit`；捕获异常 **必须** 精确到具体异常类型并保留原始异常链（`raise ... from err`）。
  - **严禁** 使用可变对象作为函数默认参数（如 `def fn(items: list = [])`），统一改用 `None` 哨兵并在函数体内初始化。
  - 文件、数据库连接与锁 **必须** 使用 `with` / `async with` 上下文管理器确保异常时仍确定性释放。

## 3. 异步事件循环 (`asyncio`) 与 Web 边界

- **禁止在协程中阻塞事件循环**：在 `async def` 协程路径内， **严禁** 调用同步阻塞 I/O（如同步 `requests`、同步数据库驱动、`time.sleep`、阻塞文件读写）；确需调用同步阻塞库时， **必须** 显式委托至 `asyncio.to_thread` 或受控线程池。
- **后台任务监管**：使用 `asyncio.create_task` 派生后台任务时， **必须** 保存强引用（防止被 GC 静默回收）并绑定完成回调记录未捕获异常；进程或请求生命周期结束时 **必须** 显式 `cancel()` 并 `await` 收尾。
- **Schema 与 ORM 隔离**：Web 接口入参和响应 **必须** 通过独立的 Pydantic / Typed Schema 严格校验与序列化， **严禁** 直接透传数据库 ORM 模型或未校验的裸 `dict`。

## 4. 日志、门禁与第四级实测

- **日志规范**：统一使用标准库 `logging` 或结构化日志库（如 `structlog`）， **严禁** 在业务代码中遗留 `print()`；密码、API Key、Token **严禁** 明文输出。
- **静态检查与测试**：提交前 **必须** 执行 `ruff check`（含格式化与规则扫描）、`mypy`/`pyright` 及 `pytest`（异步测试使用 `pytest-asyncio`）。
- **第四级性能优化**：触发第四级度量时， **必须** 使用 `py-spy` / `cProfile`（CPU 热点）与 `tracemalloc`（内存分配对比）输出优化前后同口径实测数据。
