---
title: "Sensorless Algorithms"
aliases:
  - "SMO"
  - "EKF"
  - "MRAS"
tags:
  - motor-control
  - sensorless
  - smo
  - ekf
  - mras
  - back-emf
created: 2026-04-14
---

## 3.5 Sensorless Algorithms

### Overview of Sensorless BLDC/PMSM Control

Sensorless control eliminates the need for mechanical position sensors (Hall sensors or encoders) by estimating rotor position from measured stator currents and voltages. This reduces cost, improves reliability (fewer sensor failures), and enables operation in harsh environments. However, sensorless algorithms are more computationally complex and require careful design, especially during low-speed operation.

### Back-EMF Zero-Crossing Detection

The simplest sensorless method detects when the back-EMF of the unexcited phase crosses zero. This event indicates a specific rotor position.

#### Theory:

For a BLDC motor in six-step control, at any given moment, two phases are energized and one is floating. The floating (neutral) phase develops a back-EMF that depends on the rotor position.

**Back-EMF and Rotor Position Relationship:**

For phase C (assumed floating) when phases A and B are energized:

$$v_C = e_C + L_C \frac{di_C}{dt} + R_C i_C$$

Since the phase is floating ($i_C = 0$):

$$v_C = e_C$$

The back-EMF is proportional to the rate of change of flux linkage:

$$e_C = -\frac{d\lambda_C}{dt} = -k_e \omega_m \cos(\theta - \theta_C)$$

where $\theta_C = 120°$ for phase C.

The back-EMF crosses zero when:

$$\cos(\theta - 120°) = 0$$

$$\theta = 120° + 90° = 210° \text{ (or other multiples)}$$

**Zero-Crossing Detection Logic:**

1. Measure the neutral point voltage: $V_{neutral} = \frac{V_A + V_B + V_C}{3}$
2. Calculate the floating phase voltage relative to neutral: $v_{C,neutral} = V_C - V_{neutral}$
3. Detect the zero crossing: when $v_{C,neutral}$ changes sign
4. Estimate rotor position based on the step boundaries and zero-crossing timing

#### Implementation Issues:

**Noise Sensitivity:**
- Electromagnetic noise, PWM switching artifacts, and measurement noise cause false zero-crossing detections
- Solution: Low-pass filtering with careful cutoff frequency selection

**Low-Speed Operation:**
- At very low speeds, the back-EMF amplitude becomes small compared to noise
- The zero-crossing signal becomes unreliable
- Special startup procedures (open-loop ramp) are required

**Delayed Detection:**
- The zero crossing is not instantaneous; the transition takes several milliseconds
- Practical commutation timing is advanced ahead of the zero-crossing (typically 30° electrical)

**Worked Example - Back-EMF Zero-Crossing Detection:**

Consider a 2-pole (P=2) PMSM with $k_e = 0.1$ V·s/rad, controlled at 1000 RPM mechanical speed:

$$\omega_m = 1000 \frac{2\pi}{60} = 104.7 \text{ rad/s}$$

$$\omega_e = (P/2) \omega_m = 1 \times 104.7 = 104.7 \text{ rad/s}$$

$$f_e = \frac{\omega_e}{2\pi} = 16.67 \text{ Hz}$$

The back-EMF amplitude is:
$$E_{peak} = k_e \omega_m = 0.1 \times 104.7 = 10.47 \text{ V}$$

The back-EMF of phase C when phases A and B are energized:
$$e_C(t) = 10.47 \sin(\omega_e t - 120°)$$

The zero-crossing occurs when $\sin(\omega_e t - 120°) = 0$:
$$\omega_e t - 120° = 0°, 180°, 360°, \ldots$$

$$t_{ZC} = \frac{120° + n \times 180°}{\omega_e} = \frac{(2n+1) \times 120°}{360° \times f_e}$$

For the first zero-crossing after the commutation:
$$t_{ZC} = \frac{120°}{360° \times 16.67} = 0.02 \text{ s} = 20 \text{ ms}$$

The commutation is typically triggered 30° before this zero-crossing in the next phase, allowing for signal processing delays.

