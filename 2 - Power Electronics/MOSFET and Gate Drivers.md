---
title: "MOSFET and Gate Drivers"
aliases:
  - "MOSFETs"
tags:
  - power-electronics
  - mosfet
  - gate-driver
  - switching
created: 2026-04-14
---

## 2.1 MOSFET and Gate Drivers

### 2.1.1 MOSFET Operating Regions and Characteristics

MOSFETs (Metal-Oxide-Semiconductor Field-Effect Transistors) are voltage-controlled semiconductor devices that form the backbone of modern power electronics. Understanding their operating regions is fundamental to proper circuit design and efficiency optimization.

The MOSFET has three distinct operating regions determined by the relationship between gate-source voltage ($V_{GS}$), drain-source voltage ($V_{DS}$), and threshold voltage ($V_{th}$):

**Cutoff Region (Off State):**
In the cutoff region, $V_{GS} < V_{th}$, and the MOSFET acts as an open circuit with negligible drain current. The channel between drain and source is not formed, creating a high-impedance state. This region is ideal for switching applications where minimal leakage current is required:

$$I_D \approx 0 \text{ (leakage current typically in nanoamperes)}$$

**Linear (Ohmic) Region:**
When $V_{GS} > V_{th}$ and $V_{DS} < V_{GS} - V_{th}$, the MOSFET operates in the linear or triode region. In this regime, the channel acts as a resistive element whose conductance is controlled by the gate voltage. The drain current is given by:

$$I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}\left[(V_{GS} - V_{th})V_{DS} - \frac{V_{DS}^2}{2}\right]$$

Where:
- $\mu_n$ = electron mobility (cm²/V·s), typically 400-800 cm²/V·s for silicon
- $C_{ox}$ = oxide capacitance per unit area (nF/cm²)
- $W/L$ = aspect ratio (width-to-length ratio)
- $V_{GS}$ = gate-source voltage
- $V_{th}$ = threshold voltage (typically 0.4-1.0 V for power MOSFETs)

For small $V_{DS}$, this approximates to an on-resistance:

$$R_{DS(on)} = \frac{V_{DS}}{I_D} = \frac{1}{\mu_n C_{ox}(W/L)(V_{GS} - V_{th})}$$

This linear relationship is exploited in switching applications where minimal on-resistance minimizes power dissipation. Typical $R_{DS(on)}$ values for modern MOSFETs range from microohms to tens of milliohms depending on voltage rating and size.

**Saturation (Active) Region:**
When $V_{GS} > V_{th}$ and $V_{DS} > V_{GS} - V_{th}$, the MOSFET enters saturation. The channel is pinched off near the drain, and the drain current becomes independent of $V_{DS}$ (ideally). The saturation current is:

$$I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{th})^2(1 + \lambda V_{DS})$$

Where $\lambda$ is the channel-length modulation parameter (Early effect), typically 0.01-0.1 V⁻¹ for short-channel devices. For ideal analysis, $\lambda = 0$ and:

$$I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{th})^2$$

In saturation, the MOSFET acts as a current source whose magnitude is determined solely by the gate voltage, making this region suitable for analog amplification and current regulation.

**Practical Design Considerations:**

The transconductance parameter is defined as:

$$g_m = \frac{\partial I_D}{\partial V_{GS}}\bigg|_{V_{DS}} = \mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{th})$$

This parameter quantifies how strongly the gate voltage controls the drain current. For switching applications, a higher transconductance enables faster switching transitions. Typical values range from 10-100 S/mm of gate width.

### 2.1.2 Gate Charge, Switching Losses, and Drive Requirements

Driving a MOSFET efficiently requires understanding the gate charge characteristics and the associated energy required to transition the device between on and off states.

**Gate Charge Analysis:**

The total gate charge ($Q_g$) represents the total charge that must be supplied to (or removed from) the gate to switch the MOSFET from off to fully on state. It is typically provided by the manufacturer in datasheets as a function of gate-source voltage and is given as:

