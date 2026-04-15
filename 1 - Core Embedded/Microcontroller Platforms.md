---
title: "Microcontroller Platforms"
aliases:
  - "MCU Platforms"
tags:
  - embedded
  - mcu
  - esp32
  - stm32
  - arm-cortex
  - pic
created: 2026-04-14
---


## 1.3 Microcontroller Platforms

### ESP32 Family Architecture

The ESP32 is a dual-core system-on-chip integrating WiFi, Bluetooth, and extensive peripherals. Understanding its architecture is essential for high-performance applications.

#### Processor Architecture

**Dual-Core Configuration:**
- **CPU0 (Protocol CPU):** Xtensa LX6 32-bit processor @ 160/240 MHz
- **CPU1 (Application CPU):** Xtensa LX6 32-bit processor @ 160/240 MHz
- **Harvard Architecture:** Separate instruction and data caches
- **Instruction Cache:** 32 KB per core (can be configured as 16 KB with SRAM expansion)
- **Data Cache:** 32 KB per core

**Xtensa LX6 Pipeline Stages:**

The Xtensa LX6 employs a 5-7 stage pipeline depending on instruction complexity:

| Stage | Description | Cycles |
|-------|-------------|--------|
| Fetch (IF) | Instruction fetch from cache | 1 |
| Decode (ID) | Decode and register read | 1 |
| Execute (EX) | ALU operations | 1-3 |
| Memory (MEM) | Load/Store access | 1-3 |
| Writeback (WB) | Register writeback | 1 |

**Pipeline Latency Formula:**
For dependent instructions (load followed by arithmetic):

$$\text{Latency} = \text{Load Latency} + \text{ALU Latency} = 3 + 1 = 4 \text{ cycles}$$

With a 240 MHz clock: $\text{Time} = 4 / 240 \times 10^6 \approx 16.7$ ns

#### Memory Architecture

**Physical Memory Layout:**

The ESP32 contains multiple memory types with distinct characteristics:

| Memory Type | Address Range | Size | Access | Purpose |
|-------------|---------------|------|--------|---------|
| Internal SRAM | 0x3FFF8000 - 0x3FFFFFFF | 320 KB | RW | Stack, heap, globals |
| RTC SRAM | 0x50000000 - 0x50001FFF | 8 KB | RW | RTC data, deep sleep |
| External PSRAM | 0x3F400000 - (variable) | Up to 8 MB | RW | Extended heap |
| Flash | 0x40000000 - 0x40200000 | Mirrored | RX | Code via MMU |

**Data Cache Configuration:**

The 32 KB data cache provides $\log_2(32) = 5$ bits for cache line offset:

$$\text{Cache Line Size} = 32 \text{ bytes}$$
$$\text{Number of Lines} = 32 \text{ KB} / 32 = 1024$$
$$\text{Associativity} = 4 \text{ (4-way set-associative)}$$

Cache miss rate depends on working set size. For code with tight loops and consistent memory access patterns, hit rates exceed 95%.

#### Peripheral Architecture

**Peripheral Bus Structure:**

- **APB (Advanced Peripheral Bus):** Connects low-speed peripherals (UART, SPI, I2C)
- **AHB (Advanced High-performance Bus):** Connects high-speed components (system RAM, DMA)
- **Functional Configuration:** 52+ peripheral units

**Common Peripheral Latencies:**

For register writes via APB:
$$\text{Write Latency} = \text{APB Delay} + \text{Peripheral Sync} = 2-4 \text{ cycles}$$

Typical values at 240 MHz: 8-17 ns

```cpp
// ESP32 Peripheral Register Access
#define UART0_BASE 0x3FF40000

typedef struct {
    volatile uint32_t FIFO;        // Offset 0x00
    volatile uint32_t INT_RAW;     // Offset 0x04
    volatile uint32_t INT_ST;      // Offset 0x08
    volatile uint32_t INT_ENA;     // Offset 0x0C
    volatile uint32_t INT_CLR;     // Offset 0x10
    volatile uint32_t CLKDIV;      // Offset 0x14
    volatile uint32_t AUTOBAUD;    // Offset 0x18
    volatile uint32_t STATUS;      // Offset 0x1C
    volatile uint32_t CONF0;       // Offset 0x20
    volatile uint32_t CONF1;       // Offset 0x24
} UART_Registers;

UART_Registers *uart0 = (UART_Registers *)UART0_BASE;

void uart_init(uint32_t baud) {
    // Set baud rate: CLKDIV = APB_FREQ / (16 * baud)
    // APB frequency typically 80 MHz
    uart0->CLKDIV = (80000000 / (16 * baud)) & 0xFFFFF;
    
    // Configure 8N1
    uart0->CONF0 = (8 << 0) |  // Data bits
                   (0 << 2) |  // Stop bits (1 stop bit)
                   (0 << 4);   // Parity disabled
}
```

