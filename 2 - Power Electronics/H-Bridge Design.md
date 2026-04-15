---
title: "H-Bridge Design"
aliases:
  - "H-Bridge"
tags:
  - power-electronics
  - h-bridge
  - motor-drive
  - pwm
created: 2026-04-14
---

## 2.2 H-Bridge Design

### 2.2.1 Full H-Bridge Topology and Switching States

The H-bridge is a fundamental topology in power electronics, enabling bidirectional current flow and energy transfer. It consists of four switching elements arranged in a bridge configuration:

```
        S1          S2
        |           |
    +---+-----o-----+---+
    |   |     |     |   |
   Vin  |     |     |   | Vout
    |   |     |     |   |
    +---+-----o-----+---+
        |           |
        S4          S3
```

Where S1, S2, S3, S4 are the four switching elements (MOSFETs or IGBTs).

**Switching States Table:**

The H-bridge has 16 possible switching states, but only 8 are useful for linear motor control and energy conversion:

| S1 | S2 | S3 | S4 | Vout | Current Direction | Mode |
|----|----|----|----|------|-------------------|------|
| 1  | 0  | 0  | 1  | +V   | Forward           | Motoring |
| 0  | 1  | 1  | 0  | -V   | Reverse           | Motoring |
| 1  | 1  | 0  | 0  | 0    | Freewheeling      | Hold (High-side) |
| 0  | 0  | 1  | 1  | 0    | Freewheeling      | Hold (Low-side) |
| 1  | 0  | 1  | 0  | Undefined | Short circuit  | Prohibited |
| 0  | 1  | 0  | 1  | Undefined | Short circuit  | Prohibited |

The complementary pair (1,1,0,0) and (0,0,1,1) represent freewheeling states where the load is shorted through either the high-side or low-side switches, allowing current to recirculate through the load inductance.

**Dead Time Insertion:**

Since switching is not instantaneous, dead time must be inserted to prevent shoot-through. The actual switch control signals are:

$$S_1(t) = PWM_1(t) \text{ AND NOT } (PWM_2(t) \text{ delayed by } t_{dead})$$
$$S_4(t) = PWM_1(t) \text{ AND NOT } (PWM_2(t) \text{ delayed by } t_{dead})$$

where PWM₁ and PWM₂ are the base PWM signals for the upper and lower switches.

### 2.2.2 PWM Schemes: Bipolar and Unipolar

**Bipolar PWM (Two-Level PWM):**

In bipolar PWM, the output voltage alternates between +V and -V. The output voltage is:

$$V_{out}(t) = \begin{cases} +V_{in} & \text{when } S_1, S_3 \text{ are ON} \\ -V_{in} & \text{when } S_2, S_4 \text{ are ON} \end{cases}$$

The average output voltage is:

$$V_{out,avg} = V_{in}(2D - 1)$$

where $D$ is the duty cycle (0 to 1) and the output swings from $-V_{in}$ to $+V_{in}$.

The RMS output voltage is:

$$V_{out,rms} = V_{in}\sqrt{D}$$

when referenced to the midpoint. The fundamental harmonic amplitude is proportional to the modulation index:

$$m = \frac{V_{ref}}{V_{tri}} = 2D - 1$$

**Unipolar PWM (Three-Level PWM):**

In unipolar PWM, the output voltage alternates between 0 and +V (or between -V and 0). One leg is held at a fixed state while the other is PWM modulated. For example:

$$V_{out}(t) = \begin{cases} +V_{in} & \text{when } S_1 \text{ is ON, } S_4 \text{ is OFF} \\ 0 & \text{when } S_1 \text{ is OFF, } S_4 \text{ is ON} \end{cases}$$

The average output voltage is:

$$V_{out,avg} = V_{in} \times D$$

ranging from 0 to $V_{in}$.

The key advantage of unipolar PWM is the doubled output voltage ripple frequency:

$$f_{ripple} = 2 \times f_{sw}$$

instead of $f_{sw}$ for bipolar modulation. This results in lower output ripple and reduced filter requirements.

**Complementary PWM:**

Complementary PWM uses inverted control signals:

$$S_1 = PWM(t)$$
$$S_4 = \bar{PWM}(t)$$
$$S_2 = \bar{PWM}(t)$$
$$S_3 = PWM(t)$$

