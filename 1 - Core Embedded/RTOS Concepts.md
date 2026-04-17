---
title: "RTOS Concepts"
aliases:
  - "Real-Time OS"
tags:
  - embedded
  - rtos
  - freertos
  - threadx
  - scheduling
  - real-time
created: 2026-04-14
---


## 1.4 RTOS Concepts

### FreeRTOS Fundamentals

FreeRTOS is the most widely deployed real-time kernel for microcontrollers, offering open-source reliability with commercial support. Understanding task states, scheduling theory, and priority inversion is essential for correct RTOS design.

#### Task States and State Transitions

Every FreeRTOS task exists in one of four states:

**Ready State:** Task is eligible to run but another task has higher priority or is executing.

**Running State:** Task is currently executing on the CPU. On single-core systems, exactly one task is running.

**Blocked State:** Task is waiting for an event (timer, semaphore, queue, I/O completion). The task does not consume CPU time.

**Suspended State:** Task is explicitly suspended via `vTaskSuspend()`. Only `vTaskResume()` can unblock it.

**State Transition Diagram:**

```
                    ┌─────────────────────────────────────┐
                    │  Task Created (xTaskCreate)         │
                    └─────────────────┬───────────────────┘
                                      │
                                      ▼
                    ┌─────────────────────────────────────┐
           ┌────────→  Ready State (highest priority)  ◄──┐
           │        │  Waits for CPU time               │  │
           │        └─────────────────────────────────────┘  │
           │                        │                        │
           │ Event occurs           │ Scheduler selects      │
           │ (timer expires,        │ task with highest      │
           │  semaphore given,      │ priority               │
           │  vTaskResume called)   │                        │
           │                        ▼                        │
           │        ┌─────────────────────────────────────┐  │
           │        │  Running State                      │  │
           │        │  Task executing on CPU              │  │
           │        └────────────┬──────────────────────────┘
           │                     │
           │ ┌──────────────────┼──────────────────────┐
           │ │                  │                      │
           │ │ (Pre-emption)    │ (Wait for event)     │ (Suspend)
           │ │                  │                      │
           │ ▼                  ▼                      ▼
           │ Ready       ┌──────────────────────┐  Suspended
           │    ▲        │  Blocked State       │      │
           │    │        │  Waiting for:        │      │
           │    │        │  - Timer (delay)     │      │
           │    │        │  - Semaphore         │      │
           │    │        │  - Queue             │      │
           │    │        │  - Notification      │      │
           │    │        │  - Mutex             │      │
           │    │        └──────────────────────┘      │
           │    │                │                     │
           │    │ Event occurs   │                     │
           │    └────────────────┘                     │
           │                                  vTaskResume
           │                                     │
           └─────────────────────────────────────┘
```

#### Scheduler Theory: Rate-Monotonic Analysis

The **Rate-Monotonic Scheduler** assigns priorities inversely proportional to task periods: tasks with shorter periods receive higher priorities. This optimal strategy is proven to maximize CPU utilization while guaranteeing deadline compliance.

**Schedulability Condition (RMA Bound):**

For a set of $n$ periodic tasks with computation times $C_i$ and periods $T_i$, the utilization factor is:

$$U = \sum_{i=1}^{n} \frac{C_i}{T_i}$$

A sufficient (but not necessary) condition for schedulability is:

$$U \leq n \left( 2^{1/n} - 1 \right) = U_{\text{RMA}}$$

**RMA Utilization Bounds:**

| Number of Tasks | $U_{\text{RMA}}$ | % CPU Capacity |
|-----------------|-------------------|----------------|
| 1 | 1.000 | 100% |
| 2 | 0.828 | 82.8% |
| 3 | 0.780 | 78.0% |
| 4 | 0.756 | 75.6% |
| ∞ | ln(2) ≈ 0.693 | 69.3% |

**Worked Example:**

Three tasks:
- Task A: $C_A = 10$ ms, $T_A = 40$ ms (period 40 ms, compute 10 ms)
- Task B: $C_B = 15$ ms, $T_B = 60$ ms
- Task C: $C_C = 5$ ms, $T_C = 100$ ms

