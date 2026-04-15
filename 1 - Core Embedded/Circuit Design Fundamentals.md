---
title: "Circuit Design Fundamentals"
aliases:
  - "Circuit Design"
tags:
  - hardware
  - circuit-design
  - kirchhoff
  - thevenin
  - pcb
created: 2026-04-14
---


## 1.5 Circuit Design Fundamentals

### PCB Schematic Reading and Interpretation

A well-designed schematic is the foundation of any embedded system. Understanding schematic conventions enables rapid design iteration and debugging.

#### Schematic Symbols and Net Naming

Each component has a standard symbol with reference designator and value:
- **U1, U2, ...:** Integrated circuits (microcontrollers, op-amps, voltage regulators)
- **R1, R2, ...:** Resistors (with value in ohms: 1k = 1 kΩ, 10k = 10 kΩ)
- **C1, C2, ...:** Capacitors (with value in microfarads or nanofarads)
- **L1, L2, ...:** Inductors
- **D1, D2, ...:** Diodes
- **Q1, Q2, ...:** Transistors

**Net Naming:**

Nets (connections) are labeled for clarity rather than drawing physical wires across the page:

```
Schematic fragment:
    
    +3.3V
      │
      ├─[10k Ω]─┬───────────────┐
      │          │                │
      ├─[Button] ├─→ [Net: GPIO_A] (Goes to pin A on MCU)
      │          │
     GND        GND

GPIO_A appears elsewhere: connected to GPIO pin A of microcontroller
```

**Hierarchical Design:**

Complex systems divide into functional blocks with hierarchical organization:

```
Power Distribution (Page 1)
├── Input: 5V USB
├── 3.3V LDO Regulator
└── Power Rails

Microcontroller (Page 2)
├── MCU Core with Reset/Clock
├── GPIO Connections
└── Bypass Capacitors

Peripheral Circuits (Pages 3+)
├── UART Interface
├── SPI Device Driver
└── Sensor Interface
```

Cross-references between pages use net names: `GPIO_A` on Page 2 connects to `GPIO_A` on Page 3 without physical wires.

### Component Selection and Derating

Component selection requires understanding electrical ratings and derating for reliability.

#### Derating Curves and Reliability

Manufacturers provide derating curves showing how performance changes with temperature, voltage, or current stress.

**Power Dissipation Derating:**

For a linear voltage regulator rated 1 A at 25°C with thermal resistance $\theta_{JA} = 150$ °C/W:

$$P_{\text{max}} = \frac{T_{\text{max}} - T_{\text{ambient}}}{\theta_{JA}}$$

At 85°C ambient:
$$P_{\text{max}} = \frac{125°C - 85°C}{150°C/W} = \frac{40°C}{150°C/W} = 0.267 \text{ W}$$

Current capability:
$$I_{\text{max}} = \frac{P_{\text{max}}}{V_{\text{out}}} = \frac{0.267W}{3.3V} = 81 \text{ mA}$$

For reliable operation, specify 50% derating:
$$I_{\text{design}} = 0.5 \times 81 \text{ mA} = 40.5 \text{ mA}$$

**Capacitor Voltage Derating:**

Electrolytic capacitors degrade with voltage and temperature. A capacitor rated 50V at 25°C should not operate above:

$$V_{\text{operating}} = 0.6 \times V_{\text{rated}} = 0.6 \times 50V = 30V$$

**Resistor Power Derating:**

A 1/4 W resistor at 25°C can dissipate 0.25 W. At 100°C, power must be reduced to:

$$P_{\text{100°C}} = P_{\text{25°C}} \times \frac{T_{\text{max}} - T_{\text{operating}}}{T_{\text{max}} - T_{\text{ambient}}}$$

For a resistor in a 100°C environment (typical electronic enclosure):
$$P_{\text{100°C}} = 0.25W \times \frac{150°C - 100°C}{150°C - 25°C} = 0.25W \times 0.4 = 0.1W$$

Design using resistors no larger than 1/8 W at this temperature.

### Kirchhoff's Laws and Basic Circuit Analysis

**Kirchhoff's Voltage Law (KVL):** The sum of voltages around a closed loop equals zero:

$$\sum V = 0 \quad \text{around any closed loop}$$

