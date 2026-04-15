---
title: "Buck-Boost Converters and DC-DC Conversion"
aliases:
  - "DC-DC Converters"
tags:
  - power-electronics
  - buck
  - boost
  - dc-dc
  - smps
created: 2026-04-14
---

## 2.3 Buck/Boost Converters and DC-DC Conversion

### 2.3.1 Buck Converter (Step-Down)

The buck converter is the simplest and most efficient DC-DC converter for step-down applications. It consists of a single MOSFET and diode with energy storage in an inductor and output capacitor.

**Topology and Operation:**

The circuit consists of:
- Input voltage source $V_{in}$
- Main switching MOSFET (S)
- Freewheeling diode (D)
- Filter inductor (L)
- Output capacitor (C)
- Load resistance or current sink

**On-State (S Conducting):**

When the MOSFET is on, the diode is reverse-biased and the inductor is connected directly across the input:

$$V_L = V_{in} - V_{out}$$

The inductor current increases linearly:

$$\frac{dI_L}{dt} = \frac{V_{in} - V_{out}}{L}$$

The current at the end of the on-time ($t_{on} = D \times T_{sw}$) is:

$$I_{L,max} = I_{L,min} + \frac{(V_{in} - V_{out}) \times D}{L \times f_{sw}}$$

**Off-State (S Off, D Conducting):**

When the MOSFET turns off, the inductor current must continue, so the diode conducts and the inductor voltage reverses:

$$V_L = -V_{out}$$

The inductor current decreases linearly:

$$\frac{dI_L}{dt} = -\frac{V_{out}}{L}$$

The off-time is $(1-D) \times T_{sw}$, and the current change is:

$$\Delta I_L = I_{L,max} - I_{L,min} = \frac{V_{out} \times (1-D)}{L \times f_{sw}}$$

**Voltage Regulation:**

Setting the on-state and off-state inductor current changes equal (steady-state condition):

$$\frac{(V_{in} - V_{out}) \times D}{L \times f_{sw}} = \frac{V_{out} \times (1-D)}{L \times f_{sw}}$$

Simplifying:

$$(V_{in} - V_{out}) \times D = V_{out} \times (1-D)$$

$$V_{in} \times D = V_{out} \times D + V_{out} \times (1-D) = V_{out}$$

Therefore:

$$V_{out} = V_{in} \times D$$

$$D = \frac{V_{out}}{V_{in}}$$

This fundamental relationship shows that the output voltage is directly proportional to the duty cycle and input voltage.

**Output Voltage Ripple:**

The output voltage ripple is primarily due to the capacitor charging and discharging current. At the peak capacitor current, the rate of change is:

$$\frac{dV_C}{dt} = \frac{I_C}{C}$$

For a capacitive load with triangular current waveform, the peak-to-peak ripple is:

$$\Delta V_{out} = \frac{\Delta I_L}{8 \times f_{sw} \times C}$$

where $\Delta I_L$ is the inductor peak-to-peak current ripple.

Substituting the expression for inductor ripple current:

$$\Delta V_{out} = \frac{(V_{in} - V_{out}) \times D}{8 \times f_{sw}^2 \times L \times C}$$

For a typical design with $f_{sw} = 100$ kHz and requiring $\Delta V_{out} < 1\%$ of output voltage, the required output capacitance is:

$$C \geq \frac{(V_{in} - V_{out}) \times D}{8 \times f_{sw}^2 \times L \times 0.01 \times V_{out}}$$

### 2.3.2 Boost Converter (Step-Up)

The boost converter steps up voltage at the cost of stepping down current. It is essential for applications requiring higher voltage than available from the source.

**Operating Principle:**

The circuit topology differs from the buck by swapping the positions of the MOSFET and diode relative to the inductor.

**On-State (S Conducting):**

The diode is reverse-biased, and the inductor is directly across the input voltage:

$$V_L = V_{in}$$

The inductor current increases:

$$\frac{dI_L}{dt} = \frac{V_{in}}{L}$$

The current increase over one switching period is:

$$\Delta I_{L,on} = \frac{V_{in} \times D}{L \times f_{sw}}$$

**Off-State (S Off, D Conducting):**

The inductor and input capacitor series are now connected across the output:

$$V_L = V_{in} - V_{out}$$

The inductor current decreases:

$$\frac{dI_L}{dt} = \frac{V_{in} - V_{out}}{L}$$