Calculate utilization:
$$U = \frac{10}{40} + \frac{15}{60} + \frac{5}{100} = 0.25 + 0.25 + 0.05 = 0.55$$

RMA bound for 3 tasks:
$$U_{\text{RMA}} = 3(2^{1/3} - 1) = 3(1.26 - 1) = 0.78$$

Since $0.55 < 0.78$, the tasks are **guaranteed schedulable** with rate-monotonic priorities:
1. **Task A** (period 40 ms) → Priority 3 (highest)
2. **Task B** (period 60 ms) → Priority 2
3. **Task C** (period 100 ms) → Priority 1 (lowest)

```cpp
#include <Arduino_FreeRTOS.h>

// Configuration for rate-monotonic scheduling
#define TASK_A_PERIOD_MS 40
#define TASK_B_PERIOD_MS 60
#define TASK_C_PERIOD_MS 100

// Priority assignment (inversely proportional to period)
#define TASK_A_PRIORITY 3  // Highest (shortest period)
#define TASK_B_PRIORITY 2
#define TASK_C_PRIORITY 1  // Lowest (longest period)

void task_a(void *pvParameters) {
    unsigned long last_wake_time = xTaskGetTickCount();
    
    while (1) {
        // Compute for ~10 ms
        uint32_t sum = 0;
        for (int i = 0; i < 1000000; i++) {
            sum += i;
        }
        
        // Delay until next period (40 ms)
        vTaskDelayUntil(&last_wake_time, 
                        pdMS_TO_TICKS(TASK_A_PERIOD_MS));
    }
}

void task_b(void *pvParameters) {
    unsigned long last_wake_time = xTaskGetTickCount();
    
    while (1) {
        // Compute for ~15 ms
        uint32_t sum = 0;
        for (int i = 0; i < 1500000; i++) {
            sum += i;
        }
        
        // Delay until next period (60 ms)
        vTaskDelayUntil(&last_wake_time, 
                        pdMS_TO_TICKS(TASK_B_PERIOD_MS));
    }
}

void setup() {
    Serial.begin(115200);
    
    // Create tasks with rate-monotonic priorities
    xTaskCreate(task_a, "TaskA", 128, NULL, 
                TASK_A_PRIORITY, NULL);
    xTaskCreate(task_b, "TaskB", 128, NULL, 
                TASK_B_PRIORITY, NULL);
    
    vTaskStartScheduler();
}

void loop() {
    // FreeRTOS scheduler takes over
}
```

#### Priority Inversion and Solutions

**Priority inversion** occurs when a high-priority task is blocked waiting for a resource held by a lower-priority task, allowing a medium-priority task to execute.

**Classic Example:**

- **Task H (High):** Priority 10, needs Mutex M
- **Task M (Medium):** Priority 5
- **Task L (Low):** Priority 1, holds Mutex M

**Problematic Execution Sequence:**

```
Time 0:    Task L acquires Mutex M
Time 10:   Task H runs, attempts to acquire Mutex M (BLOCKED)
Time 20:   Task M runs (H blocked by L through M!)
Time 30:   Task M continues executing
Time 40:   Task L releases Mutex M
Time 50:   Task H resumes (total delay = 50 ms)
```

The medium-priority task delayed the high-priority task by 40 ms—priority inversion.

**Solution 1: Priority Inheritance**

When a high-priority task blocks on a mutex held by a low-priority task, the low-priority task temporarily inherits the high task's priority:

```cpp
// FreeRTOS with priority inheritance (configurable)
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();

void task_high(void *pvParameters) {
    while (1) {
        // Attempt to acquire mutex (blocks if held)
        if (xSemaphoreTake(mutex, pdMS_TO_TICKS(100)) == pdTRUE) {
            // Critical section
            Serial.println("Task H: Mutex acquired");
            vTaskDelay(pdMS_TO_TICKS(10));
            xSemaphoreGive(mutex);
        }
    }
}

void task_low(void *pvParameters) {
    while (1) {
        // Low priority task
        if (xSemaphoreTake(mutex, pdMS_TO_TICKS(100)) == pdTRUE) {
            // While holding mutex, priority is boosted to Task H's level
            Serial.println("Task L: Mutex acquired (priority inherited)");
            vTaskDelay(pdMS_TO_TICKS(5));  // Brief hold
            xSemaphoreGive(mutex);
        }
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}
```