**Example: LED Resistor Calculation**

A red LED (forward voltage $V_F = 2V$, max current $I_F = 20$ mA) is powered by a 5V supply:

$$V_{5V} - V_R - V_F = 0$$
$$5V - V_R - 2V = 0$$
$$V_R = 3V$$

Resistor value:
$$R = \frac{V_R}{I_F} = \frac{3V}{0.020A} = 150Ω$$

Standard value: **150 Ω or 180 Ω** (slightly reduced brightness with safety margin)

**Kirchhoff's Current Law (KCL):** The sum of currents into a node equals the sum of currents leaving:

$$\sum I_{\text{in}} = \sum I_{\text{out}}$$

**Example: Power Supply Current Budgeting**

A circuit has three loads:
- Microcontroller: $I_1 = 50$ mA
- SPI Flash: $I_2 = 30$ mA (during read)
- Sensor Amplifier: $I_3 = 10$ mA

Total supply current:
$$I_{\text{supply}} = I_1 + I_2 + I_3 = 50 + 30 + 10 = 90 \text{ mA}$$

If simultaneous operation occurs, a 500 mA supply provides 5.6× safety margin.

### Thevenin and Norton Equivalents

**Thevenin's Theorem** simplifies circuits by replacing complex networks with an equivalent voltage source and series resistance:

$$V_{\text{Th}} = V_{\text{OC (open circuit voltage)}}$$
$$R_{\text{Th}} = R_{\text{OC (open circuit resistance, sources zeroed)}}$$

**Worked Example: Voltage Divider Thevenin Equivalent**

```
    +5V
     │
    [10kΩ]
     ├──────→ A (load connection point)
    [20kΩ]
     │
    GND
```

Open-circuit voltage (no load):
$$V_{\text{Th}} = 5V \times \frac{20k}{10k + 20k} = 5V \times \frac{20k}{30k} = \frac{10V}{3} \approx 3.33V$$

Thevenin resistance (voltage sources shorted):
$$R_{\text{Th}} = 10k \parallel 20k = \frac{10k \times 20k}{10k + 20k} = \frac{200k}{30k} = 6.67kΩ$$

**When loaded with 10 kΩ:**

Using Thevenin equivalent:
$$V_A = 3.33V \times \frac{10k}{6.67k + 10k} = 3.33V \times 0.6 = 2.0V$$

**Norton Equivalent** replaces the circuit with a current source and parallel resistance:

$$I_{\text{Norton}} = \frac{V_{\text{Th}}}{R_{\text{Th}}} = \frac{3.33V}{6.67kΩ} = 0.5 \text{ mA}$$
$$R_{\text{Norton}} = R_{\text{Th}} = 6.67kΩ$$

Both represent the same circuit behavior at the load terminals.

### Power Management and Efficiency

Power management is critical for battery-powered embedded systems. Understanding efficiency and dropout voltage enables optimal design.

#### LDO (Low Drop-Out) Regulator Efficiency

A **Low Drop-Out regulator** is a linear voltage regulator with low minimum voltage differential between input and output:

$$\eta = \frac{P_{\text{out}}}{P_{\text{in}}} \times 100\%$$

where:
$$P_{\text{in}} = V_{\text{in}} \times I_{\text{in}}$$
$$P_{\text{out}} = V_{\text{out}} \times I_{\text{load}}$$

**Example: 5V to 3.3V LDO with 500 mA load**

Assuming quiescent current $I_Q = 5$ mA:

$$I_{\text{in}} = I_{\text{load}} + I_Q = 500 + 5 = 505 \text{ mA}$$
$$P_{\text{in}} = 5V \times 0.505A = 2.525W$$
$$P_{\text{out}} = 3.3V \times 0.5A = 1.65W$$
$$\eta = \frac{1.65W}{2.525W} \times 100\% = 65.3\%$$

**Efficiency vs. Load Current:**

$$\eta = \frac{V_{\text{out}} \times I_{\text{load}}}{V_{\text{in}} \times (I_{\text{load}} + I_Q)} = \frac{V_{\text{out}}}{V_{\text{in}}} \times \frac{1}{1 + \frac{I_Q}{I_{\text{load}}}}$$