---

### Sliding Mode Observer (SMO)

The Sliding Mode Observer is an advanced state estimator that reconstructs the rotor position and speed from measured stator currents and voltages without using mechanical sensors. The key principle is to drive the estimation error to zero using a switching control law.

#### SMO Theory and Sliding Surface:

The stator voltage equation for one axis in the α-β frame is:

$$v_\alpha = R i_\alpha + L \frac{di_\alpha}{dt} + e_\alpha$$

where:
- $v_\alpha$ = applied stator voltage (α-component)
- $i_\alpha$ = stator current (α-component)
- $e_\alpha$ = back-EMF (α-component)
- $R$ = stator resistance
- $L$ = stator inductance

Rearranging:
$$\frac{di_\alpha}{dt} = \frac{1}{L}(v_\alpha - R i_\alpha - e_\alpha)$$

The back-EMF is related to rotor position:
$$e_\alpha = k_e \omega_e \sin(\theta_e)$$
$$e_\beta = k_e \omega_e \cos(\theta_e)$$

#### Observer Structure:

The SMO maintains two parallel models:
1. **Voltage model**: Uses measured voltage and estimated back-EMF
2. **Current model**: Uses the stator differential equations

The **voltage model (directly measured)**:
$$\frac{di_\alpha}{dt} = \frac{1}{L}(v_\alpha - R i_\alpha - \hat{e}_\alpha)$$

The **current model (estimated)**:
$$\frac{d\hat{i}_\alpha}{dt} = \frac{1}{L}(v_\alpha - R \hat{i}_\alpha - \hat{e}_\alpha) + \mathbf{z}_\alpha$$

where $\mathbf{z}_\alpha$ is a switching function (sliding mode injection):

$$\mathbf{z}_\alpha = -k \cdot \text{sign}(i_\alpha - \hat{i}_\alpha)$$

where:
- $k$ = observer gain (tuning parameter)
- $\text{sign}()$ = signum function: +1 if argument > 0, −1 if < 0

#### Error Dynamics:

The estimation error is defined as:
$$e_i = i_\alpha - \hat{i}_\alpha$$

The error differential equation:
$$\frac{de_i}{dt} = \frac{1}{L}((\hat{e}_\alpha - e_\alpha) + k \cdot \text{sign}(e_i))$$

**Sliding condition**: When the observer gain $k$ is sufficiently large, the error is driven to zero:
$$e_i = 0 \implies \dot{e}_i = 0$$

At the sliding surface ($e_i = 0$), the switching function maintains error at zero through the equivalent control:
$$\mathbf{z}_{\alpha,eq} = \frac{1}{k} \frac{d e_i}{dt}$$

This equivalent injection contains the back-EMF information.

#### Back-EMF Extraction via Low-Pass Filtering:

The high-frequency switching function $\mathbf{z}_\alpha$ contains the back-EMF modulated with discontinuous switching. A low-pass filter extracts the back-EMF:

$$\hat{e}_\alpha = \frac{\omega_c}{s + \omega_c} \mathbf{z}_\alpha$$

where $\omega_c$ is the filter cutoff frequency.

In discrete time (for microcontroller implementation):
$$\hat{e}_\alpha[k] = \alpha_{LPF} \mathbf{z}_\alpha[k] + (1 - \alpha_{LPF}) \hat{e}_\alpha[k-1]$$

where:
$$\alpha_{LPF} = \frac{2\omega_c T_s}{2 + \omega_c T_s}$$

and $T_s$ is the sampling period.

#### Rotor Position and Speed Estimation:

Once the back-EMF is estimated, the rotor position is calculated:

$$\theta_e = \arctan2(\hat{e}_\beta, \hat{e}_\alpha)$$

The magnitude of back-EMF gives the speed:
$$\hat{\omega}_e = \frac{\sqrt{\hat{e}_\alpha^2 + \hat{e}_\beta^2}}{k_e}$$

#### SMO Advantages and Disadvantages:

**Advantages:**
- Works across wide speed range (low to high)
- Robust to parameter variations
- Proven stability (sliding mode ensures convergence)
- Reasonable computational load

