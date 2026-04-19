# 编译配置指南

## CCS 项目属性关键设置

右键项目 → Properties，依次检查以下配置：

### 1. General

- **Device**: 确认芯片型号（如 MSPM0L1306）
- **Device Family**: 与芯片匹配
- **Compiler Version**: TI Clang 或 GCC ARM（与原 Keil 编译器对应）

### 2. Build → Arm Compiler → Include Options

添加源文件 include 路径：
```
${PROJECT_ROOT}/inc
${PROJECT_ROOT}/user
```
使用正斜杠 `/`，不要用 `\`。

### 3. Build → Arm Linker → File Search Path

添加库搜索路径：
```
${PROJECT_ROOT}/../ti/drivers/lib
${CCS_BASE}/device_support/msp0p1/driverlib/ccs/Release/driverlib.a
```

### 4. Build → Arm Linker → Basic Options

- **Stack Size (-stack)**: 建议 0x400（1024 字节）
- **Heap Size (-heap)**: 如使用动态内存，设为 0x200

### 5. Build → Arm Linker → Command File Tab

指定链接命令文件（`.cmd`）：
```
${CCS_BASE}/device_support/msp0p1/linker.cmd
```
或在项目根目录放置自定义 `.cmd` 文件。

## 链接脚本（.cmd）关键配置

MSPM0 示例链接脚本结构：

```
MEMORY
{
    FLASH0 (RX) : origin = 0x00000000, length = 0x00010000   /* 64KB */
    SRAM0 (RWX) : origin = 0x20000000, length = 0x00002000   /* 8KB */
}

SECTIONS
{
    .text  : {} > FLASH0
    .const : {} > FLASH0
    .data  : {} > SRAM0
    .bss   : {} > SRAM0
}
```

**注意**：确认芯片实际 Flash 和 RAM 大小，错误的 `origin` 会导致程序无法运行或下载失败。

## SysConfig 生成的配置

SysConfig 会自动生成以下文件（不要手动修改）：
- `ti_drivers_config.c`
- `ti_drivers_config.h`
- `ti_drivers_board.c`
- 项目名.sysconfig

## 编译宏定义

如果原 Keil 代码有自定义宏（如 `STM32F411xE`），在 CCS 中添加：

右键 → Properties → Build → Arm Compiler → Predefined Symbols，添加：
```
__MSPM0L1306__
USE_HAL_DRIVER
```

## 调试配置

1. 右键项目 → Debug As → Code Composer Debug Session
2. 如果找不到 CMSIS-DAP / JTAG：
   - Window → Preferences → CCS → Debug → St-Link / J-Link 配置
   - 或安装 TI XDS 驱动
3. 断点位置确认：Keil 和 CCS 断点位置可能因优化等级不同而偏移

## 优化等级

| 选项 | Keil | CCS |
|------|------|-----|
| 不优化 | -O0 | -Ooff |
| 基本优化 | -O1 | -O1 |
| 高级优化 | -O3 | -O2（TI Clang）/ -O3（GCC） |

调试阶段建议 `-O0`，发布版本使用 `-O2` 或 `-O3`。

## 常见编译错误

| 错误 | 原因 | 解决 |
|------|------|------|
| `unresolved symbol _c_int00` | 缺少 startup 代码 | 添加或检查 `.cfg` 中的入口点 |
| `cannot open linker command file` | `.cmd` 路径错误 | 确认 `.cmd` 文件存在且路径正确 |
| `placement fails for section .text` | Flash 超限 | 优化代码或检查链接脚本大小 |
| `multiple definition of main` | 主函数重复定义 | 删除 SysConfig 自动生成的 main.c 或自行合并 |