**Solution 2: Priority Ceiling Protocol**

Assign a ceiling priority to each mutex equal to the highest priority of any task that can lock it:

$$\text{Ceiling Priority} = \max(\text{Priority}_i : \text{Task}_i \text{ uses Mutex})$$

When a task acquires the mutex, its priority is immediately boosted to the ceiling, preventing medium-priority tasks from preempting.

**Solution 3: Eliminate Locks**

Use lock-free data structures or message passing instead of shared memory:

```cpp
// Lock-free approach using queues
QueueHandle_t data_queue = xQueueCreate(10, sizeof(uint16_t));

void task_producer(void *pvParameters) {
    while (1) {
        uint16_t data = analogRead(A0);
        xQueueSend(data_queue, &data, portMAX_DELAY);
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

void task_consumer(void *pvParameters) {
    uint16_t data;
    while (1) {
        if (xQueueReceive(data_queue, &data, portMAX_DELAY) == pdTRUE) {
            // No mutex needed - queue handles synchronization
            Serial.println(data);
        }
    }
}
```

### ThreadX and Alternative RTOS

ThreadX (Azure RTOS) is a commercial RTOS with deterministic scheduling and extensive middleware. Key distinctions from FreeRTOS:

**Thread States (ThreadX):**
- Ready
- Executing (current context)
- Suspended
- Terminated
- Completed

**Preemption and Threshold:**

ThreadX provides **preemption-threshold** capability: a thread can raise its effective priority to block lower-priority preemption while still running:

```c
// ThreadX thread creation
UINT thread_create(TX_THREAD *thread_ptr, 
                   CHAR *name_ptr,
                   VOID (*entry_function)(ULONG),
                   ULONG entry_input,
                   VOID *stack_start, 
                   ULONG stack_size,
                   UINT priority,
                   UINT preempt_threshold,
                   ULONG time_slice,
                   UINT auto_start);

// Example: Thread with priority 10, preemption threshold 5
// This thread can only be preempted by threads with priority > 10
// It blocks preemption from threads with priority 0-5 (below threshold)
tx_thread_create(&app_thread, "App", app_entry, 0,
                 thread_stack, STACK_SIZE,
                 10,  // Priority
                 5,   // Preemption threshold
                 1,   // Time slice
                 TX_AUTO_START);
```

### Real-Time Constraints: WCET and Deadline Analysis

**Worst-Case Execution Time (WCET)** is the maximum time a task can take under any input conditions:

$$\text{WCET} = \max_{\text{all inputs}} T_{\text{execution}}$$

WCET analysis incorporates:
- Cache misses: add $T_{\text{miss}} \times \text{miss\_count}$ cycles
- Branch mispredictions: add penalty per misprediction
- Memory stalls: account for bus contention
- Interrupt latency: worst case from highest-priority interrupt

**Deadline Miss Rate (DMR):**

For periodic tasks, the DMR is the probability that deadline is missed:

$$\text{DMR} = \frac{\text{Number of Missed Deadlines}}{\text{Total Number of Periods}}$$

For safety-critical systems: $\text{DMR} < 10^{-6}$ (one miss per million cycles).

**Schedulability Analysis with Deadline Offset:**

If task $i$ has deadline $D_i$ and period $T_i$ where $D_i < T_i$:

$$\text{Slack} = D_i - C_i$$

The task must complete within its slack period. If multiple tasks share the same deadline:

$$\sum_{i} \frac{C_i}{D_i} \leq 1$$

**Example: Automotive Control System**

- **Engine Control Task:** $C = 5$ ms, $T = 10$ ms, $D = 8$ ms
- **Sensor Reading Task:** $C = 2$ ms, $T = 20$ ms, $D = 15$ ms
- **CAN Bus Task:** $C = 3$ ms, $T = 50$ ms, $D = 40$ ms

Utilization: $U = \frac{5}{10} + \frac{2}{20} + \frac{3}{50} = 0.5 + 0.1 + 0.06 = 0.66$

Deadline utilization: $\sum \frac{C_i}{D_i} = \frac{5}{8} + \frac{2}{15} + \frac{3}{40} = 0.625 + 0.133 + 0.075 = 0.833 < 1$ ✓