**Disadvantages:**
- Requires tuning of observer gain $k$
- Sensitivity to current measurement noise
- Chattering in the switching function (though mitigated by LPF)
- Still requires voltage measurement

#### Tuning Considerations:

The observer gain $k$ must be chosen carefully:
- **Too small**: Slow convergence, poor robustness
- **Too large**: Chattering, noise amplification

A practical choice:
$$k = 2 L i_{max}$$

where $i_{max}$ is the maximum expected phase current.

The low-pass filter cutoff should be well below the switching frequency but above the rotor frequency:
$$\omega_c = (10 \text{ to } 100) \times f_e$$

---

### Extended Kalman Filter (EKF) Estimation

The Extended Kalman Filter is a nonlinear state estimator that combines the motor model with current measurements to optimally estimate rotor position and speed. Unlike the SMO, which uses switching logic, the EKF uses probabilistic estimation with tunable noise covariances.

#### State-Space Model for PMSM:

The EKF operates on a discrete-time state-space model. Define the state vector:

$$\mathbf{x}[k] = \begin{bmatrix} i_\alpha[k] \\ i_\beta[k] \\ \omega_e[k] \\ \theta_e[k] \end{bmatrix}$$

**Continuous-time dynamics** (from motor equations):

$$\frac{di_\alpha}{dt} = \frac{1}{L}(v_\alpha - R i_\alpha - k_e \omega_e \sin\theta_e)$$

$$\frac{di_\beta}{dt} = \frac{1}{L}(v_\beta - R i_\beta + k_e \omega_e \cos\theta_e)$$

$$\frac{d\omega_e}{dt} = \frac{P}{2J} \left(\frac{3}{2}(P/2) \lambda_m i_q - T_{load}\right)$$

$$\frac{d\theta_e}{dt} = \omega_e$$

where:
- $J$ = motor inertia
- $T_{load}$ = load torque (often assumed zero or estimated)

The last equation is purely kinematic and linear.

**Measurement model**:

Only phase currents are measured (via ADC with Hall-effect transducers):
$$\mathbf{z}[k] = \begin{bmatrix} i_\alpha^{meas}[k] \\ i_\beta^{meas}[k] \end{bmatrix}$$

#### EKF Algorithm (Discrete-Time):

**Step 1: Time Update (Prediction)**

Propagate the state estimate using the nonlinear model:

$$\hat{\mathbf{x}}^-[k] = \mathbf{f}(\hat{\mathbf{x}}^+[k-1], \mathbf{u}[k-1])$$

where $\mathbf{u} = [v_\alpha, v_\beta]^T$ is the control input (applied voltage).

For Euler integration with step size $T_s$:

$$\hat{i}_\alpha^-[k] = \hat{i}_\alpha^+[k-1] + T_s \cdot \frac{1}{L}(v_\alpha - R \hat{i}_\alpha^+[k-1] - k_e \hat{\omega}_e^+[k-1] \sin\hat{\theta}_e^+[k-1])$$

$$\hat{i}_\beta^-[k] = \hat{i}_\beta^+[k-1] + T_s \cdot \frac{1}{L}(v_\beta - R \hat{i}_\beta^+[k-1] + k_e \hat{\omega}_e^+[k-1] \cos\hat{\theta}_e^+[k-1])$$

$$\hat{\omega}_e^-[k] = \hat{\omega}_e^+[k-1]$$ (assume constant speed in short time interval)

$$\hat{\theta}_e^-[k] = \hat{\theta}_e^+[k-1] + T_s \hat{\omega}_e^+[k-1]$$

**Compute Jacobian of nonlinear model** (required for covariance update):

$$\mathbf{F}[k] = \frac{\partial \mathbf{f}}{\partial \mathbf{x}} \bigg|_{\hat{\mathbf{x}}^+[k-1]}$$

The nonlinear function $\mathbf{f}$ involves the back-EMF terms $\sin\theta_e$ and $\cos\theta_e$, so the Jacobian includes partial derivatives of these:

$$F_{1,1} = 1 - T_s \frac{R}{L}$$
$$F_{1,3} = -T_s \frac{k_e}{L} \sin\hat{\theta}_e^+[k-1]$$
$$F_{1,4} = -T_s \frac{k_e \hat{\omega}_e^+[k-1]}{L} \cos\hat{\theta}_e^+[k-1]$$

(and similar for other rows)

**Update predicted error covariance**:

$$\mathbf{P}^-[k] = \mathbf{F}[k] \mathbf{P}^+[k-1] \mathbf{F}^T[k] + \mathbf{Q}$$

where $\mathbf{Q}$ is the **process noise covariance** matrix. It represents uncertainty in the model dynamics (unknown disturbances, load torque, parameter variations):

$$\mathbf{Q} = \begin{bmatrix} q_i & 0 & 0 & 0 \\ 0 & q_i & 0 & 0 \\ 0 & 0 & q_\omega & 0 \\ 0 & 0 & 0 & q_\theta \end{bmatrix}$$

Typical values: $q_i \approx 0.1$, $q_\omega \approx 0.01$, $q_\theta \approx 0$ (angle is kinematically derived).

**Step 2: Measurement Update (Correction)**

Compute the measurement residual (innovation):

$$\boldsymbol{\nu}[k] = \mathbf{z}[k] - \mathbf{h}(\hat{\mathbf{x}}^-[k])$$

where the observation function is simply:
$$\mathbf{h}(\mathbf{x}) = \begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}$$

$$\boldsymbol{\nu}[k] = \begin{bmatrix} i_\alpha^{meas}[k] - \hat{i}_\alpha^-[k] \\ i_\beta^{meas}[k] - \hat{i}_\beta^-[k] \end{bmatrix}$$

**Compute Jacobian of observation model**:

$$\mathbf{H}[k] = \frac{\partial \mathbf{h}}{\partial \mathbf{x}} = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \end{bmatrix}$$

(Linear in this case)

**Compute Kalman gain**:

$$\mathbf{K}[k] = \mathbf{P}^-[k] \mathbf{H}^T[k] (\mathbf{H}[k] \mathbf{P}^-[k] \mathbf{H}^T[k] + \mathbf{R})^{-1}$$

where $\mathbf{R}$ is the **measurement noise covariance**:

$$\mathbf{R} = \begin{bmatrix} r_i & 0 \\ 0 & r_i \end{bmatrix}$$

The measurement noise variance $r_i$ represents ADC quantization error and current transducer noise. For a 12-bit ADC with ±16 A range:
- Resolution: $16 \times 2 / 2^{12} = 0.0078$ A
- Variance (assuming uniform quantization): $r_i = (0.0078 / \sqrt{12})^2 \approx 5 \times 10^{-6}$

**Update state estimate**:

$$\hat{\mathbf{x}}^+[k] = \hat{\mathbf{x}}^-[k] + \mathbf{K}[k] \boldsymbol{\nu}[k]$$

**Update error covariance**:

$$\mathbf{P}^+[k] = (\mathbf{I} - \mathbf{K}[k] \mathbf{H}[k]) \mathbf{P}^-[k]$$

#### EKF Advantages and Disadvantages:

**Advantages:**
- Theoretically optimal for linear systems; near-optimal for nonlinear
- Handles measurement and model uncertainties explicitly
- Robust to noise through probabilistic framework
- Wide speed range operation

**Disadvantages:**
- Requires knowledge of motor parameters ($k_e, L, R, J$)
- Computationally expensive (matrix operations, Jacobian calculation)
- Tuning four parameters ($q_i, q_\omega, q_\theta, r_i$) can be difficult
- Convergence issues if initial state estimate is far from true state

#### Practical EKF Implementation Example:

For a microcontroller with limited floating-point performance, a simplified EKF can be used where some states are decoupled:

1. **Current estimation** (using full EKF on currents)
2. **Speed estimation** (using low-pass filter on back-EMF magnitude)
3. **Position estimation** (kinematic integration of speed)

This reduces the state vector and matrix operations.

---

### Model Reference Adaptive System (MRAS)

