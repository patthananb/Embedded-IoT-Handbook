---
title: "C and C++ Programming for Embedded"
aliases:
  - "C/C++ Embedded"
tags:
  - embedded
  - programming
  - c
  - cpp
  - memory-model
created: 2026-04-14
---


## 1.1 C/C++ Programming for Embedded

### Memory Model and Address Space

Embedded C/C++ development demands intimate understanding of the memory model, as microcontrollers typically have kilobytes to megabytes of RAM and must operate with deterministic behavior. The memory hierarchy consists of three primary regions: **code space** (program memory, typically flash), **data space** (RAM for runtime variables), and **hardware registers** (memory-mapped peripherals).

On Harvard architecture processors (e.g., PIC), instruction memory and data memory occupy completely separate address spaces, requiring specialized instructions and compiler support for program memory access. Von Neumann architectures (ARM Cortex, ESP32) unify instruction and data spaces, simplifying access patterns but requiring careful management of cache behavior.

#### Stack and Heap Management

The **stack** grows downward (on most architectures) from a high memory address toward lower addresses. The stack stores return addresses, local variables, and function parameters with automatic lifecycle management. The fundamental stack allocation formula for a function is:

$$\text{Stack Frame Size} = \text{Arg Padding} + \text{Return Address} + \text{Saved Registers} + \text{Local Variables}$$

On an ARM Cortex-M4 with a 32-bit architecture, the return address occupies 4 bytes, and the compiler typically maintains 8-byte stack alignment. For example, a function with local variables totaling 24 bytes and saved registers of 16 bytes requires:

$$\text{Frame Size} = 4 + 16 + 24 = 44 \text{ bytes (rounded to } 48 \text{ for alignment)}$$

The **heap** grows upward from a low address and requires explicit allocation via `malloc()` or `new`. Heap fragmentation follows the pattern:

$$\text{Fragmentation Ratio} = \frac{\text{Unusable Free Blocks}}{\text{Total Free Memory}}$$

In embedded systems, heap allocation is often avoided entirely due to unpredictable timing and fragmentation. Real-time systems typically pre-allocate all required memory at startup.

```cpp
// Stack allocation - automatic, safe for RTOS
void process_sensor_data(void) {
    uint16_t samples[256];  // 512 bytes on stack
    volatile float temperature;  // 4 bytes, volatile for HW register
    // ... function body
}  // Automatic deallocation when function returns

// Heap allocation - use sparingly in embedded
uint16_t *buffer = (uint16_t *)malloc(1024 * sizeof(uint16_t));
if (buffer == NULL) {
    // Handle allocation failure - critical in embedded!
    error_handler();
}
free(buffer);  // Must pair with malloc
```

### Volatile Keyword and Hardware Registers

The **volatile** keyword instructs the compiler to suppress optimizations for a variable, ensuring every read and write occurs as written in source code. This is essential for hardware registers, which may change asynchronously or have side effects on access.

Without volatile, a compiler might optimize a loop reading a status register:

```cpp
// INCORRECT - compiler may optimize away the loop
uint32_t status;
while ((status = READ_STATUS_REG) & STATUS_READY);

// CORRECT - volatile prevents optimization
volatile uint32_t *status_ptr = (volatile uint32_t *)0x40000004;
while ((*status_ptr & STATUS_READY) == 0);
```

The volatile qualifier must be applied consistently throughout the pointer type:

```cpp
// Read-only status register (common for hardware)
volatile const uint32_t *status_reg = (volatile const uint32_t *)0x40000004;

// Read-write data register
volatile uint32_t *data_reg = (volatile uint32_t *)0x40000008;

// Volatile structure for memory-mapped peripheral
typedef struct {
    volatile uint32_t CTRL;      // Control register
    volatile uint32_t STATUS;    // Status register (read-only)
    volatile uint32_t DATA;      // Data register
} UART_Registers;

UART_Registers *uart0 = (UART_Registers *)0x40000000;
uart0->CTRL = 0x81;  // Always written as specified
uint32_t val = uart0->STATUS;  // Always read from hardware
```

### Bit Manipulation Fundamentals

Embedded systems frequently manipulate individual bits in hardware registers. The fundamental operations use bitwise operators with specific patterns:

**Setting a bit** at position $n$:
$$\text{value} = \text{value} \mid (1 \ll n)$$

**Clearing a bit** at position $n$:
$$\text{value} = \text{value} \land \sim(1 \ll n)$$

**Toggling a bit** at position $n$:
$$\text{value} = \text{value} \oplus (1 \ll n)$$

**Testing a bit** at position $n$:
$$\text{bit\_state} = (\text{value} \gg n) \land 1$$

