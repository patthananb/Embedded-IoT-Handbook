---
title: "PID Cascades"
aliases:
  - "PID Control"
tags:
  - control-theory
  - pid
  - cascade-control
  - tuning
  - ziegler-nichols
created: 2026-04-14
---

## 3.6 PID Cascades

### Single-Loop PID Control: Theory and Transfer Functions

PID (Proportional-Integral-Derivative) control is the most widely used feedback control structure in motor applications. For motor control, PID loops are often cascaded in a multi-layer structure: current loops (inner) for fast torque control, speed loops (outer) for reference tracking.

#### Continuous-Time PID Transfer Function:

The error signal is defined as:
$$e(t) = r(t) - y(t)$$

where $r(t)$ is the reference (desired speed/current) and $y(t)$ is the measured output.

The control law is:
$$u(t) = K_p e(t) + K_i \int_0^t e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

where:
- $K_p$ = proportional gain
- $K_i$ = integral gain
- $K_d$ = derivative gain

**Transfer function form**:

$$U(s) = K_p E(s) + \frac{K_i}{s} E(s) + K_d s E(s)$$

$$U(s) = \left(K_p + \frac{K_i}{s} + K_d s\right) E(s)$$

$$\boxed{C(s) = \frac{U(s)}{E(s)} = K_p + \frac{K_i}{s} + K_d s = \frac{K_d s^2 + K_p s + K_i}{s}}$$

**Time-Domain Representation**:

In discrete time (for digital implementation):
$$u[k] = K_p e[k] + K_i \sum_{j=0}^{k} e[j] T_s + K_d \frac{e[k] - e[k-1]}{T_s}$$

where $T_s$ is the sampling period.

#### Understanding PID Terms:

**Proportional (P) Term**: $K_p e(t)$
- Provides immediate response to error
- Creates a restoring force proportional to the error magnitude
- Alone, cannot eliminate steady-state error for ramp inputs
- High $K_p$ → faster response but overshoot and oscillation

**Integral (I) Term**: $K_i \int e(t) dt$
- Accumulates errors over time
- Drives steady-state error to zero (even for constant disturbances)
- Slow response; excessive $K_i$ causes instability and windup

**Derivative (D) Term**: $K_d \frac{de(t)}{dt}$
- Anticipates error changes by responding to error rate
- Provides damping and reduces overshoot
- Amplifies measurement noise
- Must be filtered in practical implementations

### Cascade Control Architecture: Current Loop → Speed Loop

Motor control systems use a cascade (hierarchical) control structure with multiple feedback loops:

```
┌─────────────────────────────────────────┐
│        Speed Control Loop (Outer)       │
│     (Slow: 100-500 Hz bandwidth)        │
└────────────┬────────────────────────────┘
             │ i_q_ref
             ↓
┌─────────────────────────────────────────┐
│     Current Control Loop (Inner)        │
│    (Fast: 1-10 kHz bandwidth)           │
└────────────┬────────────────────────────┘
             │
             ↓ PWM Gate Signals
          ┌──────┐
          │ MOSFET Inverter
          │ 3-Phase Bridge
          └──────┘
             │
             ↓
        ┌─────────┐
        │ Motor   │
        │ BLDC    │
        └─────────┘
```

**Outer Loop (Speed Control)**:
- Reference: $\omega^*$ (desired speed)
- Feedback: $\omega$ (measured speed from encoder or estimated)
- Error: $\epsilon_\omega = \omega^* - \omega$
- Output: $i_q^*$ (torque command)
- Controller: Speed PID with parameters $(K_{p,\omega}, K_{i,\omega}, K_{d,\omega})$

$$i_q^* = K_{p,\omega} \epsilon_\omega + K_{i,\omega} \int \epsilon_\omega dt + K_{d,\omega} \frac{d\epsilon_\omega}{dt}$$

**Inner Loop (Current Control)**:
- Reference: $i_q^*$ (from outer loop)
- Feedback: $i_q$ (measured q-axis current via Clarke+Park transform)
- Error: $\epsilon_{i} = i_q^* - i_q$
- Output: $v_q^*$ (q-axis voltage command)
- Controller: Current PID with parameters $(K_{p,i}, K_{i,i}, K_{d,i})$