The MRAS is an adaptive control system that compares a reference model output with a real model output and adjusts adaptation parameters to minimize the error. For sensorless BLDC/PMSM control, MRAS estimates rotor speed and position by comparing the measured back-EMF with an estimated back-EMF.

#### MRAS Principle:

The system consists of two models running in parallel:

1. **Reference Model**: Uses directly measured quantities (voltages, currents) to predict an output that does not depend on unknown parameters
2. **Adaptive Model**: Uses the motor model with estimated parameters; adjusts them until its output matches the reference model

For PMSM rotor position estimation:

**Reference Model** (voltage equation for back-EMF):
$$v_\alpha - R i_\alpha - L \frac{di_\alpha}{dt} = e_\alpha^{ref}$$

The right side is the back-EMF calculated directly from the motor voltage equation using measured quantities. All terms on the left are measurable, so:

$$e_\alpha^{ref} = v_\alpha - R i_\alpha - L \frac{di_\alpha}{dt}$$

**Adaptive Model** (parametric model with estimated speed):

Assuming back-EMF has known form:
$$e_\alpha^{adapt} = k_e \hat{\omega}_e \sin(\hat{\theta}_e)$$

where $\hat{\omega}_e$ is the estimated electrical speed.

#### Adaptation Mechanism Using Popov's Criterion:

The error between reference and adaptive model outputs is:

$$\epsilon = e_\alpha^{ref} - e_\alpha^{adapt}$$

$$\epsilon = (v_\alpha - R i_\alpha - L \frac{di_\alpha}{dt}) - k_e \hat{\omega}_e \sin(\hat{\theta}_e)$$

The adaptation law is designed to minimize this error using **Lyapunov stability theory**. Popov's criterion provides a systematic way to derive adaptation laws with stability guarantees.

The adaptation law for speed is:

$$\frac{d\hat{\omega}_e}{dt} = k_p \sin(\hat{\theta}_e) \epsilon + k_i \int \sin(\hat{\theta}_e) \epsilon \, dt$$

where:
- $k_p$ = proportional adaptation gain
- $k_i$ = integral adaptation gain
- The term $\sin(\hat{\theta}_e) \epsilon$ is the error weighted by the sensitivity of back-EMF to speed

The rotor position is updated kinematically:

$$\frac{d\hat{\theta}_e}{dt} = \hat{\omega}_e$$

#### Lyapunov Stability Analysis:

Define a Lyapunov function:

$$V = \frac{1}{2} \epsilon^2 + \frac{1}{2k_e} \tilde{\omega}_e^2$$

where $\tilde{\omega}_e = \omega_e - \hat{\omega}_e$ is the speed estimation error.

Taking the time derivative:

$$\dot{V} = \epsilon \dot{\epsilon} + \frac{1}{k_e} \tilde{\omega}_e \dot{\tilde{\omega}}_e$$

Under the proposed adaptation law, this can be shown to be negative semi-definite:

$$\dot{V} \leq -\lambda \epsilon^2$$

where $\lambda > 0$. This guarantees convergence of the error to zero (asymptotic stability).

#### MRAS Advantages and Disadvantages:

**Advantages:**
- Simple structure, easy to understand and implement
- Low computational cost (no matrix operations)
- Works across speed range from near-zero to rated
- Naturally handles parameter uncertainties through adaptation

**Disadvantages:**
- Requires accurate stator resistance $R$ (affects back-EMF calculation)
- Temperature variations change $R$, causing estimation errors
- Can be sensitive to current measurement offsets
- Slower convergence than EKF in transient conditions

#### Practical MRAS Tuning:

Gains are typically set proportional to motor time constant:

$$\tau_L = \frac{L}{R}$$

$$k_p = 10 \text{ to } 50$$
$$k_i = 0.1 \text{ to } 1.0$$

Higher gains lead to faster adaptation but can cause instability. The integral term must be included to achieve zero steady-state error in the presence of parameter mismatches.

---

## See Also

- [[Field-Oriented Control (FOC)]]
- [[Clarke Transform]]
- [[Park Transform]]
- [[Six-Step Commutation]]
- [[Real-Time Signal Processing]]