where the bar denotes logical inversion. This ensures that the bridge always has a conducting path for current, preventing voltage spikes due to open-circuit conditions.

### 2.2.3 Current Flow Analysis and Load Impedance

**Inductive Load Analysis:**

For an inductive load (typical for motors), the output current is governed by:

$$L\frac{dI}{dt} + R \times I = V_{out}$$

During the on-state (e.g., S1 and S3 ON):

$$L\frac{dI}{dt} = V_{in} - I \times R$$

The current rises exponentially with time constant $\tau = L/R$:

$$I(t) = \frac{V_{in}}{R}\left(1 - e^{-t/\tau}\right)$$

During the freewheeling state (e.g., S1 and S4 ON):

$$L\frac{dI}{dt} = -I \times R$$

The current decays exponentially:

$$I(t) = I_0 e^{-t/\tau}$$

The output current ripple is:

$$\Delta I_L = \frac{V_{in} \times D}{L \times f_{sw}}$$

for the H-bridge operating in bipolar mode. This equation shows that current ripple is directly proportional to the input voltage and duty cycle, and inversely proportional to the inductance and switching frequency.

**Quadrant Operation:**

The H-bridge can operate in four quadrants defined by voltage and current polarity:

- **Quadrant 1**: Forward voltage, forward current (motoring forward)
- **Quadrant 2**: Forward voltage, reverse current (regenerative braking forward)
- **Quadrant 3**: Reverse voltage, reverse current (motoring reverse)
- **Quadrant 4**: Reverse voltage, forward current (regenerative braking reverse)

The switch states for each quadrant:

| Quadrant | Required Switch States | Application |
|----------|------------------------|-------------|
| I        | S1+S3 PWM, S4 Fixed    | Forward motoring |
| II       | S1+S3 PWM, S4 Fixed    | Forward regeneration |
| III      | S2+S4 PWM, S1 Fixed    | Reverse motoring |
| IV       | S2+S4 PWM, S1 Fixed    | Reverse regeneration |

### 2.2.4 Regenerative Braking Theory

Regenerative braking allows the motor to return energy to the power supply, improving overall system efficiency and reducing heat dissipation in braking resistors.

**Back EMF and Motor Dynamics:**

A motor-driven inductive load generates a back-EMF proportional to its speed:

$$V_{back} = K_e \times \omega$$

where:
- $K_e$ = EMF constant (V·s/rad)
- $\omega$ = angular velocity (rad/s)

The motor equation becomes:

$$V_{out} = I \times R + L\frac{dI}{dt} + K_e \times \omega$$

For regenerative braking, the motor is driven by mechanical load above its no-load speed, causing $V_{back}$ to exceed the applied voltage. The current reverses, and the motor acts as a generator.

**Power Recovery:**

The instantaneous power transferred to the power supply during regeneration is:

$$P_{regen} = V_{bus} \times I_{regen}$$

where $I_{regen}$ is the reverse current flowing through the freewheeling diodes of the H-bridge.

The total energy recovered during a braking event over time interval $[0, t_f]$ is:

$$E_{regen} = \int_0^{t_f} V_{bus}(t) \times I_{regen}(t) \, dt$$

For a simplified DC bus model with negligible voltage variation:

$$E_{regen} \approx V_{bus} \times Q_{charge}$$

where $Q_{charge} = \int I_{regen} \, dt$ is the total charge returned.

**Diode Requirements for Regeneration:**

The freewheeling diodes in the H-bridge must be rated for the reverse current:

$$I_{diode,max} \geq I_{regen,peak} = \frac{V_{back} - V_{bus}}{R_{load}}$$

The diode reverse recovery charge ($Q_{rr}$) must be carefully considered to minimize voltage spikes:

$$V_{spike} = \frac{Q_{rr} \times di/dt}{C_{parasitic}}$$

Fast recovery diodes (Schottky or ultrafast) with $Q_{rr} < 50$ nC are preferred for high-frequency applications.

---

## See Also

- [[MOSFET and Gate Drivers]]
- [[Field-Oriented Control (FOC)]]
- [[Six-Step Commutation]]
- [[Circuit Design Fundamentals]]