The current decrease is:

$$\Delta I_{L,off} = \frac{(V_{in} - V_{out}) \times (1-D)}{L \times f_{sw}}$$

**Steady-State Voltage Relationship:**

In steady state, $\Delta I_{L,on} = \Delta I_{L,off}$:

$$\frac{V_{in} \times D}{L \times f_{sw}} = \frac{(V_{in} - V_{out}) \times (1-D)}{L \times f_{sw}}$$

$$V_{in} \times D = (V_{in} - V_{out}) \times (1-D)$$

$$V_{in} \times D = V_{in} - V_{in} \times D - V_{out} + V_{out} \times D$$

$$V_{out} = \frac{V_{in}}{1-D}$$

$$D = 1 - \frac{V_{in}}{V_{out}}$$

This shows that the boost converter requires duty cycle to approach unity for significant voltage magnification. At $D = 0.5$, the output voltage is doubled; at $D = 0.67$, it is tripled.

### 2.3.3 Conduction Modes: CCM and DCM

**Continuous Conduction Mode (CCM):**

In CCM, the inductor current never reaches zero during a switching cycle. The current ripple is:

$$\Delta I_L = \frac{V_{in} \times D}{L \times f_{sw}}$$

For a buck converter, the minimum current is:

$$I_{L,min} = I_{L,avg} - \frac{\Delta I_L}{2} = I_{out} - \frac{\Delta I_L}{2} > 0$$

The boundary condition for entering DCM occurs when $I_{L,min} = 0$:

$$I_{out} = \frac{\Delta I_L}{2}$$

**Discontinuous Conduction Mode (DCM):**

In DCM, the inductor current reaches zero before the next switching cycle begins. A third switching state occurs where both the MOSFET and diode are off, allowing the output capacitor to supply the load current alone.

The inductor charging time in a buck converter during DCM:

$$t_{on} = \frac{I_{L,peak} \times L}{V_{in} - V_{out}}$$

The inductor discharging time:

$$t_{off} = \frac{I_{L,peak} \times L}{V_{out}}$$

where $I_{L,peak}$ is the maximum inductor current.

The voltage regulation in DCM is more complex and depends on the inductor current trajectory. For a buck converter in DCM with volt-second balance:

$$V_{out} = \frac{V_{in} \times D \times (1 + D)}{2}$$

This shows that DCM operation results in higher output voltage than CCM for the same duty cycle, which must be accounted for in control system design.

**Boundary Mode (Critical Conduction):**

The boundary between CCM and DCM is called critical conduction or boundary mode. The inductor current just reaches zero at the moment the next switching cycle begins:

$$I_{L,min} = 0$$

At this boundary:

$$L = \frac{V_{out}(1-D)}{2 \times I_{out} \times f_{sw}}$$

This represents the critical inductance below which CCM cannot be maintained at a given output current.

### 2.3.4 Buck-Boost, SEPIC, and Inverting Topologies

**Inverting Buck-Boost (Cúk Topology Variant):**

The inverting buck-boost topology provides negative output voltage with respect to ground. The transfer function is:

$$V_{out} = -V_{in} \times \frac{D}{1-D}$$

The output voltage is negative and has the magnitude relationship:

$$|V_{out}| = |V_{in}| \times \frac{D}{1-D}$$

This topology is useful for dual supply systems where both positive and negative rails are required.

**SEPIC (Single-Ended Primary-Inductor Converter):**

The SEPIC topology provides positive output voltage and has several advantages:

1. Continuous input current (suitable for EMI filtering)
2. Continuous output current possible with proper design
3. Can step up or step down voltage
4. Isolated gate drive not required even for high-side switching

The transfer function is:

$$V_{out} = V_{in} \times \frac{D}{1-D}$$

The SEPIC requires two inductors and has a lower output voltage ripple compared to the basic boost converter. The minimum inductance for CCM operation is:

$$L_{min} = \frac{V_{out}(1-D)}{2 \times f_{sw} \times I_{out}}$$

where both inductors should be sized similarly to ensure balanced current distribution.

### 2.3.5 Component Sizing: Inductor and Capacitor

**Inductor Selection:**

The inductor must support the DC current plus ripple current without saturation:

$$I_L = I_{avg} + \frac{\Delta I_L}{2}$$

The peak current rating must exceed this value by a safety margin (typically 20-30%):

$$I_{L,rated} \geq 1.3 \times I_{L,peak}$$