$$Q_g = Q_{gs} + Q_{gd}$$

Where:
- $Q_{gs}$ = gate-source charge (charges the input capacitance)
- $Q_{gd}$ = gate-drain charge (Miller charge, due to the Miller effect during switching)

The gate charge can be decomposed into three charge components during the turn-on transient:

$$Q_g = \int_0^{t_{on}} I_g \, dt$$

where $I_g$ is the gate drive current provided by the gate driver.

During turn-on, the gate charge profile typically shows:
1. **Plateau to $V_{th}$**: Charge accumulates until the threshold voltage is reached
2. **Miller Plateau**: Charge accumulates at approximately constant gate voltage as $V_{DS}$ transitions from maximum to minimum (Miller effect dominates)
3. **Final Rise to $V_{gs(max)}$**: Gate voltage rises to its final value

**Switching Loss Calculation:**

Switching losses occur during the transitions between on and off states. During turn-on, the drain current rises while the drain-source voltage falls, and vice versa during turn-off. The dominant loss mechanism is the overlap between current and voltage during these transitions.

For a hard-switching transition, the switching loss energy is approximately:

$$E_{sw} = \frac{1}{2}V_{DS} \times I_D \times (t_{rise} + t_{fall})$$

The switching power loss at a given switching frequency $f_{sw}$ is:

$$P_{sw} = E_{sw} \times f_{sw} = \frac{1}{2}V_{DS} \times I_D \times (t_{rise} + t_{fall}) \times f_{sw}$$

Where:
- $V_{DS}$ = drain-source voltage during switching
- $I_D$ = drain current being switched
- $t_{rise}$ = rise time of the drain current
- $t_{fall}$ = fall time of the drain-source voltage
- $f_{sw}$ = switching frequency

**Gate Drive Current and Switching Speed:**

The switching time is inversely proportional to the gate drive current. The relationship between gate current and switching time can be derived from charge balance:

$$I_g = \frac{Q_g}{t_{delay} + t_{rise} + t_{fall}}$$

For a given gate drive current, the gate voltage rises according to:

$$V_{GS}(t) = V_g \left(1 - e^{-t/\tau}\right)$$

where the RC time constant is:

$$\tau = R_g \times C_{gs}$$

with $R_g$ being the gate resistance (combination of driver output resistance and external gate resistor) and $C_{gs}$ being the input capacitance.

A practical design rule is to choose gate drive current to achieve switching times on the order of 10-50 ns for most power electronic applications. Higher drive currents reduce switching losses but increase EMI and gate driver power consumption.

**Conduction Losses:**

While not strictly switching losses, conduction losses during the on-state dominate thermal dissipation in most power electronic circuits:

$$P_{cond} = I_D^2 \times R_{DS(on)}$$

The total power dissipation is thus:

$$P_{total} = P_{cond} + P_{sw} = I_D^2 R_{DS(on)} + \frac{1}{2}V_{DS} I_D (t_{rise} + t_{fall}) f_{sw}$$

### 2.1.3 Bootstrap Gate Driver Circuits

Bootstrap circuits are essential for driving high-side MOSFETs in half-bridge and full-bridge topologies where the high-side gate voltage must float above the negative rail (or midpoint in a three-phase system).

**Bootstrap Circuit Topology:**

A bootstrap circuit consists of:
1. A low-side gate driver connected to the low-side MOSFET
2. A bootstrap capacitor ($C_{boot}$) that stores charge
3. A bootstrap diode ($D_{boot}$) that charges the capacitor when the low-side MOSFET is off
4. A high-side gate driver with its power supply drawn from the bootstrap capacitor

The circuit operates as follows:

**During Low-Side MOSFET Conduction (High-Side Off):**
- The low-side MOSFET voltage source (e.g., B+ or midpoint) is at a low potential
- The bootstrap diode conducts, charging $C_{boot}$ to approximately $V_{CC}$ (gate driver supply voltage)
- The charging current is: $I_{boot} = \frac{V_{CC} - V_{boot}}{R_{boot}}$

