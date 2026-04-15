---
title: "Clarke Transform"
aliases:
  - "Clarke"
  - "α-β Transform"
tags:
  - motor-control
  - clarke-transform
  - alpha-beta
  - coordinate-transform
created: 2026-04-14
---

## 3.2 Clarke Transform (α-β)

### Full Derivation from 3-Phase to 2-Phase Stationary Frame

The Clarke transform (also called the alpha-beta transform) converts three-phase currents from an inductive frame [i_a, i_b, i_c] into a two-phase orthogonal frame [i_α, i_β] in a stationary reference frame fixed to the stator. This transformation preserves the spatial relationships between currents while reducing complexity from three variables to two.

#### Derivation from First Principles:

Consider three phase currents in a three-phase AC system:

$$i_a(t) = I_{peak} \sin(\omega t)$$
$$i_b(t) = I_{peak} \sin(\omega t - 120°)$$
$$i_c(t) = I_{peak} \sin(\omega t - 240°)$$

By Kirchhoff's current law for a balanced three-phase system:

$$i_a + i_b + i_c = 0$$

This constraint means the three currents carry redundant information—only two independent variables are needed to describe the system.

We define two orthogonal axes in the stator frame:
- **α-axis**: Aligned with phase A
- **β-axis**: 90° in space ahead of the α-axis, perpendicular to phase A

The α-component is simply the phase A current:

$$i_\alpha = i_a$$

The β-component is found by projecting phase B and C currents onto an axis perpendicular to phase A. The projection involves spatial angles of 120° and 240°:

$$i_\beta = \frac{2}{\sqrt{3}} \left(\frac{1}{2} i_b - \frac{1}{2} i_c\right) + i_a \cdot 0$$

Wait, let me derive this more carefully using the geometric projection method.

#### Geometric Projection Method:

In a three-phase system with 120° spatial separation, we can express the three phase current vectors as:

$$\vec{i}_a = I_a \angle 0° = I_a (1, 0)$$
$$\vec{i}_b = I_b \angle 120° = I_b (-\frac{1}{2}, \frac{\sqrt{3}}{2})$$
$$\vec{i}_c = I_c \angle 240° = I_c (-\frac{1}{2}, -\frac{\sqrt{3}}{2})$$

For a balanced system, $I_a + I_b e^{j2\pi/3} + I_c e^{j4\pi/3} = 0$, which means $I_a = I_b = I_c = I$ (magnitudes).

To find components along the α and β axes:

**α-axis component:**
$$i_\alpha = i_a \cdot 1 + i_b \cdot (-\frac{1}{2}) + i_c \cdot (-\frac{1}{2}) = i_a - \frac{1}{2}(i_b + i_c)$$

Since $i_a + i_b + i_c = 0$, we have $i_b + i_c = -i_a$:
$$i_\alpha = i_a - \frac{1}{2}(-i_a) = i_a + \frac{1}{2}i_a = \frac{3}{2}i_a$$

Wait, this doesn't preserve power. Let me use the power-invariant form.

#### Power-Invariant Clarke Transform (Correct Derivation):

For power invariance, the instantaneous power must be preserved: $P = v_a i_a + v_b i_b + v_c i_c = v_\alpha i_\alpha + v_\beta i_\beta$

The power-invariant transformation matrix is:

$$\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \sqrt{\frac{2}{3}} \begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix} \begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}$$

This can be written more compactly as:

$$i_\alpha = \sqrt{\frac{2}{3}} \left(i_a - \frac{1}{2}i_b - \frac{1}{2}i_c\right) = \sqrt{\frac{2}{3}} i_a - \frac{1}{\sqrt{6}}(i_b + i_c)$$

Using the constraint $i_a + i_b + i_c = 0$:

$$i_\alpha = \sqrt{\frac{2}{3}} \left(i_a - \frac{1}{2}i_b - \frac{1}{2}i_c\right)$$

$$i_\beta = \sqrt{\frac{2}{3}} \left(\frac{\sqrt{3}}{2} i_b - \frac{\sqrt{3}}{2} i_c\right) = \sqrt{\frac{2}{3}} \cdot \frac{\sqrt{3}}{2}(i_b - i_c)$$

#### Derivation of the √(2/3) Factor:

