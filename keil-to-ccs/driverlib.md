# DriverLib / HAL 适配指南

## MSPM0 vs STM32 常见 API 对照

### 时钟配置

| 功能 | Keil (HAL) | CCS (DriverLib) |
|------|-----------|-----------------|
| 系统时钟初始化 | `HAL_RCC_OscConfig()` | `CS_init()` + `CS_setReferenceOscillatorFrequency()` |
| PLL 配置 | `HAL_RCC_OscConfig()` → PLL | `CS_setDCOFrequency()` |
| 时钟使能 | `__HAL_RCC_GPIOA_CLK_ENABLE()` | 在 SysConfig 中启用，或 `GPIO_init()` |

### GPIO

| 功能 | Keil (HAL) | CCS (DriverLib) |
|------|-----------|-----------------|
| GPIO 初始化 | `HAL_GPIO_Init()` | `GPIO_init()` + `GPIO_setConfig()` |
| 引脚写 | `HAL_GPIO_WritePin()` | `GPIO_write()` |
| 引脚读 | `HAL_GPIO_ReadPin()` | `GPIO_read()` |
| 中断配置 | `HAL_NVIC_EnableIRQ()` | `GPIO_setCallback()` + `GPIO_enableInt()` |

**示例**：
```c
// Keil (HAL)
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_SET);

// CCS (DriverLib)
GPIO_write(GPIOA, GPIO_PIN_0, GPIO_SET);
```

### 定时器

| 功能 | Keil (HAL) | CCS (DriverLib) |
|------|-----------|-----------------|
| 定时器初始化 | `HAL_TIM_Base_Init()` | `Timer_init()` + `Timer_Params_init()` |
| 启动 | `HAL_TIM_Base_Start()` | `Timer_start()` |
| PWM 配置 | `HAL_TIM_PWM_Init()` | `TimerPWM_init()` |
| PWM 占空比 | `__HAL_TIM_SET_COMPARE()` | `TimerPWM_setDuty()` |

**示例**：
```c
// Keil
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);

// CCS
TimerPWM_start(TIMER_BASE, TIMER_CH);
```

### UART

| 功能 | Keil (HAL) | CCS (DriverLib) |
|------|-----------|-----------------|
| 初始化 | `HAL_UART_Init()` | `UART_init()` + `UART_Params_init()` |
| 发送 | `HAL_UART_Transmit()` | `UART_write()` |
| 接收 | `HAL_UART_Receive()` | `UART_read()` |
| 中断 | `HAL_UART_IRQHandler()` | `UART_callback()` |

### ADC

| 功能 | Keil (HAL) | CCS (DriverLib) |
|------|-----------|-----------------|
| 初始化 | `HAL_ADC_Init()` | `ADC_init()` |
| 配置通道 | `HAL_ADC_ConfigChannel()` | `ADC_configureModule()` |
| 软件触发 | `HAL_ADC_Start()` | `ADC_startConversion()` |
| 读取结果 | `HAL_ADC_GetValue()` | `ADC_getResult()` |

## 代码迁移脚本

将以下宏定义添加到迁移代码的头部，消除 Keil 特有类型：

```c
// 统一类型别名（放在一个 compat.h 文件中）
#ifndef __COMPAT_H
#define __COMPAT_H

#include <stdint.h>

#define __I volatile const
#define __O volatile
#define __IO volatile

#define GPIO_PIN_SET   1
#define GPIO_PIN_RESET 0
#define GPIO_PORT_SET  0xFF

// 根据实际芯片引脚数调整
typedef uint32_t GPIO_PinState;

#endif
```

## 条件编译

```c
#if defined(__TI_ARM__) || defined(__clang__) || defined(__CCS__)
// CCS / TI 编译器
#include <ti/drivers/GPIO.h>
#include <ti/drivers/Timer.h>
#else
// Keil / GCC ARM
#include "stm32f4xx_hal.h"
#endif
```

## 常见 DriverLib 错误

| 错误信息 | 原因 | 解决 |
|---------|------|------|
| `undefined reference to 'GPIO_init'` | 未调用 `GPIO_init()` | 在 `main()` 开头调用 `GPIO_init()` |
| `cannot find ti/drivers/GPIO.h` | 未在项目中启用 DriverLib | 右键项目 → Properties → Build → ARM Linker → File Search Path，添加 ti/drivers 路径 |
| Timer 不产生 PWM | pin 功能未配置为 PWM | 在 SysConfig 中将 pin 配置为 Timer PWM 输出 |
