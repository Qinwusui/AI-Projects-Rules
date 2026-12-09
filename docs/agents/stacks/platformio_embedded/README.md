# PlatformIO 嵌入式 (C / C++) 技术栈扩展规约

本扩展包为 [通用内核规约](../../../../AGENTS.md) 在 **PlatformIO 嵌入式固件（ESP32 / STM32 / RP2040 / AVR / FreeRTOS 等）** 工程中的落地细则。目标芯片平台、构建环境（`env`）与测试框架以 [AGENTS.md](../../../../AGENTS.md)「项目覆写配置区」为准。

## 1. 启用核对清单

- **配置核对**：在 [AGENTS.md](../../../../AGENTS.md) 明确默认 PlatformIO 环境（如 `pio run -e <env>`、`pio test -e native`）、静态分析命令（`pio check`）及本地凭据文件（如 `include/secrets.h` 必须在 `.gitignore` 中）。
- **版本锁定**：`platformio.ini` **必须** 为 `platform`、框架及所有 `lib_deps` 锁定精确版本号（禁止使用浮动版本或未锁 Commit 的远端仓库链接）。

## 2. 硬件抽象与分层隔离

- **HAL 解耦**：业务状态机、协议编解码与控制算法 **必须** 通过抽象接口与底层硬件驱动（GPIO、I2C、SPI、UART、ADC、Wi-Fi/BLE）隔离；纯业务逻辑 **必须** 能在宿主机 `native` 环境下通过 Unity / GoogleTest 跑通单元测试。

## 3. 中断 (ISR) 与主循环铁律

- **ISR（中断服务例程）五禁令**：在 ISR 函数及其调用链内， **严禁** 执行以下任何操作：
  1. 动态内存分配或释放（`malloc` / `free` / `new` / `delete`）；
  2. 串口或日志打印（`Serial.print` / `printf`）；
  3. 阻塞延时（`delay` / `vTaskDelay`）或忙等；
  4. 高耗时浮点运算或复杂协议解析；
  5. 获取非中断安全的阻塞互斥锁。
  - ISR 只允许设置 `volatile`/原子标志或向中断安全队列（如 FreeRTOS `xQueueSendFromISR`）投递极简事件，其余处理全部下沉主循环或后台任务。
- **非阻塞主循环与时间回绕安全**： **严禁** 在主循环中使用长阻塞 `delay()` 饿死传感器采样、通信与看门狗喂狗；定时调度 **必须** 使用状态机配合无符号差值比较 `(uint32_t)(now - last) >= interval`，天然免疫 `millis()` / `micros()` 32 位溢出回绕。

## 4. 内存确定性、Flash 寿命与硬件安全

- **静态分配优先**：固件运行期 **优先** 使用静态定长数组与对象池； **严禁** 在循环或高频回调中动态 `malloc`/`free`， **严禁** 无界拼接动态字符串（如 Arduino `String` `+` 拼接）引发堆碎片导致运行数小时后随机死机。
- **并发与可见性**：主循环与 ISR / 多任务共享变量 **必须** 标注 `volatile` 并配合原子操作、临界区或 FreeRTOS 队列/信号量保护。
- **Flash / EEPROM 保护**： **严禁** 高频周期性擦写 Flash/EEPROM/NVS；写入前 **必须** 先比对变更、做节流防抖，并对关键掉电配置附加 CRC 校验。
- **看门狗与凭据安全**： **必须** 启用硬件看门狗（WDT）并在启动时记录复位原因； **严禁** 在源码中硬编码 Wi-Fi 密码、MQTT 密钥或设备私钥；Release 固件 **必须** 通过编译宏关闭高频调试串口输出。

## 5. 编译门禁与硬件验收交付

- 提交前 **必须** 执行 `pio test -e native`（纯逻辑单测）、`pio check`（cppcheck 静态检查零新增严重告警）及目标环境 `pio run` 编译。
- **第三级/第四级硬件验收 Checklist**：涉及驱动、通信或内存改动时，输出包含 RAM/Flash 静态占用对比、冷启动、断网重连、外设异常掉线及长时间烤机最小剩余堆（Min Free Heap）水位的验收清单。