$$v_q^* = K_{p,i} \epsilon_i + K_{i,i} \int \epsilon_i dt + K_{d,i} \frac{d\epsilon_i}{dt}$$

#### Cascade Control Benefits:

1. **Decoupling**: Each loop operates at appropriate bandwidth; outer loop doesn't need to know current loop details
2. **Stability**: Inner loop stabilizes the fast current dynamics; outer loop can focus on slower speed tracking
3. **Disturbance rejection**: Inner loop quickly rejects torque disturbances; outer loop rejects load changes
4. **Tuning**: Separate tuning of each loop; inner loop tuned for fast response, outer loop for smooth tracking

#### Bandwidth Separation Requirement:

For stable cascade control, the bandwidths must satisfy:

$$\omega_{BW,outer} < \omega_{BW,inner} / 5 \text{ (rule of thumb)}$$

For example:
- Inner current loop: 5 kHz bandwidth
- Outer speed loop: < 1 kHz bandwidth

This ensures the inner loop settles quickly before the outer loop makes new commands.

### Tuning Methods: Ziegler-Nichols and Bandwidth-Based Design

#### Ziegler-Nichols Tuning (Critical Gain Method):

**Procedure**:

1. Set $K_i = 0$ and $K_d = 0$ (proportional-only control)
2. Increase $K_p$ until the system exhibits continuous oscillation (on the verge of instability)
3. Record the critical gain: $K_{p,crit}$ and oscillation period: $T_{crit}$
4. Calculate PID gains from the table:

| Controller Type | $K_p$ | $K_i$ | $K_d$ |
|-----------------|-------|-------|-------|
| P-only | $0.5 K_{p,crit}$ | 0 | 0 |
| PI | $0.45 K_{p,crit}$ | $1.2 K_p / T_{crit}$ | 0 |
| PID | $0.6 K_{p,crit}$ | $2 K_p / T_{crit}$ | $K_p T_{crit} / 8$ |

**Example - Current Loop Tuning**:

For an inner current loop with measured critical parameters:
- $K_{p,crit} = 50$ V/A
- $T_{crit} = 2$ ms (at the edge of instability)

Using the PID formula:
$$K_p = 0.6 \times 50 = 30 \text{ V/A}$$
$$K_i = \frac{2 \times 30}{0.002} = 30000 \text{ (V/A)/s}$$
$$K_d = \frac{30 \times 0.002}{8} = 0.0075 \text{ V·s/A}$$

These gains provide a marginally damped step response with ~25% overshoot.

#### Bandwidth-Based Design:

For a desired closed-loop bandwidth $\omega_{BW}$, the PID gains are designed to achieve this bandwidth while maintaining good stability margins.

**For a first-order system** (approximate model):
$$G(s) = \frac{K}{T s + 1}$$

where $K$ is the system DC gain and $T$ is the time constant.

A desired closed-loop pole at $s = -\omega_{BW}$:
$$\text{Closed loop: } \frac{K C(s)}{1 + K C(s)} \approx \frac{\omega_{BW}}{s + \omega_{BW}}$$

For a PI controller:
$$C(s) = K_p + \frac{K_i}{s}$$

The loop transfer function is:
$$L(s) = K C(s) G(s) = K (K_p + \frac{K_i}{s}) \frac{K_0}{T s + 1}$$

Matching to desired bandwidth via pole-placement:
$$K_p \approx \frac{T \omega_{BW}}{K_0}$$
$$K_i \approx \frac{\omega_{BW}}{K_0}$$

**Practical Design Rule**:

For a motor current loop with desired bandwidth $\omega_{BW}$:
- System inductance: $L$ (H)
- System resistance: $R$ (Ω)
- Desired bandwidth: $\omega_{BW}$ (rad/s)

$$K_p = L \omega_{BW}$$
$$K_i = R \omega_{BW}$$

**Worked Example**:

