---
title: "Firmware Development"
aliases:
  - "Firmware Dev"
tags:
  - embedded
  - firmware
  - boot-sequence
  - linker
created: 2026-04-14
---


## 1.2 Firmware Development

### Firmware Architecture Patterns

Embedded firmware operates under stringent constraints: limited memory, real-time deadlines, and no operating system support (in bare-metal systems). Three primary architectural patterns address these constraints with different tradeoffs.

#### Super-Loop Architecture (Polled)

The super-loop (or bare-metal) architecture executes a single infinite loop that polls peripherals and processes events sequentially:

```cpp
void setup() {
    // Initialize hardware
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);
    analogReference(EXTERNAL);
}

void loop() {
    // Main super-loop - continuously runs
    uint16_t adc_value = analogRead(A0);
    
    if (adc_value > THRESHOLD) {
        digitalWrite(LED_PIN, HIGH);
    } else {
        digitalWrite(LED_PIN, LOW);
    }
    
    // Process serial data if available
    if (Serial.available()) {
        char cmd = Serial.read();
        handle_command(cmd);
    }
    
    delay(10);  // Approximate 100 Hz loop rate
}
```

**Response Time Analysis:**
In a super-loop with a loop period of $T_{\text{loop}}$, the worst-case latency for detecting an event is:

$$\text{Latency}_{\text{max}} = T_{\text{loop}} + T_{\text{process}}$$

where $T_{\text{process}}$ is the time to process the detected event. For a 10 ms loop period and 5 ms processing, worst-case latency is 15 ms.

**Advantages:** Simple, minimal overhead, easy to understand and debug.
**Disadvantages:** Fixed loop rate makes prioritization difficult; variable processing time creates jitter; unresponsive to high-priority events until current iteration completes.

#### Event-Driven Architecture (Interrupt-Based)

Event-driven architecture uses interrupts to respond immediately to external events:

```cpp
volatile uint16_t button_press_count = 0;
volatile bool button_pressed = false;

// Interrupt Service Routine (ISR)
void button_interrupt() {
    button_pressed = true;
    button_press_count++;
}

void setup() {
    pinMode(BUTTON_PIN, INPUT_PULLUP);
    attachInterrupt(digitalPinToInterrupt(BUTTON_PIN), 
                    button_interrupt, FALLING);
}

void loop() {
    if (button_pressed) {
        button_pressed = false;
        Serial.print("Button pressed: ");
        Serial.println(button_press_count);
    }
}
```

**Interrupt Latency Formula:**
The time from event occurrence to ISR execution is:

$$\text{ISR Latency} = \text{Int Request} + \text{Arbitration} + \text{Context Save}$$

Typical latencies on ARM Cortex-M4:
- **Arbitration:** 0-3 clock cycles (depends on current instruction)
- **Context Save:** 12 clock cycles (save R0-R3, R12, LR, PC, xPSR)
- **Total:** 12-15 cycles, or ~0.5 µs at 48 MHz

**Advantages:** Responsive to asynchronous events; automatically prioritizes interrupts by NVIC priority level.
**Disadvantages:** ISRs must be short to avoid disrupting other tasks; shared data requires synchronization; ISR bugs are difficult to debug.

#### RTOS-Based Architecture (Threaded)

RTOS architectures decompose firmware into independent tasks with deterministic scheduling:

```cpp
#include <Arduino_FreeRTOS.h>

// Task: Read sensor data
void sensor_task(void *pvParameters) {
    while (1) {
        uint16_t adc_value = analogRead(A0);
        
        // Queue measurement for processing
        if (xQueueSend(sensor_queue, &adc_value, 
                       pdMS_TO_TICKS(10)) != pdPASS) {
            error_count++;
        }
        
        vTaskDelay(pdMS_TO_TICKS(50));  // 50 ms period
    }
}

// Task: Process sensor data
void process_task(void *pvParameters) {
    uint16_t value;
    while (1) {
        // Block until data available
        if (xQueueReceive(sensor_queue, &value, portMAX_DELAY)) {
            if (value > THRESHOLD) {
                digitalWrite(LED_PIN, HIGH);
            } else {
                digitalWrite(LED_PIN, LOW);
            }
        }
    }
}

void setup() {
    Serial.begin(115200);
    pinMode(LED_PIN, OUTPUT);
    
    // Create tasks
    xTaskCreate(sensor_task, "Sensor", 
                128, NULL, 2, NULL);
    xTaskCreate(process_task, "Process", 
                128, NULL, 1, NULL);
    
    // Start scheduler
    vTaskStartScheduler();
}

void loop() {
    // Never reached when FreeRTOS scheduler is running
}
```

