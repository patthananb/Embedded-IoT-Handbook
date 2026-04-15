---
title: "MATLAB-Simulink Model-Based Design"
aliases:
  - "MATLAB"
  - "Simulink"
tags:
  - algorithm
  - matlab
  - simulink
  - model-based-design
created: 2026-04-14
---

## 4.1 MATLAB/Simulink Model-Based Design

### Model-Based Design Workflow

MATLAB and Simulink are industry-standard tools for designing, simulating, and implementing motor control algorithms. The model-based design workflow enables systematic development from high-level specifications down to embedded code.

#### Design Flow:

```
1. Algorithm Design (Simulink blocks)
         ↓
2. Simulation & Validation (step inputs, ramps, disturbances)
         ↓
3. HIL (Hardware-in-the-Loop) Testing (real-time simulation)
         ↓
4. Code Generation (Embedded Coder → C code)
         ↓
5. Deployment to MCU (Real-time execution)
         ↓
6. Tuning & Optimization (parameter adjustment)
```

#### Simulink Block Libraries for Motor Control:

- **SimPowerSystems**: Power electronics blocks (inverters, PWM, power loss)
- **Motor Control Blockset**: Ready-made FOC, space vector PWM, sensors
- **SimscapeMultibody**: Mechanical system modeling (load dynamics, inertia)
- **Stateflow**: Finite state machines (startup sequences, protection logic)
- **Fixed-Point Designer**: Integer arithmetic for embedded deployment

### Transfer Function Analysis and Bode Plots

Motor control system analysis relies on linear systems theory, where frequency response characterization via Bode plots provides insight into stability and performance.

#### Transfer Function Representations:

For a motor with feedback control, the system can be represented as:

**Open-Loop Transfer Function** (forward path without feedback):
$$L(s) = C(s) G_p(s) H(s)$$

where:
- $C(s)$ = controller transfer function
- $G_p(s)$ = process/motor transfer function
- $H(s)$ = sensor/measurement transfer function

**Closed-Loop Transfer Function**:
$$T(s) = \frac{Y(s)}{R(s)} = \frac{L(s)}{1 + L(s)}$$

#### Bode Plot Analysis:

The Bode plot shows magnitude and phase as functions of frequency:

**Magnitude Plot** (in dB):
$$|L(j\omega)| \text{ (dB)} = 20 \log_{10} |L(j\omega)|$$

**Phase Plot**:
$$\angle L(j\omega)$$ (in degrees)

**Key Frequency Response Metrics**:

- **Gain Crossover Frequency** ($\omega_{gc}$): Frequency where $|L(j\omega)| = 1$ (0 dB)
  - Approximates the closed-loop bandwidth

- **Phase Margin** (PM): 
$$PM = 180° + \angle L(j\omega_{gc})$$
  - Measure of stability; should be > 45° for good damping
  - PM ≈ 45° → ~20% overshoot in step response

- **Gain Margin** (GM):
$$GM = \frac{1}{|L(j\omega_{pc})|}$$
  where $\omega_{pc}$ is phase crossover frequency ($\angle L = -180°$)
  - Should be > 2 (> 6 dB) for good robustness

#### Example: Bode Analysis of PID-Controlled Current Loop

Consider a simple motor current model:
$$G_p(s) = \frac{K_I}{L s + R} = \frac{1}{s \tau_L + 1}$$

where $\tau_L = L/R = 5 \text{ mH} / 1 \text{ Ω} = 5 \text{ ms}$.

With a PI controller:
$$C(s) = K_p + \frac{K_i}{s} = K_p \frac{s + K_i/K_p}{s}$$

Choosing $K_p = 10$, $K_i = 1000$ (V/A and (V/A)/s respectively):

$$L(s) = \frac{10(s + 100)}{s(s \tau_L + 1)} = \frac{10(s + 100)}{s(0.005s + 1)}$$

The magnitude at $\omega = 100$ rad/s:
$$|L(j100)| = \frac{10 \sqrt{100^2 + 100^2}}{100 \sqrt{0.005^2 \times 100^2 + 1}} = \frac{10 \times 141.4}{100 \times \sqrt{0.25 + 1}} \approx 12.9$$

$$|L(j100)| \text{ (dB)} = 20 \log(12.9) \approx 22.2 \text{ dB}$$

The gain crossover frequency is where $|L(j\omega)| = 1$:

$$\frac{10(j\omega + 100)}{j\omega(0.005 j\omega + 1)} = 1$$

This requires numerical solution; typically found to be around $\omega_{gc} \approx 800$ rad/s (≈ 127 Hz).

The phase margin at this frequency would ensure stable, well-damped response.

---

## See Also

- [[PID Cascades]]
- [[Python Data Analysis for Embedded Systems]]
- [[Real-Time Signal Processing]]
- [[Design Tools]]

