---
title: "Park Transform"
aliases:
  - "Park"
  - "d-q Transform"
tags:
  - motor-control
  - park-transform
  - d-q
  - coordinate-transform
created: 2026-04-14
---

## 3.3 Park Transform (d-q)

### Full Derivation: Rotation from Stationary to Rotor-Synchronous Frame

The Park transform (also called the dq transform) rotates the α-β stationary reference frame to a rotating reference frame synchronized with the rotor magnetic field. This is the crucial step that enables FOC: in the rotor frame, the torque-producing and flux-producing components of current remain constant (or slowly-varying) rather than sinusoidal, making them much easier to control with PI controllers.

#### Derivation from Complex Vector Notation:

In the stationary α-β frame, the current vector is represented as a complex exponential:
$$\vec{i}_{\alpha\beta}(t) = i_\alpha(t) + j i_\beta(t)$$

For a sinusoidal balanced three-phase system:
$$\vec{i}_{\alpha\beta}(t) = I_{peak} \sqrt{\frac{2}{3}} e^{j\omega_e t}$$

where $\omega_e = (P/2) \omega_m$ is the electrical angular velocity.

We want to transform to a reference frame rotating at the same speed as the rotor. This frame is defined by an angle $\theta_e$ (electrical rotor angle). The transformation is a rotation by angle $-\theta_e$:

$$\vec{i}_{dq}(t) = \vec{i}_{\alpha\beta}(t) e^{-j\theta_e(t)}$$

$$\vec{i}_{dq}(t) = I_{peak} \sqrt{\frac{2}{3}} e^{j(\omega_e t - \theta_e(t))}$$

For a motor operating at steady state, the rotor angle advances at the same rate as the current phasor:
$$\theta_e(t) = \omega_e t + \theta_0$$

Therefore:
$$\vec{i}_{dq} = I_{peak} \sqrt{\frac{2}{3}} e^{j\theta_0} = \text{constant}$$

The current becomes DC in the rotor frame, which is ideal for PI control.

#### Matrix Form of the Park Transform:

Separating the complex vector into real and imaginary parts (d and q components):

$$\vec{i}_{dq} = i_d + j i_q = (i_\alpha + j i_\beta) e^{-j\theta_e}$$

$$= (i_\alpha + j i_\beta)(\cos\theta_e - j\sin\theta_e)$$

$$= (i_\alpha \cos\theta_e + i_\beta \sin\theta_e) + j(i_\beta \cos\theta_e - i_\alpha \sin\theta_e)$$

Therefore:
$$i_d = i_\alpha \cos\theta_e + i_\beta \sin\theta_e$$
$$i_q = i_\beta \cos\theta_e - i_\alpha \sin\theta_e$$

In matrix form:

$$\boxed{\begin{bmatrix} i_d \\ i_q \end{bmatrix} = \begin{bmatrix} \cos\theta_e & \sin\theta_e \\ -\sin\theta_e & \cos\theta_e \end{bmatrix} \begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}}$$

This is a rotation matrix for counterclockwise rotation by angle $\theta_e$.

#### Alternative Derivation Using Spatial Vectors:

The d-axis is defined as the direction of the rotor flux linkage. For a PMSM, this is aligned with the permanent magnet poles. The q-axis is orthogonal to the d-axis, 90° ahead in the direction of rotation.

In the rotor frame:
- **d-axis (direct axis)**: Aligned with the magnetic field, controls flux
- **q-axis (quadrature axis)**: 90° ahead, produces torque

The current vector $\vec{i}_{rotor} = i_d + j i_q$ in the rotor frame can be decomposed as:
- Component along d-axis: $i_d$ (flux-controlling)
- Component along q-axis: $i_q$ (torque-producing)

### Physical Meaning of d-axis and q-axis

**d-axis (Direct Axis, Flux Axis):**
- Aligned with the rotor's permanent magnetic field (or rotor flux linkage)
- Current along this axis creates or modifies the magnetic field strength
- For control: Setting $i_d = 0$ (no d-axis current) maintains constant flux from the permanent magnets
- Setting $i_d < 0$ (negative d-axis current) reduces the effective flux (flux weakening)
- At low speeds: Usually maintained at 0 for maximum torque per ampere ratio
- At high speeds: Reduced to negative values to maintain voltage within inverter limits

**q-axis (Quadrature Axis, Torque Axis):**
- Perpendicular to the d-axis, 90° ahead in direction of rotation
- Current along this axis directly produces electromagnetic torque
- Relationship: $T = \frac{3}{2}(P/2) \lambda_m i_q$ (for surface-mounted PMSM)
- This is the main control variable for torque regulation
- Can be independently controlled from flux via d-axis current

#### Why This Decoupling is Powerful:

In the three-phase frame, the torque equation is:
$$T = e_a i_a + e_b i_b + e_c i_c / \omega_e$$

where all six variables (three voltages, three currents) are sinusoidal and time-varying. Controlling this system requires either:
1. Complex sine-wave generation with precise phase relationships
2. Closed-loop feedback with sophisticated algorithms

In the d-q frame, the same system becomes:
$$T = \frac{3}{2}(P/2) \lambda_m i_q$$

Now torque depends only on a single constant (or slowly-varying) current component. Standard PI controllers can regulate this easily, leading to:
- Faster torque response
- Better stability margins
- Simpler implementation
- Lower computational requirements

### Inverse Park Transform

To apply the d-q axis currents back to the three-phase motor, we need the inverse transformation:

$$\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \begin{bmatrix} \cos\theta_e & -\sin\theta_e \\ \sin\theta_e & \cos\theta_e \end{bmatrix} \begin{bmatrix} i_d \\ i_q \end{bmatrix}$$

$$\boxed{i_\alpha = i_d \cos\theta_e - i_q \sin\theta_e}$$
$$\boxed{i_\beta = i_d \sin\theta_e + i_q \cos\theta_e}$$

Note that the inverse matrix is the transpose of the forward matrix: $R^{-1}(\theta) = R^T(\theta)$. This property holds for all rotation matrices (they are orthogonal matrices).

Then, the inverse Clarke transform converts from α-β back to three-phase:

For the power-invariant Clarke transform:
$$\begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix} = \sqrt{\frac{2}{3}} \begin{bmatrix} 1 & 0 \\ -\frac{1}{2} & \frac{\sqrt{3}}{2} \\ -\frac{1}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix} \begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix}$$

#### Complete FOC Transformation Pipeline:

The full forward path from three-phase currents to d-q currents:

$$\vec{i}_{3\phi} = [i_a, i_b, i_c]^T \xrightarrow{\text{Clarke}} \vec{i}_{\alpha\beta} = [i_\alpha, i_\beta]^T \xrightarrow{\text{Park}(\theta_e)} \vec{i}_{dq} = [i_d, i_q]^T$$

The full reverse path from d-q reference currents to three-phase PWM signals:

$$\vec{i}^*_{dq} = [i^*_d, i^*_q]^T \xrightarrow{\text{Park}^{-1}(\theta_e)} \vec{i}^*_{\alpha\beta} = [i^*_\alpha, i^*_\beta]^T \xrightarrow{\text{Clarke}^{-1}} \vec{i}^*_{3\phi} = [i^*_a, i^*_b, i^*_c]^T \xrightarrow{\text{PWM}} \text{Gate Signals}$$

---

## See Also

- [[Clarke Transform]]
- [[Field-Oriented Control (FOC)]]
- [[PID Cascades]]
- [[Sensorless Algorithms]]

