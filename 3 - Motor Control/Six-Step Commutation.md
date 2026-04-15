---
title: "Six-Step Commutation"
aliases:
  - "Trapezoidal Control"
tags:
  - motor-control
  - six-step
  - bldc
  - commutation
  - hall-sensor
created: 2026-04-14
---

## 3.4 Six-Step Commutation (Trapezoidal BLDC Control)

### Hall Sensor-Based Commutation Table

Six-step commutation is a simplified control strategy for BLDC motors that switches between six distinct current patterns based on the rotor position detected by Hall sensors. Unlike FOC, which uses continuous sinusoidal control, six-step commutation uses rectangular (square-wave) current patterns.

#### Hall Sensor Principles:

Most BLDC motors include three Hall-effect sensors positioned 120° apart, with one sensor at the pole boundary. As the rotor rotates, the permanent magnets trigger these sensors, creating a 6-step sequence per electrical rotation:

**Hall Sensor Sequence:**

| Hall A | Hall B | Hall C | Step | Sector |
|--------|--------|--------|------|--------|
| 1      | 0      | 0      | 1    | 0°-60° |
| 1      | 1      | 0      | 2    | 60°-120° |
| 0      | 1      | 0      | 3    | 120°-180° |
| 0      | 1      | 1      | 4    | 180°-240° |
| 0      | 0      | 1      | 5    | 240°-300° |
| 1      | 0      | 1      | 6    | 300°-360° |

#### Commutation Patterns and Phase Excitation:

For each Hall state, we energize two phases with opposite polarity and leave the third phase floating (or at neutral). This creates the rotating magnetic field.

**Six-Step Commutation Table (Power Stage Control):**

| Step | Phase A | Phase B | Phase C | Pole Pair Position |
|------|---------|---------|---------|-------------------|
| 1    | +       | -       | Float   | 0°                |
| 2    | +       | Float   | -       | 60°               |
| 3    | Float   | +       | -       | 120°              |
| 4    | -       | +       | Float   | 180°              |
| 5    | -       | Float   | +       | 240°              |
| 6    | Float   | -       | +       | 300°              |

**Interpretation:**
- "+" means the phase is driven to positive voltage (V_bus or PWM high)
- "-" means the phase is driven to ground (0V)
- "Float" means the phase is disconnected or Hi-Z

The actual phase voltages appear as:
- Phases with + and - form a series path through the inductor/back-EMF
- The floating phase develops a back-EMF voltage relative to ground
- The phase-to-neutral voltage is proportional to back-EMF

#### Mathematical Description of Back-EMF Alignment:

In step 1 (Hall: 100), phases A and B are energized: A→+ and B→−.

The current flows from V_bus through A-windings to B-windings to ground. This creates a magnetic field in the stator rotated approximately 30° from the A-axis (halfway between A and B).

The back-EMF induced in phase C is maximum at this moment because C is perpendicular to the stator flux, ensuring maximum torque from the interaction between Phase C back-EMF and Phase C current.

### Back-EMF Trapezoidal Waveform Analysis

The back-EMF in a BLDC motor has a trapezoidal shape (unlike the sinusoidal back-EMF of PMSMs). This results from the rectangular magnet layout and concentrated windings.

**Back-EMF Equation per Phase (Trapezoidal):**

$$e_{phase}(t) = \begin{cases}
E_{peak} & 0 \leq t_{cycle} < T/3 \\
0 & T/3 \leq t_{cycle} < 2T/3 \\
-E_{peak} & 2T/3 \leq t_{cycle} < T
\end{cases}$$

where:
- $T = 1/f_e$ is one electrical period
- $f_e = (P/2) f_m$ is the electrical frequency
- $E_{peak} = k_e \omega_m$
- $k_e$ is the back-EMF constant

**RMS Value of Trapezoidal Back-EMF:**

The RMS value is calculated over one period:

$$E_{RMS} = \sqrt{\frac{1}{T} \int_0^T e^2(t) dt}$$

For trapezoidal waveform with flat-top duration 2T/3:

$$E_{RMS} = \sqrt{\frac{1}{T} \int_0^{T/3} E_{peak}^2 dt + \int_{T/3}^{2T/3} 0 \, dt + \int_{2T/3}^T E_{peak}^2 dt}$$

$$= \sqrt{\frac{1}{T} \left(\frac{T}{3} E_{peak}^2 + \frac{T}{3} E_{peak}^2\right)} = \sqrt{\frac{2}{3}} E_{peak}$$

$$E_{RMS} = \frac{E_{peak}}{\sqrt{1.5}} \approx 0.816 \cdot E_{peak}$$

**Average Back-EMF:**

Over a full cycle:
$$E_{AVG} = \frac{1}{T} \int_0^T |e(t)| dt = \frac{1}{T} \left(\frac{T}{3} E_{peak} + \frac{T}{3} E_{peak}\right) = \frac{2}{3} E_{peak}$$

### Commutation Timing and Current Waveform

During six-step operation, the current through the motor follows a rectangular pattern:

**Phase Current in Six-Step Mode:**

