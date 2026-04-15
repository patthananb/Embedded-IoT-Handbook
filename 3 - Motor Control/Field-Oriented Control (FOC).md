---
title: "Field-Oriented Control (FOC)"
aliases:
  - "FOC"
tags:
  - motor-control
  - foc
  - pmsm
  - bldc
  - torque
created: 2026-04-14
---

## 3.1 Field-Oriented Control (FOC)

### Fundamental Principle: Decoupling Torque and Flux

Field-Oriented Control (FOC) is an advanced motor control technique that enables independent control of the magnetic flux and torque components of a motor. The fundamental insight of FOC is that by transforming motor currents from a stationary three-phase reference frame into a rotating frame aligned with the rotor flux, we can separately control the flux-producing component (d-axis) and torque-producing component (q-axis), similar to controlling a DC motor.

In a traditional three-phase induction or permanent magnet synchronous motor (PMSM), the current vector **i** = [i_a, i_b, i_c]ᵀ exists in a fixed stationary frame. The instantaneous torque and flux depend on the relative orientation between the current vector and the rotor magnetic field. FOC solves this problem by continuously rotating the control reference frame to align with the rotor flux position θ, allowing us to achieve:

1. **Direct control of flux**: Through the d-axis current component i_d
2. **Direct control of torque**: Through the q-axis current component i_q
3. **Optimal efficiency**: Maintaining the relationship that maximizes torque per ampere for a given flux

This is analogous to a separately-excited DC motor, where armature current directly produces torque proportional to the magnetic field, and field current independently controls the flux.

### BLDC vs PMSM Motor Models

**Brushless DC (BLDC) Motors** and **Permanent Magnet Synchronous Motors (PMSM)** are often used interchangeably in industrial applications, but they have subtle differences in their control strategies and mathematical models.

#### BLDC Motor Characteristics:
- Trapezoidal back-EMF waveform (not sinusoidal)
- Hall sensors or sensorless commutation to detect rotor position
- Typically controlled with 6-step (square wave) commutation
- Can be operated with FOC, but traditionally uses simpler hysteresis or PI control
- Common in applications: drones, electric vehicles, industrial fans

#### PMSM Motor Characteristics:
- Sinusoidal back-EMF waveform
- Requires accurate rotor position information for optimal FOC
- Naturally suited for sinusoidal current excitation
- Superior efficiency and smoother torque compared to BLDC
- Common in applications: precision servo drives, electric vehicle drivetrains

### Back-EMF Equations

The back-EMF (electromotive force) generated in the motor windings is the voltage induced by the rotating magnetic field. For a PMSM, the back-EMF of each phase is sinusoidal:

$$e_a(t) = E_{peak} \sin(\omega_e t + 0°)$$

$$e_b(t) = E_{peak} \sin(\omega_e t - 120°)$$

$$e_c(t) = E_{peak} \sin(\omega_e t - 240°)$$

where:
- $E_{peak}$ = peak back-EMF voltage (proportional to rotor flux and speed)
- $\omega_e$ = electrical angular velocity (rad/s)
- The 120° phase shifts represent the three-phase system

The peak back-EMF is related to motor parameters:

$$E_{peak} = k_e \omega_e = k_e (P/2) \omega_m$$

where:
- $k_e$ = back-EMF constant (V·s/rad)
- $\omega_m$ = mechanical angular velocity (rad/s)
- $P$ = number of poles (typically even: 2, 4, 6, 8)
- $(P/2)$ = pole pairs = conversion factor from mechanical to electrical speed

For a BLDC motor with trapezoidal back-EMF:

$$e_{BLDC}(t) = \begin{cases} E_{peak} & 0 < t < T/3 \\ 0 & T/3 < t < 2T/3 \\ -E_{peak} & 2T/3 < t < T \end{cases}$$

where $T$ is the commutation period. The trapezoidal shape results from the rectangular magnet and winding distribution.

### Torque Equation Derivation

The instantaneous torque produced by a motor is fundamentally related to the interaction between the stator current and the rotor magnetic flux. Starting from first principles:

#### Energy-Based Derivation:

The electromagnetic power delivered to the motor is:

$$P_{em} = e_a i_a + e_b i_b + e_c i_c$$

This power is converted into mechanical power at the shaft and resistive losses:

$$P_{em} = T \omega_m + P_{loss}$$

For steady-state analysis of a PMSM with sinusoidal currents and back-EMF, the instantaneous torque is:

$$T(t) = e_a(t) i_a(t) + e_b(t) i_b(t) + e_c(t) i_c(t) / \omega_e$$

When FOC is properly implemented with sinusoidal current injection:

$$i_a(t) = I_{peak} \sin(\omega_e t)$$
$$i_b(t) = I_{peak} \sin(\omega_e t - 120°)$$
$$i_c(t) = I_{peak} \sin(\omega_e t - 240°)$$

The instantaneous torque becomes constant (no ripple):

$$T = e_a i_a + e_b i_b + e_c i_c / \omega_e = (3/2) k_e I_{peak}$$

#### d-q Frame Derivation:

In the rotor-synchronous (d-q) frame, the PMSM voltage equations are:

$$v_d = R i_d + L_d \frac{di_d}{dt} - \omega_e L_q i_q$$

$$v_q = R i_q + L_q \frac{di_q}{dt} + \omega_e L_d i_d + \omega_e \lambda_m$$

where:
- $R$ = stator resistance
- $L_d, L_q$ = d-axis and q-axis inductances (for PMSM: $L_d = L_q = L$)
- $\lambda_m$ = permanent magnet flux linkage (Wb)
- $\omega_e$ = electrical angular velocity

The electromagnetic torque equation is derived from the energy principle. The power input to the motor in the d-q frame is:

$$P = v_d i_d + v_q i_q$$

The electromagnetic power (excluding resistive losses) produces torque:

$$P_{em} = T \omega_m = T (P/2) \omega_e$$

For a surface-mounted PMSM (where $L_d = L_q$), the torque is:

$$T = \frac{3}{2} \frac{P}{2} (\lambda_m i_q + (L_d - L_q) i_d i_q)$$

For a surface-mounted PMSM with $L_d = L_q$, this simplifies to:

$$\boxed{T = \frac{3}{2} \frac{P}{2} \lambda_m i_q}$$

This is the fundamental FOC torque equation. Key observations:

1. **Torque is proportional to q-axis current only**: The term $(L_d - L_q) i_d i_q = 0$ for surface-mounted PMSMs
2. **Flux is controlled by d-axis current**: Setting $i_d = 0$ maximizes flux utilization
3. **Linear torque relationship**: Unlike brushed DC motors with commutation, FOC provides smooth, ripple-free torque
4. **Optimal control strategy**: To maximize torque per ampere, we set $i_d = 0$ and control torque entirely through $i_q$

#### For Interior Permanent Magnet Motors (IPM):

Interior magnets create saliency where $L_d \neq L_q$. The reluctance torque component becomes significant:

$$T = \frac{3}{2} \frac{P}{2} \left[\lambda_m i_q + (L_d - L_q) i_d i_q\right]$$

$$T = \frac{3}{2} \frac{P}{2} \left[\lambda_m i_q + L_{diff} i_d i_q\right]$$

where $L_{diff} = L_d - L_q > 0$ for IPM motors. The reluctance torque term enables weakening field control at high speeds.

---

## See Also

- [[Clarke Transform]]
- [[Park Transform]]
- [[PID Cascades]]
- [[Sensorless Algorithms]]
- [[H-Bridge Design]]
- [[Six-Step Commutation]]

