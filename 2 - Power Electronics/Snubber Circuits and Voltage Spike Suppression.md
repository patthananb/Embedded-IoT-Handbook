---
title: "Snubber Circuits and Voltage Spike Suppression"
aliases:
  - "Snubber Circuits"
tags:
  - power-electronics
  - snubber
  - emi
  - transient
created: 2026-04-14
---

## 2.4 Snubber Circuits and Voltage Spike Suppression

### 2.4.1 RC Snubber Design Theory

Snubber circuits are used to suppress voltage spikes that occur during the switching transitions in inductive circuits. These spikes can exceed device ratings, cause false triggering, and generate EMI.

**Source of Voltage Spikes:**

When a MOSFET or diode in an inductive circuit turns off, the inductor current cannot change instantaneously. By Lenz's law:

$$V_L = -L\frac{dI}{dt}$$

For a rapid transition (dI/dt approaching infinity), the voltage can reach several times the nominal supply voltage:

$$V_{spike} \approx V_{supply} + L \times \frac{dI}{dt}$$

**RC Snubber Topology:**

The RC snubber consists of a capacitor in series with a resistor, connected in parallel with the switching device. During normal operation, the capacitor is charged to the supply voltage. When the MOSFET turns off and a voltage spike begins to develop, the capacitor voltage opposes the spike, limiting the peak voltage.

**RC Snubber Analysis:**

The snubber capacitor current during the transition is:

$$I_C = C \times \frac{dV_{DS}}{dt}$$

This current must be limited by the snubber resistor to prevent excessive current. The peak snubber current is approximately:

$$I_{C,peak} \approx C \times \frac{V_{spike,limit}}{t_{transition}}$$

The energy dissipated in the snubber resistor per switching cycle is:

$$E_{snubber} = \frac{1}{2}C \times (V_{supply})^2 \times f_{sw}$$

This represents continuous power dissipation that must be accounted for in thermal design:

$$P_{snubber} = \frac{1}{2}C \times (V_{supply})^2 \times f_{sw}$$

For a 12 V supply, 100 pF snubber capacitor at 100 kHz:

$$P_{snubber} = \frac{1}{2} \times 100 \times 10^{-12} \times (12)^2 \times 100 \times 10^3 = 0.072 \text{ mW}$$

**Snubber Component Selection:**

The snubber capacitor is typically 10-100 pF for switching frequencies above 10 kHz. Ceramic capacitors with low ESR are preferred.

The snubber resistor is chosen to damp oscillations without excessive power dissipation:

$$R_s = \frac{1}{2} \sqrt{\frac{L_{parasitic}}{C_s}}$$

where $L_{parasitic}$ is the loop inductance in the switching circuit. For typical values of 10 nH and 100 pF:

$$R_s = \frac{1}{2} \sqrt{\frac{10 \times 10^{-9}}{100 \times 10^{-12}}} = \frac{1}{2} \sqrt{100} = 5 \text{ Ω}$$

The resistor power dissipation limits the snubber effectiveness. A larger capacitor reduces power but increases peak current; an optimum balance is required.

### 2.4.2 RCD Snubber for Flyback Converters

The RCD snubber is specifically designed for energy recovery in flyback converter topologies. It combines the benefits of RC snubbing with energy recovery to the output.

**RCD Snubber Topology:**

The circuit consists of:
- Resistor $R_s$ in series with the snubber network
- Capacitor $C_s$ in parallel with the resistor
- Diode $D_s$ that allows charge flow to the output

**Operating Principle During Switch On-Time:**

The snubber diode is reverse-biased, and the capacitor charges through the series resistor to approximately the voltage reflected from the secondary winding.

**Operating Principle During Switch Off-Time:**

When the MOSFET turns off, the primary current commutates to the snubber path. The capacitor discharges through the series resistor and diode, transferring energy to the output.

The voltage across the switch during the off-state is limited by the RC time constant:

$$V_{DS}(t) = V_{clamp} + (V_{supply} - V_{clamp})e^{-t/\tau}$$

where $\tau = R_s C_s$ and $V_{clamp}$ is the clamp voltage determined by the reflected secondary voltage.

**Energy Recovery Efficiency:**

The energy stored in the snubber capacitor is:

$$E_{stored} = \frac{1}{2}C_s \times V_{clamp}^2$$

The percentage of this energy successfully transferred to the output depends on the discharge time and the switching frequency:

$$\eta_{recovery} = 1 - e^{-t_{off}/\tau}$$

For effective energy recovery with more than 90% transfer:

$$t_{off} > 2.3 \times \tau = 2.3 \times R_s C_s$$

**RCD Snubber Sizing Example:**

For a flyback converter with:
- Primary voltage: 12 V
- Switching frequency: 100 kHz
- Parasitic inductance: 20 nH
- Desired peak voltage: 20 V

First, calculate the RC time constant for critical damping:

$$\tau = \frac{1}{2}\sqrt{\frac{L}{C}} \Rightarrow C = \frac{L}{4\tau^2}$$

For a 100 ns time constant:

$$C = \frac{20 \times 10^{-9}}{4 \times (100 \times 10^{-9})^2} = 50 \text{ pF}$$

The series resistor for the same time constant:

$$R = \frac{\tau}{C} = \frac{100 \times 10^{-9}}{50 \times 10^{-12}} = 2 \text{ kΩ}$$

### 2.4.3 Clamping Voltage and Peak Current Analysis

**Clamping Voltage Calculation:**

The snubber limits the peak voltage through a combination of capacitive and resistive damping. The peak voltage reached is approximately:

$$V_{peak} = V_{supply} + \sqrt{\frac{L}{C}} \times I_{spike}$$

For a more precise calculation, the voltage overshoot factor can be calculated from the damping ratio:

$$\zeta = \frac{R}{2}\sqrt{\frac{C}{L}}$$

The peak voltage as a function of damping ratio is:

$$V_{peak} = V_{supply} \times \left(1 + e^{-\pi\zeta/\sqrt{1-\zeta^2}}\right)$$

For critical damping ($\zeta = 1$):

$$V_{peak} = V_{supply} \times (1 + e^{-\pi}) \approx 1.07 \times V_{supply}$$

For underdamped cases with $\zeta < 1$, oscillations occur with amplitude dependent on the energy stored in the parasitic inductance.

**Clamp Voltage in Flyback Topology:**

In a flyback converter, the clamp voltage during the off-state includes both the primary supply and the reflected secondary voltage:

$$V_{clamp} = V_{supply} + V_{sec,reflected} = V_{supply}\left(1 + \frac{N_{sec}}{N_{pri}}\right)$$

where $N_{sec}/N_{pri}$ is the turns ratio.

---

## See Also

- [[MOSFET and Gate Drivers]]
- [[Buck-Boost Converters and DC-DC Conversion]]