### ARM Cortex-M4 Processors

ARM Cortex-M4 cores power embedded systems from microcontrollers to edge AI accelerators. The Cortex-M4 offers improved performance and floating-point capability over M0/M3 predecessors.

#### Pipeline Architecture

The Cortex-M4 implements a **3-stage pipeline** for integer operations:

| Stage | Width | Latency | Notes |
|-------|-------|---------|-------|
| Fetch | 32-bit | 1 cycle | Instruction fetch from cache |
| Decode | 32-bit | 1 cycle | Decode and operand fetch |
| Execute | 32-bit | 1 cycle | ALU, memory, register write |

**Pipeline Stall Conditions:**

Load-use stalls occur when an instruction depends on a load result:

```
Cycle 1: ldr r0, [r1]      // Load r0 from memory
Cycle 2: (stall - data not ready)
Cycle 3: (stall - data not ready)
Cycle 4: add r2, r0, #1    // Can now use r0
```

**Effective Cycles Formula:**

$$\text{Effective Cycles} = \text{Instruction Count} + \text{Stall Cycles}$$

For code with 40% load instructions and average 2-cycle stall per load:

$$\text{Stalls} = 0.4 \times 2 = 0.8 \text{ cycles per instruction}$$
$$\text{Total CPI} = 1 + 0.8 = 1.8$$

#### NVIC (Nested Vectored Interrupt Controller)

The NVIC manages 16 core exceptions plus up to 240 external interrupts with 256 programmable priority levels.

**Priority Calculation:**

The M4 uses a **split priority scheme** dividing priority bits into group and subpriority:

$$\text{Effective Priority} = (\text{priority\_group} \ll \text{subpriority\_bits}) + \text{subpriority}$$

For PRIGROUP = 3 (3 group bits, 1 subpriority bit on M4 with 8-bit priority field):
- Group priorities: 0-7 (preemption levels)
- Subpriority: 0-1 (for tail-chaining)

**Interrupt Latency:**

Time from interrupt assertion to ISR execution:

$$\text{Int Latency} = \text{Exception Entry} + \text{ISR Setup}$$

Exception entry involves:
- Stacking: 8 registers (R0-R3, R12, LR, PC, xPSR) = 32 bytes @ 4 bytes/cycle = 8 cycles
- Vector fetch and stack pop: 2 cycles
- **Total:** 10 cycles (configurable with tail-chaining optimization)

At 168 MHz: $10 / 168 \times 10^6 \approx 59.5$ ns

#### Bit-Banding

Cortex-M allows atomic single-bit operations through **bit-band aliasing**. Each bit in a 1 MB region maps to a 32-bit word in an alias region, enabling atomic bit manipulation without disabling interrupts.

**Bit-Band Address Formula:**

$$\text{Alias Address} = \text{Alias Base} + (\text{Byte Offset} \times 32) + (\text{Bit Number} \times 4)$$

For SRAM bit-banding (Alias Base = 0x22000000, SRAM Base = 0x20000000):

To set bit 3 of byte at 0x20000100:
$$\text{Alias Address} = 0x22000000 + (0x100 \times 32) + (3 \times 4)$$
$$= 0x22000000 + 0x2000 + 0xC = 0x2200200C$$

Writing 0x00000001 to 0x2200200C sets bit 3.

