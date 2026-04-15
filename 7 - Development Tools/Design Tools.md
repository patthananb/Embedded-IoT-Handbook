---
title: "Design Tools"
aliases:
  - "KiCAD"
  - "Altium Designer"
tags:
  - tools
  - kicad
  - altium
  - matlab
  - pcb-design
created: 2026-04-14
---

### Examples:

## 7.4 Design Tools

### **KiCAD**: Schematic to Production Workflow

KiCAD is an open-source EDA tool for circuit design, PCB layout, and manufacturing file generation.

#### Schematic Capture Workflow

```
1. Create project
   ├── project.kicad_pro (metadata)
   ├── schematic.kicad_sch (circuit design)
   └── project.kicad_pcb (PCB layout)

2. Add components from library
   - Microcontroller (MCU symbol)
   - Passive components (R, C, L)
   - Connectors
   - Power distribution

3. Draw connections (nets)
   - Wire tool connects pins
   - Net names for organization
   
4. Electrical Rule Check (ERC)
   - Detects unconnected pins
   - Identifies power short circuits
   - Validates net connectivity
```

**Example schematic for STM32 minimum system**:

```
VCC (3.3V)
  │
  ├─[C1=100nF]─┬─ PIN1 (VDDA)
  │            │
  │            │
  ├─[C2=100nF]─┬─ PIN2 (VDDIO)
  │            │
  │            ├─ PIN3 (VDDCORE)
  │            │
  │            └─ GND
  │
  ├─[R1=10k]─ NRST (pin 14)
  │  │
  │  └─ GND
  │
  └─ BOOT0 pin
     │
     └─ GND (run mode) or VCC (boot mode)

UART:
  PA9 (TX) ──[R2=1k]── UART_TX_OUT
  PA10 (RX) ─[R3=1k]── UART_RX_IN
  
Crystal:
  [OSC 8MHz] ──┬─ PF0 (OSCIN)
              [C3=18pF]
              │
              ├─ PF1 (OSCOUT)
              │
         [C4=18pF]
```

#### PCB Layout & Footprint Assignment

After schematic completion, assign footprints (physical component shapes):

```
1. Footprint assignment
   - Resistors: 0805 (20mm × 12mm)
   - Capacitors: 0603 (15mm × 8mm)
   - IC packages: LQFP64 (10mm × 10mm)
   - Connectors: header 2×5 (13mm × 25mm)

2. PCB layout considerations:
   Power distribution:
   - Thick traces for high current (>1A)
   - VCC/GND planes for low impedance
   
   Signal integrity:
   - Short traces for high-speed signals (>10 MHz)
   - 50Ω impedance for differential pairs
   - Ground planes for return path
   
   Thermal management:
   - Thermal vias under high-power components
   - Spacing for airflow
   
   Manufacturability:
   - Minimum trace width: 6 mil (0.15mm)
   - Minimum spacing: 6 mil
   - Via diameter: 10 mil (0.25mm)
```

#### Design Rule Check (DRC) & ERC

```
ERC (Electrical Rule Check):
✓ No unconnected pins (floating inputs, no-connect)
✓ No conflicting power sources
✓ Proper termination of differential pairs
✓ Valid net connections

DRC (Design Rule Check):
✓ Trace width ≥ 6 mil
✓ Trace-to-trace spacing ≥ 6 mil
✓ Via-to-trace spacing ≥ 10 mil
✓ Clearance around vias ≥ 15 mil
✓ Copper-to-edge spacing ≥ 1 mm
✓ Pad-to-via spacing ≥ 20 mil
✓ No traces on solder mask openings
```

#### Copper Pour & Ground Planes