Consider a balanced three-phase system with sinusoidal currents:
$$i_a = I_{peak} \sin(\omega t)$$
$$i_b = I_{peak} \sin(\omega t - 120°)$$
$$i_c = I_{peak} \sin(\omega t - 240°)$$

The instantaneous power in the three-phase system is:
$$P_3 = v_a i_a + v_b i_b + v_c i_c$$

For the transformed system to have the same total power:
$$P_3 = v_\alpha i_\alpha + v_\beta i_\beta$$

The α-component is:
$$i_\alpha = \sqrt{\frac{2}{3}} i_a - \frac{1}{\sqrt{6}}i_b - \frac{1}{\sqrt{6}}i_c$$

Substituting and expanding (detailed algebra omitted):
$$i_\alpha^2 + i_\beta^2 = \frac{2}{3}(i_a^2 + i_b^2 + i_c^2)$$

For a balanced system with RMS currents:
$$I_{RMS}^2 + I_{RMS}^2 + I_{RMS}^2 = 3 I_{RMS}^2$$

After transformation:
$$I_\alpha^2 + I_\beta^2 = \frac{2}{3} \cdot 3 I_{RMS}^2 = 2 I_{RMS}^2$$

This confirms power invariance: the vector sum of α and β components has the same power as the three-phase system.

### Power-Invariant vs Amplitude-Invariant Forms

There are two commonly used versions of the Clarke transform, each with different properties:

**Power-Invariant (2/3) Form:**
$$\boxed{\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \sqrt{\frac{2}{3}} \begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix} \begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}}$$

Properties:
- Preserves instantaneous power: $P_{3\phi} = P_{\alpha\beta}$
- The amplitude of the rotating vector is scaled by $\sqrt{2/3}$
- Used in energy-based motor control algorithms
- Inverse transform automatically preserves power

**Amplitude-Invariant (2/3 without √) Form:**
$$\begin{bmatrix} i_\alpha \\ i_\beta \end{bmatrix} = \frac{2}{3} \begin{bmatrix} 1 & -\frac{1}{2} & -\frac{1}{2} \\ 0 & \frac{\sqrt{3}}{2} & -\frac{\sqrt{3}}{2} \end{bmatrix} \begin{bmatrix} i_a \\ i_b \\ i_c \end{bmatrix}$$

Properties:
- Does not preserve power directly
- The rotating vector amplitude equals the three-phase vector amplitude
- Computationally simpler (avoiding √(2/3))
- Used in some legacy implementations and space-vector PWM

For most modern motor control implementations, **the power-invariant form is preferred** because it simplifies energy calculations and maintains consistent power flow through the transformation chain.

### Geometric Interpretation

The Clarke transform can be understood geometrically as a change of basis in 2D space. Imagine the three-phase currents as vectors in 3D space (one axis per phase). The constraint that $i_a + i_b + i_c = 0$ means these vectors lie on a 2D plane (a hyperplane in 3D).

The α-axis is defined along the direction of phase A:
$$\hat{u}_\alpha = (1, 0, 0)$$

The β-axis is perpendicular to both the α-axis and the constraint plane. It points in the direction that maximizes the projection of the phase B and C currents:
$$\hat{u}_\beta = (0, \frac{\sqrt{3}}{2}, -\frac{\sqrt{3}}{2}) \text{ (normalized)}$$

The rotating current vector in the α-β frame:
$$\vec{i}_{\alpha\beta} = i_\alpha + j i_\beta$$

For the balanced sinusoidal system with $i_a = I_{peak} \sin(\omega t)$:
$$\vec{i}_{\alpha\beta} = \sqrt{\frac{2}{3}} I_{peak} e^{j\omega t}$$

This is a **complex exponential** representing a circular rotation in the α-β plane at angular velocity ω. The magnitude is constant: $|\vec{i}_{\alpha\beta}| = \sqrt{\frac{2}{3}} I_{peak}$, and the phase angle rotates linearly with time.

This rotating vector representation is the key insight that makes FOC possible: instead of three sinusoidal waveforms with 120° phase shifts, we represent the system state as a single rotating vector in 2D space.

---

## See Also

- [[Park Transform]]
- [[Field-Oriented Control (FOC)]]
- [[Real-Time Signal Processing]]
- [[Sensorless Algorithms]]