```cpp
// STM32L4 with ARM Cortex-M4
#define SRAM_BASE 0x20000000
#define SRAM_BB_BASE 0x22000000
#define PERIPH_BASE 0x40000000
#define PERIPH_BB_BASE 0x42000000

// Macro for bit-band alias address
#define BB_SRAM(addr, bit) \
    (SRAM_BB_BASE + ((addr - SRAM_BASE) * 32) + (bit * 4))

#define BB_PERIPH(addr, bit) \
    (PERIPH_BB_BASE + ((addr - PERIPH_BASE) * 32) + (bit * 4))

volatile uint32_t flags = 0;

// Atomic bit operations without disabling interrupts
void set_flag_bit(uint8_t bit) {
    volatile uint32_t *alias = (volatile uint32_t *)
        BB_SRAM((uint32_t)&flags, bit);
    *alias = 1;
}

uint8_t test_flag_bit(uint8_t bit) {
    volatile uint32_t *alias = (volatile uint32_t *)
        BB_SRAM((uint32_t)&flags, bit);
    return (*alias & 1);
}
```

### STM32 Microcontrollers

STM32 devices span multiple performance tiers from ultra-low-power M0+ to high-performance H7 series with dual cores and floating-point units.

#### Clock Tree and RCC (Reset and Clock Control)

The STM32 clock tree distributes clocks from multiple sources to different peripheral domains:

**Clock Source Options:**
- **HSI (High-Speed Internal):** 16 MHz RC oscillator, ±1% tolerance
- **HSE (High-Speed External):** Crystal oscillator (4-25 MHz typical)
- **LSI (Low-Speed Internal):** 32 kHz RC oscillator (±5% tolerance)
- **LSE (Low-Speed External):** 32.768 kHz crystal (RTC, watchdog)
- **PLL (Phase-Locked Loop):** Multiplies source frequency

**PLL Output Frequency Formula:**

$$f_{\text{PLL\_out}} = f_{\text{source}} \times \frac{M}{N} \times \frac{1}{P}$$

where:
- $f_{\text{source}}$ = Input frequency (HSI or HSE)
- $M$ = Multiplier (1-512)
- $N$ = Divider (1-128)
- $P$ = Output divider (2, 4, 6, or 8)

**Example: STM32L4 with 8 MHz HSE:**

Target frequency: 80 MHz (maximum for L4)
$$f_{\text{PLL}} = 8 \text{ MHz} \times \frac{40}{1} \times \frac{1}{4} = 80 \text{ MHz}$$

So: $M = 40$, $N = 1$, $P = 4$

**Power Consumption Scaling:**

Dynamic power dissipation follows:

$$P = C \cdot f \cdot V^2$$

where:
- $C$ = Capacitance
- $f$ = Frequency
- $V$ = Supply voltage

Doubling the frequency with the same voltage increases power by 2×. Reducing voltage from 3.3V to 1.8V reduces power by $(1.8/3.3)^2 \approx 0.3×$.

```cpp
// STM32L476 RCC Configuration (using STM32 HAL)
#include "stm32l4xx_hal.h"

void SystemClock_Config(void) {
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};
    
    // Enable HSE oscillator
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSE;
    RCC_OscInitStruct.HSEState = RCC_HSE_ON;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_ON;
    RCC_OscInitStruct.PLL.PLLSource = RCC_PLLSOURCE_HSE;
    RCC_OscInitStruct.PLL.PLLM = 1;   // Divide by 1
    RCC_OscInitStruct.PLL.PLLN = 40;  // Multiply by 40
    RCC_OscInitStruct.PLL.PLLP = RCC_PLLP_DIV4;  // Divide by 4
    RCC_OscInitStruct.PLL.PLLQ = RCC_PLLQ_DIV2;  // For 48 MHz USB
    RCC_OscInitStruct.PLL.PLLR = RCC_PLLR_DIV2;  // SYSCLK output
    
    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK) {
        Error_Handler();
    }
    
    // Configure system clocks
    RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK |
                                  RCC_CLOCKTYPE_SYSCLK |
                                  RCC_CLOCKTYPE_PCLK1 |
                                  RCC_CLOCKTYPE_PCLK2;
    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;   // 80 MHz
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;    // 80 MHz
    RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;    // 80 MHz
    
    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_4) != HAL_OK) {
        Error_Handler();
    }
}
```

#### GPIO Alternate Functions

GPIOs can be configured as inputs, outputs, or alternate functions (AF) to connect to peripherals. Each STM32 pin supports multiple AFs:

**GPIO Mode Configuration:**
- **Input:** Reads external signal
- **Output:** Drives external signal (open-drain or push-pull)
- **Alternate Function:** Connected to peripheral (UART, SPI, PWM, etc.)
- **Analog:** Connected to ADC or DAC

