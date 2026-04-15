---
title: "Development Tools MOC"
aliases:
  - "Dev Tools"
tags:
  - moc
  - tools
created: 2026-04-14
---

# Development Tools

> IDEs, version control, measurement instruments, and EDA tools for embedded engineering.

## Notes

### Software Tools
- [[IDEs and Frameworks]] — Arduino Core (deep dive), ESP-IDF, STM32 HAL, PlatformIO
- [[Version Control]] — Git branching for firmware, semantic versioning, GitHub CI/CD

### Measurement & Debug
- [[Hardware Tools]] — Oscilloscope (BW ≥ 5×f), logic analyzer, multimeter (true RMS)

### PCB & Simulation
- [[Design Tools]] — KiCAD, Altium Designer, MATLAB Control System Toolbox

## Key Formulas

- **Oscilloscope BW**: $BW \geq 5 \times f_{signal}$ (for < 2% amplitude error)
- **Rise Time**: $t_r = 0.35 / BW$
- **True RMS**: $V_{rms} = \sqrt{\frac{1}{T}\int_0^T v^2(t)\,dt}$
- **Microstrip Z₀**: $Z_0 = \frac{87}{\sqrt{\epsilon_r + 1.41}}\ln\left(\frac{5.98h}{0.8w}\right)$

---

**Parent**: [[Home]]
