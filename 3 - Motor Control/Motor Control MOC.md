---
title: "Motor Control MOC"
aliases:
  - "Advanced Control"
tags:
  - moc
  - motor-control
  - control-theory
created: 2026-04-14
---

# Motor Control & Advanced Control

> The complete FOC pipeline — from coordinate transforms to sensorless estimation to cascaded PID loops.

## FOC Signal Flow

```
3-phase currents (ia, ib, ic)
        │
        ▼
  [[Clarke Transform]]  →  iα, iβ  (stationary frame)
        │
        ▼
  [[Park Transform]]    →  id, iq  (rotating frame)
        │
        ▼
  [[PID Cascades]]      →  Vd, Vq  (voltage commands)
        │
        ▼
  Inverse Park → Inverse Clarke → PWM → [[H-Bridge Design|Power Stage]]
```

## Notes

- [[Field-Oriented Control (FOC)]] — Decoupling torque and flux, PMSM/BLDC models
- [[Clarke Transform]] — 3-phase → α-β stationary frame (power-invariant & amplitude-invariant)
- [[Park Transform]] — α-β → d-q rotating frame aligned with rotor flux
- [[Six-Step Commutation]] — Hall-sensor trapezoidal BLDC control
- [[Sensorless Algorithms]] — SMO, EKF, MRAS for position/speed estimation
- [[PID Cascades]] — Current/speed/position loops, Ziegler-Nichols tuning

## Key Formulas

- **Torque**: $T = \frac{3}{2} \cdot \frac{P}{2} \cdot \lambda_m \cdot i_q$
- **Clarke**: $\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \frac{2}{3}\begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix}\begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}$
- **Park**: $\begin{bmatrix} i_d \\ i_q \end{bmatrix} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta & \cos\theta \end{bmatrix}\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}$
- **PID**: $G(s) = K_p + \frac{K_i}{s} + K_d s$

---

**Parent**: [[Home]]