**Extracting a field** of width $w$ starting at position $n$:
$$\text{field} = (\text{value} \gg n) \land ((1 \ll w) - 1)$$

```cpp
// Hardware PWM control register bits
#define PWM_ENABLE_BIT   0
#define PWM_MODE_BITS    1  // 2-bit field starting at bit 1
#define PWM_POLARITY_BIT 3

volatile uint32_t pwm_ctrl = 0;

// Set PWM_ENABLE (bit 0)
pwm_ctrl |= (1u << PWM_ENABLE_BIT);

// Clear PWM_ENABLE
pwm_ctrl &= ~(1u << PWM_ENABLE_BIT);

// Set PWM_MODE to 2 (extract 2 bits starting at bit 1)
// Clear the field first, then set the value
pwm_ctrl = (pwm_ctrl & ~(0x3u << PWM_MODE_BITS)) | (2u << PWM_MODE_BITS);

// Read PWM_POLARITY
uint8_t polarity = (pwm_ctrl >> PWM_POLARITY_BIT) & 1;
```

For frequently used bit operations, Arduino provides macros and helper functions:

```cpp
// Arduino bit manipulation helpers
#define BIT(n) (1UL << (n))
#define SET_BIT(reg, bit) ((reg) |= BIT(bit))
#define CLR_BIT(reg, bit) ((reg) &= ~BIT(bit))
#define TOG_BIT(reg, bit) ((reg) ^= BIT(bit))
#define TST_BIT(reg, bit) (((reg) & BIT(bit)) != 0)

// Using helpers for clarity
SET_BIT(pwm_ctrl, PWM_ENABLE_BIT);
if (TST_BIT(pwm_ctrl, PWM_POLARITY_BIT)) {
    // Polarity is active
}
```

### Pointer Arithmetic Fundamentals

Pointer arithmetic automatically scales by the size of the pointed-to type. For a pointer of type `T*`, incrementing by 1 advances the address by `sizeof(T)` bytes.

**Pointer Increment Formula:**
$$\text{Address}_{\text{new}} = \text{Address}_{\text{old}} + n \times \text{sizeof}(T)$$

where $n$ is the increment value and $T$ is the dereferenced type.

**Example with uint8_t (1 byte per element):**
```
uint8_t array[4] = {10, 20, 30, 40};
uint8_t *ptr = &array[0];  // ptr = 0x1000 (example address)

ptr++;  // ptr = 0x1001 (0x1000 + 1×sizeof(uint8_t))
ptr += 2;  // ptr = 0x1003 (0x1001 + 2×sizeof(uint8_t))
```

**Example with uint32_t (4 bytes per element):**
```
uint32_t regs[4];
uint32_t *ptr = &regs[0];  // ptr = 0x40000000 (example register base)

ptr++;  // ptr = 0x40000004 (0x40000000 + 1×sizeof(uint32_t))
ptr += 2;  // ptr = 0x4000000C (0x40000004 + 2×sizeof(uint32_t))
```

**Pointer Subtraction (Distance Calculation):**
$$\text{Distance} = \frac{\text{Address}_1 - \text{Address}_2}{\text{sizeof}(T)}$$

This yields the number of elements between two pointers:

```cpp
uint32_t array[10];
uint32_t *ptr1 = &array[7];
uint32_t *ptr2 = &array[2];

ptrdiff_t distance = ptr1 - ptr2;  // = 5 (5 × sizeof(uint32_t) bytes apart)
```

For hardware register access, pointer arithmetic enables compact register array handling:

```cpp
// Memory-mapped ADC channel registers (each 32-bit)
#define ADC_BASE 0x40020000
#define ADC_DATA_REG (ADC_BASE + 0x00)
#define ADC_CTRL_REG (ADC_BASE + 0x04)

// Using pointer arithmetic to access sequential registers
volatile uint32_t *adc_base = (volatile uint32_t *)ADC_BASE;
volatile uint32_t *adc_data = adc_base + 0;  // +0 × 4 = 0x40020000
volatile uint32_t *adc_ctrl = adc_base + 1;  // +1 × 4 = 0x40020004

// Read ADC data
uint32_t sample = *adc_data;

// Write control register
*adc_ctrl = 0x0001;  // Start conversion
```

**Void Pointer Arithmetic (Requires Casting):**
Standard C requires explicit casting for void pointers since `sizeof(void)` is undefined:

```cpp
void *buffer = malloc(256);
uint8_t *byte_ptr = (uint8_t *)buffer + 10;  // Advance 10 bytes
uint32_t *word_ptr = (uint32_t *)buffer + 5;  // Advance 20 bytes
```

---

## See Also

- [[Firmware Development]]
- [[Microcontroller Platforms]]
- [[RTOS Concepts]]