All deadlines can be met with appropriate scheduling.

### FreeRTOS Performance Benchmarks on ESP32

Understanding the performance characteristics of FreeRTOS primitives is essential for real-time design on the ESP32. The following benchmarks are measured via CPU cycle counting using `esp_cpu_get_cycle_count()` or inline assembly (`rsr ccount` instruction).

**Primitive Execution Times:**

| Operation | Time (ns) | Notes |
|-----------|-----------|-------|
| `digitalWrite()` | ~324 | GPIO toggle via HAL |
| `analogRead()` | ~81 µs | Single-channel ADC read (12-bit) |
| `dacWrite()` | ~18 µs | Single DAC channel write |
| Context switch | ~10 µs | Same core; includes ISR overhead |
| Task notification (same core) | 12–20 µs | `xSemaphoreGiveFromISR()` + context switch |
| Task notification (cross-core) | 15–25 µs | IPC overhead on dual-core ESP32 |

**Measurement Technique:**

Cycle-accurate timing on ESP32:

```cpp
#include "esp_cpu.h"

uint32_t start = esp_cpu_get_cycle_count();
digitalWrite(GPIO_PIN, HIGH);
digitalWrite(GPIO_PIN, LOW);
uint32_t end = esp_cpu_get_cycle_count();

uint32_t cycles = end - start;
float time_ns = cycles * (1000.0 / 240);  // 240 MHz clock on ESP32
```

**STM32duino + FreeRTOS Integration:**

For STM32 microcontrollers with FreeRTOS via the STM32duino core, common patterns include:

- **Non-blocking delay:** `vTaskDelay(pdMS_TO_TICKS(100))` suspends the task for 100 ms without blocking other tasks
- **Binary semaphore from ISR:**
  ```cpp
  SemaphoreHandle_t sem = xSemaphoreCreateBinary();
  
  void ISR_Handler(void) {
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xSemaphoreGiveFromISR(sem, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
  }
  
  void task_waiter(void *pvParams) {
    while (1) {
      if (xSemaphoreTake(sem, pdMS_TO_TICKS(1000)) == pdTRUE) {
        // Semaphore acquired; ISR has fired
      }
    }
  }
  ```

---

### Interrupt Handling and Latency

**Interrupt Latency Components:**

$$\text{Total Latency} = \text{IRQ Assertion} + \text{ISR Entry} + \text{ISR Execution} + \text{ISR Exit}$$

**IRQ Assertion to Entry Latency:**

On ARM Cortex-M with NVIC:

| Component | Cycles | Time @ 120 MHz |
|-----------|--------|---|
| Interrupt request → arbitration | 0-3 | 0-25 ns |
| Exception entry (stacking) | 8 | 67 ns |
| Vector fetch | 2 | 17 ns |
| ISR entry | 1-2 | 8-17 ns |
| **Total** | **11-13** | **92-108 ns** |

**ISR Execution Latency:**

Depends on ISR code. For a minimal ISR clearing an interrupt flag and waking a task:

```cpp
// Minimal ISR - ~10 cycles on ARM Cortex-M4
void EXTI0_IRQHandler(void) {
    EXTI->PR |= EXTI_PR_PR0;  // Clear flag (1 cycle)
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    xSemaphoreGiveFromISR(sem, &xHigherPriorityTaskWoken);  // ~8 cycles
    // Total: ~10 cycles = 83 ns @ 120 MHz
}
```

**ISR Exit Latency (Context Restoration):**

Cortex-M hardware automatically restores context:
- Unstacking: 8 registers = 8 cycles (64 ns @ 120 MHz)
- Return with priority update: 2 cycles (17 ns)

**FreeRTOS ISR Integration:**

```cpp
void external_interrupt_handler(void) {
    // ... ISR code ...
    
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;
    
    // Wake task from ISR
    vTaskNotifyGiveFromISR(task_handle, &xHigherPriorityTaskWoken);
    
    // Force context switch if higher priority task is now ready
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}
```

---

## See Also

- [[Firmware Development]]
- [[C and C++ Programming for Embedded]]
- [[PID Cascades]]