Each pin has 16 possible alternate functions (AF0-AF15), configured via AFRL (pins 0-7) and AFRH (pins 8-15) registers.

**Example: STM32L4 UART Configuration**

USART1 on PA9 (TX), PA10 (RX) requires:
- PA9 → AF7 (USART1_TX)
- PA10 → AF7 (USART1_RX)

```cpp
// STM32L4 GPIO alternate function setup
void UART1_Init(void) {
    // Enable GPIO port A clock
    __HAL_RCC_GPIOA_CLK_ENABLE();
    
    // Enable USART1 clock
    __HAL_RCC_USART1_CLK_ENABLE();
    
    // Configure PA9 as USART1_TX (AF7)
    GPIO_InitTypeDef GPIO_InitStruct = {0};
    GPIO_InitStruct.Pin = GPIO_PIN_9;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;  // Alternate function, push-pull
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_VERY_HIGH;
    GPIO_InitStruct.Alternate = GPIO_AF7_USART1;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
    
    // Configure PA10 as USART1_RX (AF7)
    GPIO_InitStruct.Pin = GPIO_PIN_10;
    GPIO_InitStruct.Mode = GPIO_MODE_AF_PP;
    GPIO_InitStruct.Alternate = GPIO_AF7_USART1;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);
}
```

### PIC Microcontrollers

PIC microcontrollers employ Harvard architecture with separate instruction and data memory spaces, requiring specialized techniques for program memory access.

#### Harvard Architecture and Bank Switching

In Harvard architecture, program memory (Flash) and data memory (RAM) use completely separate address spaces and buses:

| Space | PIC16F887 | PIC18F4550 |
|-------|-----------|-----------|
| Program Memory | 0x0000 - 0x1FFF | 0x000000 - 0x7FFF |
| Data Memory | 0x00 - 0x1FF | 0x000 - 0xFFF |
| Architecture | 14-bit instructions | 16-bit instructions |

**Bank Switching:**

PIC16 and PIC18 devices organize RAM into banks (usually 128 bytes or 256 bytes each). The Status register (RP bits) selects the active bank:

For PIC16F887 (256-byte data memory in 4 banks):
- **Bank 0:** 0x00 - 0x7F (general-purpose)
- **Bank 1:** 0x80 - 0xFF (general-purpose)
- **Bank 2:** 0x100 - 0x17F (special function registers, SFRs)
- **Bank 3:** 0x180 - 0x1FF (SFRs)

**Bank Selection Formula:**

$$\text{Effective Address} = \text{Bank Base} + \text{Offset}$$

To select Bank 2 and read register at offset 0x1A:
$$\text{Actual Address} = 0x100 + 0x1A = 0x11A$$

In PIC16 assembly:
```asm
movlw 0x1A      ; Load offset into W
banksel 0x11A   ; Assembler selects correct bank
movf 0x1A, W    ; Compiler handles bank selection automatically
```

#### Program Memory Access

Reading constants or data stored in Flash requires special techniques since the CPU cannot directly address program memory:

**PIC16 Table Read:**
```asm
; Read byte from program memory address in TBLPTR
TBLRD*          ; Read from TBLPTR (indirect addressing)
; Result in TABLAT register
```

**PIC18 Direct Read:**
```asm
; PIC18 allows direct program memory reads
movlw HIGH(MY_CONST)
movwf TBLPTRH
movlw LOW(MY_CONST)
movwf TBLPTRL
TBLRD*
; Result in TABLAT
```

**C Language with PICs (using Microchip XC compiler):**

```c
#include <xc.h>

// Store constant in program memory
const unsigned char CONST_TABLE[] = {10, 20, 30, 40};

// Function to read from program memory
unsigned char read_program_memory(unsigned int address) {
    TBLPTRU = (address >> 16) & 0xFF;
    TBLPTRH = (address >> 8) & 0xFF;
    TBLPTRL = address & 0xFF;
    __asm("TBLRD*");  // Read from table
    return TABLAT;
}

void main(void) {
    unsigned char value = read_program_memory((unsigned int)&CONST_TABLE[2]);
    // value = 30
}
```

---

## See Also

- [[C and C++ Programming for Embedded]]
- [[IDEs and Frameworks]]
- [[I2C Protocol]]
- [[SPI Protocol]]
- [[UART Protocol]]
- [[1-Wire Protocol]]

