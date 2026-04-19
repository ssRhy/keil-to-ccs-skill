# SysConfig 配置指南

## 打开 SysConfig

在 CCS 项目中双击 `.sysconfig` 文件，或右键项目 → Show SysConfig View。

## 常用模块配置

### GPIO

| 参数 | 说明 |
|------|------|
| Pin | 选择引脚（如 PA0） |
| Mode | Input / Output / Special Function |
| Pull | None / Pull Up / Pull Down |
| Output Strength | Low / Medium / High |

**Keil 等效配置**（HAL）：
```c
HAL_GPIO_InitTypeDef gpio = {.Pin = GPIO_PIN_0, .Mode = GPIO_MODE_OUTPUT};
```

**SysConfig 操作**：展开 GPIO → 添加 pin → 设置 mode 和 pull。

### TIMER（GPTimer）

| 参数 | 说明 |
|------|------|
| Timer Instance | GPTIMERx |
| Mode | 16/32-bit Periodic, PWM, Capture |
| Clock Source | BUSCLK, MOSC, etc. |
| Prescale | 时钟分频 |
| Period | 计数器周期值 |

**Keil 等效配置**：
```c
TimerBase_Config clockCfg = {
    .ulClockHz = 32000000,
    .ulPeriod = 32000
};
```

**SysConfig 操作**：添加 TIMER 模块 → 选择 instance 和 mode → 设置时钟源和周期。

### PWM（如需要）

1. 添加 Timer 模块，选择 PWM 模式
2. 配置 pin 为 Timer PWM 输出（如 PA0 → PWM0）
3. 设置 duty cycle 和 frequency

### UART

| 参数 | 说明 |
|------|------|
| Baud Rate | 9600 / 115200 等 |
| Data Bits | 8 |
| Stop Bits | 1 |
| Parity | None |

**SysConfig 操作**：添加 UART 模块 → 配置引脚（TX/RX）→ 设置波特率。

### ADC

1. 添加 ADC 模块
2. 配置通道（Internal temp sensor / External pin）
3. 配置采样时间

### DMA（可选）

1. 添加 DMA 模块
2. 配置 channel 和 trigger source
3. 绑定到外设（UART、TIMER 等）

## 生成代码

SysConfig 自动生成 `ti_drivers_config.c/h`，不要手动修改。

调用驱动前先调用 `PIN_init(BoardGpioInitTable)` 或 `GPIO_init()`。

## Pin 配置注意事项

- SysConfig 中的 pin 功能需要与原理图一致
- 冲突的 pin 会提示错误，需调整配置
- 配置完成后 **Save** 触发代码生成
