---
title: "Signal Integrity and EMI-EMC Fundamentals"
aliases:
  - "Signal Integrity"
  - "EMI/EMC"
tags:
  - hardware
  - signal-integrity
  - emi
  - emc
  - impedance
created: 2026-04-14
---

## 2.7 Signal Integrity and EMI/EMC Fundamentals

### 2.7.1 Transmission Line Theory and Impedance

**Transmission Line Basics:**

When signal wavelength becomes comparable to trace length, distributed effects dominate and the conductor pair must be treated as a transmission line rather than ideal wires.

The condition for transmission line effects:

$$\lambda = \frac{c}{f} \approx \frac{3 \times 10^8}{f}$$

For PCB signals, the effective speed is:

$$v = \frac{c}{\sqrt{\epsilon_r}}$$

where $\epsilon_r$ is the relative permittivity of the PCB material (typically 3.5-4.0 for FR-4).

For a 1 GHz signal in FR-4:

$$\lambda = \frac{c}{\sqrt{\epsilon_r} \times f} = \frac{3 \times 10^8}{\sqrt{3.8} \times 10^9} \approx 15.4 \text{ cm}$$

When trace lengths exceed 1/10 of the wavelength (≈1.5 cm at 1 GHz), transmission line effects must be considered.

**Characteristic Impedance:**

The characteristic impedance of a transmission line is determined by the distributed inductance and capacitance:

$$Z_0 = \sqrt{\frac{L}{C}}$$

where $L$ is inductance per unit length (H/m) and $C$ is capacitance per unit length (F/m).

For a microstrip transmission line (trace above a ground plane):

$$Z_0 = \frac{60}{\sqrt{\epsilon_r}} \ln\left(\frac{4h}{0.8w}\right) \text{ Ω}$$

where:
- $h$ = height of trace above ground plane (mm)
- $w$ = trace width (mm)
- $\epsilon_r$ = relative permittivity of dielectric

For typical PCB parameters ($h = 0.1$ mm, $w = 0.2$ mm, $\epsilon_r = 3.8$):

$$Z_0 = \frac{60}{\sqrt{3.8}} \ln\left(\frac{4 \times 0.1}{0.8 \times 0.2}\right) = \frac{60}{1.95} \ln(2.5) = 18.2 \times 0.916 \approx 51 \text{ Ω}$$

Standard impedances for digital signals:
- LVDS (Low-Voltage Differential Signaling): 100 Ω differential pair
- Single-ended digital: 50 Ω
- Power distribution: depends on application

**Impedance Matching:**

When a transmission line with characteristic impedance $Z_0$ is terminated by a load impedance $Z_L$, reflections occur at the junction. The reflection coefficient is:

$$\Gamma = \frac{Z_L - Z_0}{Z_L + Z_0}$$

The reflected voltage wave is:

$$V_{reflected} = \Gamma \times V_{incident}$$

For matched termination ($Z_L = Z_0$):

$$\Gamma = 0 \text{ (no reflection)}$$

For open circuit ($Z_L = \infty$):

$$\Gamma = +1 \text{ (full reflection)}$$

For short circuit ($Z_L = 0$):

$$\Gamma = -1 \text{ (inverted reflection)}$$

**Termination Strategies:**

1. **Series Termination (Source Termination):**
   - Resistor placed at the driver output
   - Resistance value: $R_s \approx Z_0 - Z_{driver}$
   - Suitable for point-to-point connections
   - Single reflection but reduced signal swing

2. **Parallel Termination (Load Termination):**
   - Resistor connected between signal and reference (ground or Vcc)
   - Resistance value: $R_t = Z_0$
   - Suitable for multi-drop buses
   - Eliminates reflections but dissipates power
   - Power dissipation: $P = \frac{V_{swing}^2}{Z_0}$

3. **Thevenin Termination:**
   - Two resistors forming a voltage divider
   - Suitable for signals swinging around mid-supply voltage
   - Reduces power dissipation vs. single-ended termination

### 2.7.2 Crosstalk and Coupling Effects

**Capacitive Coupling:**

When two traces run parallel at a distance $s$, capacitive coupling occurs due to the electric field between them. The coupling capacitance per unit length is:

$$C_{coupling} = \frac{\pi \epsilon_0 \epsilon_r}{d} \text{ F/m}$$

where:
- $\epsilon_0$ = 8.854 pF/m (permittivity of free space)
- $\epsilon_r$ = relative permittivity of dielectric
- $d$ = separation distance between trace edges

For a trace separation of 0.2 mm and $\epsilon_r = 3.8$:

$$C_{coupling} = \frac{\pi \times 8.854 \times 10^{-12} \times 3.8}{0.2 \times 10^{-3}} = 529 \text{ pF/m}$$

The near-end crosstalk (NEXT) voltage is:

$$V_{NEXT} = -\frac{1}{2} Z_0 \times C_{coupling} \times \frac{dV}{dt}$$