```
Ground plane implementation:
1. Create zone (polygon fill)
2. Set to GND net
3. DRC checks clearance:
   - Thermal relief (8 mil spokes): connects small pads
   - Direct connection (0 mil clearance): connects large traces
   - Solid pour: ensures low impedance

Benefits:
- Low impedance return path: Z = ρl/(wt)
  For 1 oz copper (35 μm thick), 1 cm path:
  Z = 1.7e-8 × 0.01 / (0.01 × 35e-6) = 49 mΩ
  
- EMI reduction: contained return currents
- Heat dissipation: copper spreads thermal energy
```

#### Gerber & Drill File Generation

Manufacturing files (subtractive process):

```
Gerber files (layer information):
- .gbr or .gbl: Bottom copper (mirrored)
- .gtp: Top solder mask (inverted)
- .gts: Bottom solder mask (inverted)
- .gto: Top silkscreen
- .gts: Bottom silkscreen
- .gml: Mechanical outline
- .nc or .xln: Drill file (coordinates)

Gerber example snippet (top copper):
%FSLAX25Y25*%          ; Format (2.5 coordinates)
G01*                    ; Linear interpolation
D10*                    ; Select tool D10 (35 mil trace)
X0Y0D02*               ; Move to (0, 0) [no exposure]
X100000Y50000D01*      ; Draw line to (1.0, 0.5) mm
M02*                   ; End of file

Drill file (XNC format):
T1C0.025                ; Tool 1 = 0.025" diameter
X0Y0                   ; Hole at (0, 0)
X100000Y50000          ; Hole at (1.0, 0.5) mm
```

#### BOM Export & Component Management

```
Bill of Materials (CSV format):
Reference,Value,Footprint,Qty,Supplier PN,Cost
R1,10k,0805,1,RES-10K-1/4W,$0.01
R2-R10,1k,0805,9,RES-1K-1/4W,$0.01
C1-C4,100nF,0603,4,CAP-100NF-10V,$0.02
U1,STM32F401RE,LQFP64,1,STM32F401RE,$8.50
J1,USB-B,CONN-USB-B,1,USB-B-CONN,$0.75

Total cost: ~$30 for 50 unit run
Lead time: 2-3 weeks (if no component shortage)
```

---

### **Altium Designer**: Advanced PCB Design

Altium is the industry standard for high-speed, high-density PCB design (aerospace, defense, telecom).

#### Multi-Layer Stackup Design

```
PCB stackup (8-layer example):

Layer 1: Signal (top)         ← High-speed signals
Layer 2: GND Plane           ← Low impedance ground
Layer 3: Signal              ← General routing
Layer 4: Power (3.3V)        ← Distributed power
Layer 5: Power (5V)          ← Distributed power
Layer 6: Signal              ← General routing
Layer 7: GND Plane           ← Low impedance ground
Layer 8: Signal (bottom)     ← High-speed signals


Copper thickness:
- Outer layers: 1.4 mil (35 μm) standard
- Inner layers: 1.4 mil
- Power planes: 2.0 mil for reduced resistance

Dielectric thickness (FR-4):
- Between adjacent layers: 4-5 mil (0.1-0.125 mm)
- Total thickness: 62 mil (1.6 mm) standard

Impedance matching for high-speed traces:
∣ Calculate Z₀ for each layer based on geometry
```

#### Impedance-Controlled Routing Formulas

**Microstrip (trace on outer layer, ground plane below)**:

$$Z_0 = \frac{87}{\sqrt{\varepsilon_r + 1.41}} \ln\left(\frac{5.98H}{0.8W + T}\right)$$

Where:
- $Z_0$ = characteristic impedance (Ω)
- $\varepsilon_r$ = relative permittivity of dielectric (FR-4 ≈ 4.7)
- $H$ = distance from trace to ground plane (mil)
- $W$ = trace width (mil)
- $T$ = trace thickness (mil, typically 1.4 mil)

**Example - 50 Ω microstrip on layer 1**:

```
Target: Z₀ = 50 Ω
Given: H = 4.5 mil, T = 1.4 mil, εᵣ = 4.7

50 = (87 / √(4.7 + 1.41)) × ln(5.98 × 4.5 / (0.8W + 1.4))
50 = (87 / 2.405) × ln(26.91 / (0.8W + 1.4))
50 = 36.18 × ln(26.91 / (0.8W + 1.4))
1.381 = ln(26.91 / (0.8W + 1.4))
e^1.381 = 26.91 / (0.8W + 1.4)
3.979 = 26.91 / (0.8W + 1.4)
0.8W + 1.4 = 6.76
W ≈ 6.7 mil (0.17 mm)

Required trace width: 6.7 mil for 50 Ω
```

**Stripline (trace between two ground planes)**:

$$Z_0 = \frac{60}{\sqrt{\varepsilon_r}} \ln\left(\frac{4H}{0.8W + T}\right)$$

Where $H$ = distance to either ground plane (inner layers are symmetrical)

**Example - 50 Ω stripline on layer 3**:

```
Target: Z₀ = 50 Ω
Given: H = 4.5 mil (between GND planes), T = 1.4 mil

50 = (60 / √4.7) × ln(4 × 4.5 / (0.8W + 1.4))
50 = 27.75 × ln(18 / (0.8W + 1.4))
1.799 = ln(18 / (0.8W + 1.4))
e^1.799 = 18 / (0.8W + 1.4)
6.047 = 18 / (0.8W + 1.4)
0.8W + 1.4 = 2.98
W ≈ 1.98 mil (0.05 mm)

Required trace width: 1.98 mil for 50 Ω (narrower than microstrip)
```

#### Differential Pair Routing

Critical for high-speed protocols (LVDS, USB, HDMI):

```
Differential pair specifications:
- Length matching: ±10 mil (within 10 mil of each other)
- Spacing: 1.5× to 3× trace width (for coupling)
- Impedance: 100 Ω differential (two 50 Ω traces)

Example: USB 2.0 differential pair (D+, D-)
- Differential impedance target: 90 Ω
- Individual trace impedance: 45 Ω each (for tightly coupled pair)
- Trace width: 4 mil
- Spacing: 6 mil (1.5× W)
- Length matching tolerance: ±50 mil

Skew calculation:
Propagation delay: 180 ps/inch (FR-4)
Maximum skew allowed: 200 ps (1 ns jitter = 1 inch travel)
Maximum trace length difference: 200 ps / 180 ps/inch ≈ 1.1 inch (28 mm)

Practical approach: Match lengths to ±5 mil tolerance
```

#### Design Rule Hierarchy

```
Altium constraint manager:

1. Board Level Rules:
   - Minimum trace width: 6 mil
   - Minimum clearance: 6 mil
   - Via diameter: 10 mil

2. Differential Pair Rules:
   - Impedance: 90 Ω ±10%
   - Length matching: ±50 mil
   - Gap: 6 mil ±1 mil

3. Via Stitching Rules:
   - GND via spacing: 200 mil (limit loop area)
   - Power via spacing: 300 mil

4. High-Speed Signal Rules:
   - Length matched to: ±100 mil
   - No via stubs (back-drill if possible)
   - Keep away from via (50 mil minimum)
```

---

### **MATLAB**: Control Systems & Model-Based Design

MATLAB provides tools for algorithm development, simulation, and embedded code generation.

#### Control System Toolbox: Transfer Functions

Transfer function representation of a system:

$$H(s) = \frac{Y(s)}{U(s)} = \frac{b_m s^m + \ldots + b_1 s + b_0}{a_n s^n + \ldots + a_1 s + a_0}$$

**Example - DC motor speed controller**:

```matlab
% DC motor plant
% Transfer function: ω(s) / V_in(s) = K / (τ×s + 1)
K = 10;      % Gain (rad/s per volt)
tau = 0.1;   % Time constant (seconds)

G = tf(K, [tau 1]);
% G(s) = 10 / (0.1s + 1)

% Proportional controller
Kp = 2;
C = Kp;      % Controller = Kp

% Closed-loop system
T = feedback(C*G, 1);
% T(s) = C×G / (1 + C×G)

% Step response (ramp input)
step(T)
grid on
xlabel('Time (s)')
ylabel('Angular Velocity (rad/s)')
```

