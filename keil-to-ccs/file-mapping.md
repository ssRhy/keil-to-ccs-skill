# 文件映射指南

## 源文件迁移步骤

### 1. 分析 Keil 项目结构

在 Keil 中查看项目结构，记录：
- 所有 `.c` 和 `.h` 文件路径
- 是否有自建的 include 路径（Project → Options → C/C++ → Include Paths）
- 使用的固件库版本

### 2. 复制文件到 CCS 项目

在 CCS Project Explorer 中：
- **不建议**直接拖拽，建议右键 → Import → General → File System
- 或在文件系统中复制后，F5 刷新项目

### 3. 添加 Include 路径

在 CCS 中：
- 右键项目 → Properties → Build → Include Options
- 添加原有的 include 目录路径
- 路径格式：`${PROJECT_ROOT}/inc`（不要用 Windows 反斜杠）

### 4. 头文件兼容性

| 问题 | 解决方案 |
|------|----------|
| `#include "stm32f4xx_hal.h"` | 替换为 `ti_drivers_config.h` + `#include <ti/devices/msp0p1/inc/msp.h>` |
| Keil 特有的 `__IO`、`__I` 等宏 | 统一替换为标准 `volatile` |
| `#ifdef __ICCARM__` 等条件编译 | 添加 `#define __TI_ARM__` 或统一条件 |
| `#pragma pack` 差异 | TI CCS 通常兼容，少数情况需调整 |

### 5. 典型文件映射

| Keil 源文件 | CCS 对应处理 |
|-------------|-------------|
| `main.c` | 合并到 CCS 生成的 `main.c` 或替换 |
| `stm32f4xx_it.c` | 保留 ISR，函数名需适配 |
| `system_stm32f4xx.c` | 删除（CCS 由 SysConfig 和 startup 处理） |
| `startup_stm32f4xx.s` | 删除（CCS 使用 `.cfg` 和 `startup_ccs.c`） |

### 6. 中断处理函数适配

Keil 中断函数：
```c
void TIM2_IRQHandler(void) {
    // 处理代码
}
```

CCS 中的处理方式：

**方式 A**：在 `.cfg` 文件中注册 ISR
```
void TimerInt(void) {
    // 处理代码
}
Intc.config.IntVector = "TIM_INT";
```

**方式 B**：使用 DriverLib API 的 `TimerIntRegister`

### 7. 保留文件 vs 删除文件

**必须保留**（自行编写的业务逻辑）：
- 电机控制逻辑
- PID 算法
- 通信协议解析
- 传感器采集
- 状态机

**必须删除**（Keil 特有 / 重新生成）：
- `startup_*.s`（TI 提供新的 startup）
- `system_*.c`（由 SysConfig 处理）
- `stm32f4xx_HAL_*.c`（TI 有对应的 DriverLib）

### 8. 验证迁移

迁移后执行：
1. Clean Project
2. Build Project
3. 查看是否有 unresolved include 错误，逐个修复路径