$$i_{phase}(t) = \begin{cases}
I_{cmd} & \text{when phase is energized} \\
i_{freewheel} & \text{when phase is floating/freewheeling}
\end{cases}$$

where:
- $I_{cmd}$ is the commanded current level (proportional to torque)
- $i_{freewheel}$ is the natural decay of phase current due to inductance and back-EMF

**Current Control in Six-Step:**

For simplicity, a hysteresis current control is often used:

1. When phase is switched on, current rises according to: $\frac{di}{dt} = \frac{V_{cmd} - e_{phase}}{L}$
2. When current exceeds the upper threshold $I_{cmd} + \frac{\Delta I}{2}$, PWM is applied
3. When current falls below $I_{cmd} - \frac{\Delta I}{2}$, PWM is removed
4. During freewheeling, current decays due to resistance

### Torque Ripple Analysis and Comparison with FOC

**Torque Equation in Six-Step Control:**

The instantaneous torque is produced by the interaction of the energized phase currents with the back-EMF:

$$T(t) = \frac{e_a i_a + e_b i_b + e_c i_c}{\omega_e}$$

During step 1, only phases A and B are energized: $i_c = 0$

$$T = \frac{e_a i_a + e_b i_b}{\omega_e}$$

At the beginning of step 1 (0° position):
- Phase A back-EMF: $e_a = E_{peak}$ (maximum)
- Phase B back-EMF: $e_b = -E_{peak}$ (at the transition region, approximately)
- Phase C back-EMF: $e_c = 0$ (90° away from maximum)

The torque has a component proportional to the current and back-EMF of phases A and B. As the rotor rotates through the 60° step, both the back-EMF distribution and current effectiveness change.

**Torque Ripple Magnitude:**

For six-step control with rectangular current injection:

$$T_{peak} - T_{min} = T_{avg} \times k_{ripple}$$

where the ripple factor is:
$$k_{ripple} = \frac{E_{peak}(i_A - i_B)}{\sqrt{2} E_{RMS} I_{RMS}} \approx 0.21 \text{ to } 0.30 \text{ (typical)}$$

This represents approximately **21-30% torque ripple** in conventional six-step BLDC control.

**Torque Ripple Sources:**

1. **Back-EMF distribution**: The trapezoidal back-EMF creates unequal torque production across different rotor positions
2. **Phase commutation**: At boundaries between steps, one phase switches on while another switches off, causing transients
3. **Finite switching transitions**: Real motors experience current transients during commutation

**FOC vs Six-Step Torque Comparison:**

| Parameter | Six-Step | FOC |
|-----------|----------|-----|
| Back-EMF Type | Trapezoidal | Sinusoidal |
| Current Waveform | Rectangular | Sinusoidal |
| Torque Ripple | 20-30% | <2% |
| Control Complexity | Low | High |
| Speed Range | Limited (≈4:1) | Wide (≈10:1) |
| Efficiency | Good (90-94%) | Excellent (94-97%) |
| Computational Load | Low (simple lookups) | High (real-time FOC) |
| Sensor Requirements | Hall sensors | Optional with sensorless |
| Commutation Smoothness | Discrete steps | Continuous |

#### Torque Ripple Mathematical Analysis:

For FOC with sinusoidal current and back-EMF:

$$T_{FOC}(t) = \frac{3}{2}(P/2) \lambda_m I_{peak} \cos(\omega t) \sin(\omega t) = \frac{3}{4}(P/2) \lambda_m I_{peak} \sin(2\omega t)$$

Wait, let me recalculate. With proper FOC alignment:

$$e_a(t) = E_{peak} \sin(\omega t)$$
$$i_a(t) = I_{peak} \sin(\omega t)$$ 

The instantaneous power is:
$$P = E_{peak} I_{peak} \sin^2(\omega t) + E_{peak} I_{peak} \sin(\omega t - 120°)\sin(\omega t - 120°) + \ldots$$

For balanced three-phase with proper phase alignment:
$$T_{FOC} = \frac{3}{2}(P/2) \lambda_m I_{peak} = \text{constant}$$

There is **no ripple** in the average torque—only high-frequency switching noise from PWM.

For six-step with rectangular current and trapezoidal back-EMF:

During step 1 (0°-60°), phases A and B carry current $I_{cmd}$ and $-I_{cmd}$ respectively. The torque contribution is:

$$T = k_e I_{cmd} (e_a - e_b)$$

As the rotor rotates from 0° to 60°:
- At 0°: $e_a = E_{peak}$, $e_b$ transitioning from 0 to negative
- At 30°: $e_a = E_{peak}$, $e_b = -E_{peak}$ (approximately)
- At 60°: $e_a$ transitioning, $e_b = -E_{peak}$

The torque rises to a peak at around 30° within the step, then gradually decreases as we approach the next commutation step.

Across six steps per rotation, we see six torque pulses with dips between them, resulting in the characteristic 20-30% ripple.

---

## See Also

- [[Field-Oriented Control (FOC)]]
- [[H-Bridge Design]]
- [[Sensorless Algorithms]]