#### Bode Plot Analysis

Frequency response analysis using magnitude and phase:

```
Bode plot of G(s) = 10 / (0.1s + 1):

DC gain (ω → 0):
|G(0)| = 10 V_out / V_in = 20 dB

Gain at ω = 10 rad/s:
|G(j10)| = 10 / |0.1j×10 + 1| = 10 / √2 ≈ 7.07 (-3 dB)

Phase at ω = 10 rad/s:
∠G(j10) = -arctan(0.1×10) = -arctan(1) = -45°

Stability margin (Gain Margin, Phase Margin):
For closed-loop stability with proportional control:
Phase margin = 180° - ∠G(jωc) > 45° (typical requirement)
Gain margin = 1 / |G(jωp)| > 2 (6 dB) (typical requirement)
```

#### Nyquist Stability Criterion

For closed-loop system $T(s) = \frac{C(s)G(s)}{1 + C(s)G(s)}$ to be stable:

The Nyquist plot of $L(s) = C(s)G(s)$ (open-loop) must encircle the point $-1 + j0$ zero times in the clockwise direction.

```matlab
% Open-loop transfer function
L = C * G;

% Nyquist plot
nyquist(L)
grid on
xlabel('Real')
ylabel('Imaginary')

% Stability: curve doesn't encircle (-1, 0)
```

#### Simulink for Model-Based Design

```
Simulink blocks for embedded systems:

┌─────────────┐
│ Step Input  │ → 1 V at t=0 (reference)
└──────┬──────┘
       │
       ├─ Subtractor ────┬─ Proportional Gain (Kp)
       │                 │
       ├─ Motor Model ───┤ → Integral Block
       │                 │
       ├─ Feedback ──────┘
       │
       └─ Scope (displays output)

C code generation (target: embedded):
1. Discretize continuous system
2. Generate C code from Simulink blocks
3. Deploy to microcontroller
```

#### Code Generation Workflow for Embedded Targets

```matlab
% Define continuous controller
Gc = tf(10, [0.1 1]);

% Discretize for digital implementation
Ts = 0.001;  % 1 ms sample time
Gd = c2d(Gc, Ts, 'zoh');
% Gd(z) = (discrete transfer function)

% Embedded Coder generates C code
% Output: filter_coeff.h (for fixed-point implementation)
% - Numerator coefficients
% - Denominator coefficients
% - Quantization format (Q15, Q31 fixed-point)

% Generated C function:
% int32_t motor_controller(int32_t error_in) {
%   static int32_t state = 0;
%   int32_t output;
%   output = (error_in * b[0] + state) >> Q;
%   state = (error_in * b[1] - output * a[1]) >> Q;
%   return output;
% }
```

**Fixed-point quantization for embedded**:

```
Fixed-point representation Q format:
- Q15: 1 sign bit + 14 integer + 15 fractional = 16-bit
- Range: -1.0 to (1 - 2^-15) ≈ 0.99997
- Resolution: 2^-15 ≈ 30.5 μV

Coefficient storage:
Kp = 2.5 → Q15 representation
  = 2.5 × 2^15 = 81920 (0x14000 in hex)

Multiplication and scaling:
output = (Kp_q15 × error) >> 15
  = (81920 × error) >> 15
  Recovers correct scaling
```

---

This comprehensive section covers all key development tools with emphasis on ArduinoCore architecture, including detailed explanations, formulas, and practical examples throughout.

---

## See Also

- [[Circuit Design Fundamentals]]
- [[Signal Integrity and EMI-EMC Fundamentals]]
- [[MATLAB-Simulink Model-Based Design]]
- [[Hardware Tools]]