Motor parameters:
- Phase inductance: $L = 5$ mH = 0.005 H
- Phase resistance: $R = 1$ Ω
- Desired current loop bandwidth: $f_{BW} = 500$ Hz → $\omega_{BW} = 2\pi \times 500 = 3141$ rad/s

Using the design rules:
$$K_p = 0.005 \times 3141 = 15.7 \text{ V/A}$$
$$K_i = 1 \times 3141 = 3141 \text{ (V/A)/s}$$

These values can be fine-tuned experimentally based on step response testing.

### Anti-Windup Strategies and Derivative Filtering

#### Integral Windup Problem:

Integral windup occurs when the actual system output is saturated (cannot track the reference), but the integral term continues to accumulate. This causes the controller output to become very large, delaying recovery when the system becomes unsaturated.

**Example Scenario**:
- Motor speed reference ramps up quickly
- Current command saturates at max PWM
- Motor cannot accelerate faster
- Integral term keeps increasing: $K_i \int e \, dt$ becomes huge
- When saturation is finally relieved, the large integral causes overshoot and oscillation

**Cause**: The error persists during saturation, and the integral term doesn't "know" the system cannot respond.

#### Anti-Windup Solutions:

**1. Back-Calculation (Conditional Integration)**:

Modify the integral term to only accumulate when the controller output is not saturated:

$$i_term = i_{term,prev} + K_i e[k] T_s$$

$$\text{if } u > u_{max}: \quad i_{term} = i_{term,prev} - K_{aw} (u - u_{max})$$
$$\text{if } u < u_{min}: \quad i_{term} = i_{term,prev} - K_{aw} (u - u_{min})$$

where $K_{aw}$ is the anti-windup gain (typically 0.5 to 1.0).

The back-calculation subtracts a portion of the saturation overage, bringing the integral term back into the valid range.

**2. Clamping (Conditional Integration)**:

Explicitly limit the integral term's range:

$$i_{term} = \text{clamp}(i_{term,prev} + K_i e[k] T_s, i_{min}, i_{max})$$

where $i_{min}$ and $i_{max}$ are chosen based on the control output limits:

$$i_{max} = \frac{u_{max} - K_p e[k]}{K_i}$$

**3. Tracking Mode**:

In some controllers, when reference changes dramatically (e.g., emergency stop), the integral term is reset to match the current control output:

$$i_{term} = u_{current} - K_p e$$

This prevents accumulated error from causing large transients.

#### Derivative Filtering:

The derivative term $K_d \frac{de}{dt}$ is sensitive to measurement noise. A noisy error signal produces large noise spikes in the derivative, causing actuator chatter.

**Solution: Low-Pass Filtered Derivative**:

Instead of using raw error derivative, apply a first-order low-pass filter:

$$\frac{d\hat{e}}{dt} + \omega_f \hat{e} = \omega_f e$$

where $\omega_f$ is the filter cutoff frequency.

This gives a filtered error derivative:
$$\dot{\hat{e}}(t) = \frac{\omega_f}{s + \omega_f} \frac{de}{dt} \cdot e(t)$$

In discrete time:
$$\hat{e}_d[k] = \alpha_f \hat{e}_d[k-1] + (1 - \alpha_f) \frac{e[k] - e[k-1]}{T_s}$$

where:
$$\alpha_f = \frac{2 - \omega_f T_s}{2 + \omega_f T_s}$$

**Filter Cutoff Selection**:

Typically, $\omega_f = (5 \text{ to } 10) \times \omega_{BW}$, where $\omega_{BW}$ is the desired closed-loop bandwidth. This filters out sensor noise while maintaining responsiveness to genuine error changes.

**Alternative: Derivative on Output (Not Error)**:

Instead of filtering error derivative, directly filter the measured output:

$$u_d = K_d \frac{d(-y)}{dt}$$

where the negative sign accounts for feedback. This avoids amplifying reference noise (step changes in reference don't immediately excite the derivative).

---

## See Also

- [[Field-Oriented Control (FOC)]]
- [[RTOS Concepts]]
- [[MATLAB-Simulink Model-Based Design]]
- [[Park Transform]]