**During High-Side MOSFET Conduction (Low-Side Off):**
- The bootstrap capacitor supplies the gate drive current for the high-side MOSFET
- The high-side gate voltage floats relative to the high-side source (gate of the low-side MOSFET)
- The bootstrap capacitor voltage drops due to gate charge requirements

**Bootstrap Capacitor Sizing:**

The minimum bootstrap capacitor size is determined by the acceptable voltage droop during high-side conduction:

$$C_{boot} = \frac{Q_g + Q_{boot\_diode}}{V_{droop}}$$

Where:
- $Q_g$ = gate charge of the high-side MOSFET
- $Q_{boot\_diode}$ = charge conducted through the bootstrap diode (typically small)
- $V_{droop}$ = acceptable voltage reduction (typically 5-10% of $V_{CC}$)

For safe operation, the bootstrap voltage must remain above:

$$V_{boot,min} = V_{th} + V_{gate,overdrive}$$

where $V_{gate,overdrive}$ is the excess gate-source voltage required for adequate switching performance, typically 3-5 V.

A design rule of thumb is:

$$C_{boot} \geq \frac{10 \times Q_g}{V_{CC}}$$

using microfarads for capacitance and microcoulombs for charge.

**Bootstrap Diode Selection:**

The bootstrap diode must:
1. Have low forward voltage drop to maximize charging voltage
2. Have low recovery charge to avoid capacitor discharge during the dead time
3. Be rated for the full bus voltage with sufficient margin

Typical Schottky diodes with 0.3-0.4 V forward drop are preferred. The maximum reverse-biased voltage rating should be:

$$V_{diode,max} \geq V_{CC} + \Delta V_{transient}$$

where $\Delta V_{transient}$ accounts for switching transients and is typically 1.5-2× the nominal supply voltage.

### 2.1.4 High-Side vs. Low-Side Driving and Dead Time

**Gate Drive Architecture:**

In half-bridge and full-bridge topologies, each MOSFET requires proper gate drive signals. The challenge is that the high-side MOSFET's source is not at a fixed potential but follows the output node.

**Low-Side MOSFET Driving:**
- Simple referenced to ground
- Gate driver can draw unlimited current from the power supply
- Dead time is used to ensure the low-side turns off before high-side turns on

**High-Side MOSFET Driving:**
- Gate voltage must float with respect to the high-side source
- Requires either a bootstrap circuit (for PWM operation) or an isolated power supply
- Gate-source voltage must be maintained even during rapid transients in source voltage

**Dead Time Requirements:**

Dead time is the period during which both MOSFETs in a half-bridge are off, preventing shoot-through (both MOSFETs conducting simultaneously). The minimum dead time is determined by:

$$t_{dead,min} = t_{fall,Q1} + t_{rise,Q2} + t_{propagation,delay}$$

Where:
- $t_{fall,Q1}$ = turn-off time of the first MOSFET
- $t_{rise,Q2}$ = turn-on time of the second MOSFET
- $t_{propagation,delay}$ = propagation delay through the gate driver circuit

For a typical design:

$$t_{dead} = 1.5 \times (t_{fall} + t_{rise})$$

If the dead time is insufficient, shoot-through current can reach several hundred amperes momentarily, causing:
- Excessive heat dissipation
- Potential MOSFET destruction
- Power supply voltage sag
- EMI generation

A practical design guideline for dead time at 20 kHz switching frequency:

$$t_{dead} = 100-300 \text{ ns}$$

At higher frequencies (>100 kHz), dead time should be reduced proportionally to maintain efficiency:

$$t_{dead} = \frac{100 \text{ ns}}{f_{sw} / 20 \text{ kHz}}$$

---

## See Also

- [[H-Bridge Design]]
- [[Buck-Boost Converters and DC-DC Conversion]]
- [[Snubber Circuits and Voltage Spike Suppression]]
- [[Circuit Design Fundamentals]]