**Task Scheduling Overhead:**
Context switching introduces overhead:

$$\text{Context Switch Time} = \text{Context Save} + \text{Scheduler} + \text{Context Restore}$$

On ARM Cortex-M4, typical values:
- Context Save/Restore: ~12-15 cycles each
- Scheduler operations: ~50-100 cycles
- **Total:** ~200-300 cycles, or ~10 µs at 48 MHz

For applications with 10+ tasks switching every 10 ms, overhead is negligible. For tight control loops (µs-level precision), RTOS adds latency that may be unacceptable.

**Advantages:** Tasks run independently; RTOS handles priorities and prevents priority inversion; supports synchronization primitives.
**Disadvantages:** Adds memory overhead (~2-3 KB); increased latency for high-priority events; debugging inter-task interactions is complex.

### Boot Sequence and Startup

The MCU boot sequence proceeds through several critical stages before executing application code:

1. **Reset Vector:** MCU loads program counter from reset vector (typically address 0x00000000 for ARM Cortex-M)
2. **Vector Table Setup:** Initialize interrupt vectors and exception handlers
3. **Linker Script Processing:** Memory regions are mapped according to linker script definitions
4. **RAM Initialization:** Copy initialized data from flash to RAM; clear BSS (uninitialized) section
5. **C Runtime Initialization:** Call global constructors and initialize static objects
6. **Main Entry:** Execute `main()` or `setup()` in Arduino environment

**Memory Initialization Formulas:**

Data section copy from flash to RAM:
$$\text{RAM Address} = \text{SRAM Base} + \text{Offset}$$
$$\text{Flash Address} = \text{Flash Base} + \text{Offset}$$

The bootloader or startup code performs byte-by-byte (or word-by-word) copy of initialized globals.

BSS (Block Started by Symbol) initialization zeros all uninitialized global variables:

$$\text{Clear Loop: while}(\text{bss\_ptr} < \text{bss\_end}) \{ *\text{bss\_ptr}++ = 0; \}$$

For Arduino on ATmega328P:
```
Vector table at 0x0000
Boot code at 0x3E00 (14 KB flash)
Application flash: 0x0000 - 0x3DFF
```

For Arduino with ESP32:
```
First-stage bootloader: 0x1000
Second-stage bootloader (QIO mode): 0x8000
Partition table: 0x8000
Application code: 0x10000 (configurable)
```

### Linker Scripts and Memory Mapping

The linker script defines memory regions and section placement, critical for embedded systems with non-uniform memory:

```linker
/* STM32L476 Memory Layout */
MEMORY
{
  FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 1M
  RAM (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
  EEPROM (rx) : ORIGIN = 0x08080000, LENGTH = 16K
}

SECTIONS
{
  .text :
  {
    KEEP(*(.isr_vector))        /* Interrupt vectors first */
    *(.text*)                    /* Code sections */
    *(.rodata*)                  /* Read-only data (const) */
  } > FLASH
  
  .data :
  {
    *(.data*)                    /* Initialized globals */
  } > RAM AT > FLASH             /* Load address in FLASH */
  
  .bss :
  {
    *(.bss*)                     /* Uninitialized globals */
    *(COMMON)
  } > RAM
}
```

**Memory Layout Calculation:**

For an application with:
- Code: 64 KB
- Read-only data: 8 KB
- Initialized data: 4 KB
- Uninitialized data: 20 KB
- Stack: 8 KB
- Heap: remaining

Total flash required: $64 + 8 = 72$ KB (code and const data)
Total RAM required: $4 + 20 + 8 + \text{heap} = 32 + \text{heap}$ KB

For a 1 MB flash and 128 KB RAM device, margins are: 928 KB flash, 96 KB RAM (if heap is 32 KB).

---

## See Also

- [[C and C++ Programming for Embedded]]
- [[RTOS Concepts]]
- [[IDEs and Frameworks]]

