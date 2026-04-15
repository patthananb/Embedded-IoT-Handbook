---
title: "Core Embedded MOC"
aliases:
  - "Embedded Fundamentals"
tags:
  - moc
  - embedded
created: 2026-04-14
---

# Core Embedded

> Fundamental skills for embedded systems development — from C programming to RTOS scheduling to circuit design.

## Notes

### Programming & Firmware
- [[C and C++ Programming for Embedded]] — Memory model, pointers, volatile, bit manipulation
- [[Firmware Development]] — Architecture patterns (super-loop, RTOS), boot sequence, linker scripts

### Microcontrollers
- [[Microcontroller Platforms]] — ESP32, ARM Cortex-M0/M4, STM32, PIC architectures

### Real-Time Systems
- [[RTOS Concepts]] — FreeRTOS, ThreadX, rate-monotonic scheduling, interrupt handling

### Hardware Fundamentals
- [[Circuit Design Fundamentals]] — Kirchhoff's laws, Thevenin/Norton, PCB schematic, component selection

## Key Formulas

- **Stack Frame**: $\text{Size} = \text{Return Addr} + \text{Saved Regs} + \text{Locals}$ (aligned)
- **RMA Utilization**: $U = \sum_{i=1}^{n} \frac{C_i}{T_i} \leq n(2^{1/n} - 1)$
- **Bit-band Address**: $\text{addr} = \text{alias\_base} + (\text{byte\_offset} \times 32) + (\text{bit\_number} \times 4)$

---

**Parent**: [[Home]]
