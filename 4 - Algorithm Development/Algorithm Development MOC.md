---
title: "Algorithm Development MOC"
aliases:
  - "Signal Processing"
  - "DSP"
tags:
  - moc
  - algorithm
  - signal-processing
created: 2026-04-14
---

# Algorithm Development & Signal Processing

> Simulation, analysis, and real-time DSP for embedded control systems.

## DSP Pipeline

```
Analog Signal → [[Real-Time Signal Processing|ADC (Sampling)]] → [[Real-Time Signal Processing|Digital Filter (FIR/IIR)]]
    → [[Algorithm Development MOC|Control Logic / FFT]] → [[Real-Time Signal Processing|DAC / Actuation]]
```

## Notes

- [[MATLAB-Simulink Model-Based Design]] — Transfer functions, Bode plots, code generation
- [[Python Data Analysis for Embedded Systems]] — NumPy/SciPy FFT, sensor data pipelines
- [[Real-Time Signal Processing]] — Nyquist theorem, FIR/IIR filters, Z-transform, DFT/FFT

## Key Formulas

- **Nyquist**: $f_s \geq 2 f_{max}$
- **DFT**: $X[k] = \sum_{n=0}^{N-1} x[n] \cdot e^{-j2\pi kn/N}$
- **IIR (Direct Form I)**: $y[n] = \sum_{k=0}^{M} b_k x[n-k] - \sum_{k=1}^{N} a_k y[n-k]$
- **Z-transform**: $X(z) = \sum_{n=0}^{\infty} x[n] z^{-n}$

---

**Parent**: [[Home]]