As load current increases, the term $\frac{I_Q}{I_{\text{load}}}$ decreases, approaching $\frac{V_{\text{out}}}{V_{\text{in}}}$ efficiency at very high loads.

**Dropout Voltage:**

The dropout voltage $V_{\text{dropout}}$ is the minimum differential between input and output for regulation:

$$V_{\text{in, min}} = V_{\text{out}} + V_{\text{dropout}}$$

For a 3.3V LDO with 200 mV dropout at rated load:
$$V_{\text{in, min}} = 3.3V + 0.2V = 3.5V$$

Input voltage must stay above 3.5V to maintain 3.3V output.

#### Switching Regulator Efficiency

Switching regulators achieve higher efficiency than LDOs by using PWM switching:

$$\eta_{\text{switching}} = \frac{V_{\text{out}} \times I_{\text{load}}}{V_{\text{in}} \times I_{\text{in}}} \times 100\%$$

Typical efficiencies: 85-95% (vs. 50-70% for linear regulators).

**Buck Regulator (Step-Down) Ideal Efficiency:**

Assuming 100% switching efficiency (ideal diode, zero on-resistance):

$$\eta = \frac{V_{\text{out}}}{V_{\text{in}}} = \frac{D}{1}$$

where $D$ is the duty cycle. For a 12V to 5V buck regulator:

$$D = \frac{V_{\text{out}}}{V_{\text{in}}} = \frac{5V}{12V} = 0.417 = 41.7\%$$
$$\eta_{\text{ideal}} = 41.7\%$$

In practice, losses from ESR, switching losses, and gate drive reduce this to ~85-90%.

**Boost Regulator (Step-Up) Output Formula:**

$$V_{\text{out}} = V_{\text{in}} \times \frac{1}{1-D}$$

For a 3.3V to 5V boost with ideal efficiency:

$$5V = 3.3V \times \frac{1}{1-D}$$
$$1-D = \frac{3.3V}{5V} = 0.66$$
$$D = 0.34 = 34\%$$

Inductor current ripple (critical for noise):

$$\Delta I_L = \frac{V_{\text{in}} \times D}{L \times f_{\text{sw}}}$$

For $V_{\text{in}} = 3.3V$, $D = 0.34$, $L = 10$ µH, $f_{\text{sw}} = 1$ MHz:

$$\Delta I_L = \frac{3.3V \times 0.34}{10µH \times 1MHz} = \frac{1.122}{10} = 112 \text{ mA}$$

Switching noise specification: $\Delta I_L < 0.2 \times I_{\text{load}}$ (typical).

```cpp
// Arduino power management example
#include <avr/power.h>  // For ATmega328P

void setup() {
    Serial.begin(115200);
    
    // Disable unused peripherals to reduce quiescent current
    power_spi_disable();      // Disable SPI module (~3 mA saved)
    power_timer1_disable();   // Disable Timer1 (~0.5 mA saved)
    power_timer2_disable();   // Disable Timer2 (~0.5 mA saved)
    power_twi_disable();      // Disable I2C (~0.5 mA saved)
    
    // Reduce clock frequency for lower power
    clock_prescale_set(clock_div_2);  // 8 MHz → 4 MHz
}

void loop() {
    // Read sensor with low power
    uint16_t value = analogRead(A0);
    Serial.println(value);
    
    // Enter power-down sleep mode
    set_sleep_mode(SLEEP_MODE_PWR_DOWN);
    sleep_enable();
    sleep_cpu();  // CPU halts; wakes on interrupt
    sleep_disable();
    
    delay(1000);
}
```

---

This comprehensive treatment provides embedded engineers with the theoretical foundation, practical formulas, and working code examples necessary to design, analyze, and optimize embedded systems across platforms from microcontrollers to advanced SoCs.

---

agentId: a13f2b4dfee33cb56 (use SendMessage with to: 'a13f2b4dfee33cb56' to continue this agent)
<usage>total_tokens: 79722
tool_uses: 0
duration_ms: 137859</usage>

---

## See Also

- [[MOSFET and Gate Drivers]]
- [[H-Bridge Design]]
- [[Signal Integrity and EMI-EMC Fundamentals]]
- [[Design Tools]]
- [[Design for Manufacturing and Test]]