For a signal with 1 V/ns slew rate:

$$V_{NEXT} = -\frac{1}{2} \times 50 \times 529 \times 10^{-12} \times 1 \times 10^9 = -13.2 \text{ mV}$$

**Inductive Coupling:**

Inductive coupling occurs through the magnetic field surrounding the current-carrying trace. The mutual inductance between parallel traces is:

$$L_m = \frac{\mu_0}{2\pi} \ln\left(\frac{2s}{r}\right) \text{ H/m}$$

where:
- $\mu_0$ = $4\pi \times 10^{-7}$ H/m (permeability of free space)
- $s$ = separation between traces (mm)
- $r$ = trace radius (mm)

The far-end crosstalk (FEXT) voltage is:

$$V_{FEXT} = +\frac{1}{2} Z_0 \times L_m \times \frac{dI}{dt}$$

**Crosstalk Mitigation:**

1. **Spacing:** Increase trace separation (typically 3× trace width minimum)
2. **Guard Traces:** Insert grounded traces between signal traces
3. **Different Layers:** Route coupled signals on different PCB layers with solid ground plane between them
4. **Length Matching:** Match lengths to reduce capacitive coupling windows
5. **Shielding:** Enclose sensitive signals in Faraday cages

### 2.7.3 EMI/EMC Fundamentals

**EMI Sources in Electronics:**

1. **Conducted Emissions:**
   - Current ripple in power supplies
   - Switching transients in converters
   - Frequency content extends to 10× switching frequency

2. **Radiated Emissions:**
   - Loop areas acting as unintended antennas
   - PCB trace radiation above 1 GHz becomes significant
   - Return path impedance directly affects radiation level

**Conducted Emissions Limits (FCC Part 15):**

For Class B (residential) equipment:

| Frequency Range | Limit | Unit |
|---|---|---|
| 450 kHz - 1.6 MHz | 66 dBµV | peak |
| 1.6 - 30 MHz | 56 dBµV | peak |
| >30 MHz | 46 dBµV | peak |

The limit in linear units at 1 MHz:

$$V_{limit} = 10^{(66-20)/20} \times 10^{-6} = 2.0 \text{ mV}$$

**Input Filter Design for Conducted EMI:**

The common-mode filter attenuates EMI before it reaches the power cable:

$$H_{filter}(s) = \frac{Z_{load}}{Z_{load} + Z_{source} + Z_{filter}}$$

The attenuation required is:

$$A_{required} = \frac{V_{emit}}{V_{limit}} \text{ (in linear units)}$$

in decibels:

$$A_{dB} = 20 \log_{10}(A_{required})$$

For switching converter emissions at 100 kHz requiring reduction to FCC limit:

$$A_{dB} = 20 \log_{10}\left(\frac{5 \text{ V}}{2 \text{ mV}}\right) = 68 \text{ dB}$$

A two-pole LC filter provides:

$$A_{dB} = 40 \log_{10}\left(\frac{f_{cutoff}}{f}\right) \text{ dB/decade}$$

at frequencies above the cutoff. For 100 kHz emissions and 68 dB attenuation:

$$68 = 40 \log_{10}\left(\frac{f_{cutoff}}{100 \text{ kHz}}\right)$$

$$f_{cutoff} = 100 \text{ kHz} \times 10^{68/40} = 100 \times 50.1 = 5.01 \text{ kHz}$$

**Radiated Emissions and Return Path Management:**

The peak radiated power from a loop is approximately:

$$P_{rad} = \frac{(2\pi f)^4}{12\pi c^2} \times A^2 \times I^2 \text{ W}$$

where:
- $f$ = frequency (Hz)
- $A$ = loop area (m²)
- $I$ = current amplitude (A)
- $c$ = speed of light

At 1 GHz with a 10 cm² loop and 1 A current:

$$P_{rad} = \frac{(2\pi \times 10^9)^4}{12\pi \times (3 \times 10^8)^2} \times (10 \times 10^{-4})^2 \times 1^2 \approx 3.7 \text{ W}$$

This power radiates at:

$$EIRP = P_{rad} \times G_{antenna} \approx 3.7 \times 10 = 37 \text{ dBm}$$

Reducing loop area is the most effective method. For critical circuits, reducing loop area by 10× reduces radiated power by 100× (-20 dB).

---

This comprehensive section covers the fundamental theory, mathematical relationships, and practical design considerations for hardware design and power electronics in embedded and IoT systems. Each subsection integrates formulas with physical understanding and real-world design guidelines.

---

agentId: a87b6e56568baabe5 (use SendMessage with to: 'a87b6e56568baabe5' to continue this agent)
<usage>total_tokens: 78389
tool_uses: 0
duration_ms: 134710</usage>

---

## See Also

- [[Circuit Design Fundamentals]]
- [[Design Tools]]
- [[PCBA Testing and Manufacturing]]
- [[Hardware Tools]]
- [[Design for Manufacturing and Test]]