The inductor value is chosen to meet ripple current specification:

$$L = \frac{V_{in} \times D}{f_{sw} \times \Delta I_{L,spec}}$$

For a buck converter with typical ripple specification of 30% of output current at full load:

$$L = \frac{12 \times 0.5}{100 \text{ kHz} \times 0.3 \times 10} = 20 \text{ µH}$$

The inductor core loss is:

$$P_{core} = k \times f_{sw}^{1.6} \times B_{max}^{2.2}$$

where $k$ is a material constant and $B_{max}$ is the maximum flux density.

**Capacitor Selection:**

The output capacitor must supply the load current during the off-time when the inductor cannot immediately source current:

$$I_C = I_{out} - I_L(t)$$

The maximum capacitor current occurs at the switching transition. For output voltage ripple:

$$C = \frac{\Delta I_L}{8 \times f_{sw} \times \Delta V_{out}}$$

Practical capacitor sizing for a 5 V output with 50 mV ripple at 100 kHz:

$$C = \frac{3 \text{ A}}{8 \times 100 \text{ kHz} \times 0.05 \text{ V}} = 75 \text{ µF}$$

Multiple capacitors in parallel are typically used to reduce equivalent series resistance (ESR) and improve transient response. The capacitor voltage rating must exceed the peak output voltage including ripple:

$$V_{C,rated} \geq 1.5 \times (V_{out,max} + \Delta V_{out})$$

The capacitor ESR contributes to output ripple:

$$\Delta V_{out,ESR} = I_{peak} \times ESR$$

For a 3 A peak ripple current with 50 mV ESR ripple budget:

$$ESR < \frac{50 \text{ mV}}{3 \text{ A}} = 16.7 \text{ m}\Omega$$

### 2.3.6 Efficiency Analysis and Loss Breakdown

**Total Power Loss:**

The efficiency of a converter is:

$$\eta = \frac{P_{out}}{P_{in}} = \frac{P_{out}}{P_{out} + P_{loss}}$$

where the total loss consists of:

$$P_{loss} = P_{cond,MOSFET} + P_{cond,diode} + P_{core,L} + P_{core,C} + P_{misc}$$

**MOSFET Conduction Loss:**

$$P_{cond,MOSFET} = I_{rms}^2 \times R_{DS(on)}$$

For a buck converter, the MOSFET carries current only during the on-time. The RMS current is:

$$I_{MOSFET,rms} = I_{out} \times \sqrt{D}$$

Therefore:

$$P_{cond,MOSFET} = I_{out}^2 \times D \times R_{DS(on)}$$

**MOSFET Switching Loss:**

$$P_{sw,MOSFET} = \frac{1}{2} \times V_{in} \times I_{out} \times (t_{rise} + t_{fall}) \times f_{sw}$$

For a 12 V input, 10 A output, with 50 ns transition time and 100 kHz switching:

$$P_{sw,MOSFET} = \frac{1}{2} \times 12 \times 10 \times 100 \times 10^{-9} \times 100 \times 10^3 = 0.6 \text{ W}$$

**Diode Conduction Loss:**

The diode conducts during the off-state when carrying the inductor current:

$$P_{cond,diode} = I_{out}^2 \times (1-D) \times V_{f}$$

where $V_f$ is the forward voltage drop (0.3-0.7 V for fast recovery diodes).

**Core Losses:**

Inductor core loss is estimated using the Steinmetz equation:

$$P_{core} = k \times f^{\alpha} \times (B_{max})^{\beta}$$

For typical ferrite materials, $\alpha = 1.6$ and $\beta = 2.2$.

**Efficiency Curves:**

A typical efficiency curve for a 12V to 5V, 10 A buck converter:

| Output Current | Loss (W) | Efficiency |
|---|---|---|
| 1 A | 0.28 | 94.7% |
| 5 A | 0.82 | 98.4% |
| 10 A | 1.85 | 98.2% |
| 15 A | 2.95 | 98.1% |

**Maximum Efficiency Point:**

Maximum efficiency typically occurs at moderate to high load currents where switching losses become a smaller fraction of total power. The duty cycle also affects efficiency; maximum efficiency for a given input/output voltage ratio occurs at the highest switching frequency that heat dissipation allows.

---

## See Also

- [[MOSFET and Gate Drivers]]
- [[Snubber Circuits and Voltage Spike Suppression]]

