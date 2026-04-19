---
name: keil-to-ccs
description: 将 Keil uVision 项目迁移到 Code Composer Studio (CCS)，使用 SysConfig 向导创建项目并迁移代码文件。适用于 MSPM0、TM4C 等 TI 芯片开发。当用户提到 Keil 转 CCS、从头创建 CCS 项目、迁移 Keil 代码、或需要 CCS + SysConfig 配置时使用。
---

# Keil 到 CCS 项目迁移

## 适用场景

- Keil uVision 项目需要迁移到 CCS
- 从头创建 CCS 项目并集成现有代码
- 使用 SysConfig 工具配置 MSPM0 外设

## 迁移流程

```
Step 1: 创建 CCS 项目
Step 2: 使用 SysConfig 配置外设
Step 3: 迁移源文件
Step 4: 适配 DriverLib / HAL
Step 5: 调整编译配置
Step 6: 验证编译
```

### Step 1: 创建 CCS 项目

1. **File → New → CCS Project**
2. 选择目标芯片型号（如 MSPM0L1306）
3. **Project type**: Empty (with main.c skeleton)
4. 取消勾选 "Generate main.c"（如已有代码）
5. 在项目属性中确认：
   - 编译器版本（TI Clang 或 GCC）
   - 链接器 command file 路径

### Step 2: SysConfig 外设配置

详见 [sysconfig.md](sysconfig.md)

### Step 3: 迁移源文件

详见 [file-mapping.md](file-mapping.md)

### Step 4: 适配 DriverLib / HAL

详见 [driverlib.md](driverlib.md)

### Step 5: 调整编译配置

详见 [build-config.md](build-config.md)

### Step 6: 验证编译

1. Clean Project → Build Project
2. 检查 `.cfg` 链接文件中的 memory 区域是否与芯片匹配
3. 确认 Flash/RAM 起始地址正确

## 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 找不到 startup file | 未选择正确的 device family | 在 CCS 中重新选择芯片型号 |
| DriverLib API 不存在 | MSPM0 与 TM4C API 不同 | 参见 [driverlib.md](driverlib.md) |
| 中断名不匹配 | 中断处理函数名不同 | 检查 `.cfg` 和芯片头文件中的中断向量名 |
| 编译通过但程序不运行 | 链接脚本中 Flash 地址错误 | 确认 `.cmd` 文件与芯片型号匹配 |
