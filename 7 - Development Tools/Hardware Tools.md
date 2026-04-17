---
title: "Hardware Tools"
aliases:
  - "Oscilloscope"
  - "Logic Analyzer"
tags:
  - tools
  - oscilloscope
  - logic-analyzer
  - multimeter
created: 2026-04-14
---

### Examples:

## 7.3 Hardware Tools

### **Oscilloscope**: Waveform Analysis & Bandwidth Fundamentals

An oscilloscope is the primary diagnostic tool for embedded systems. Understanding specifications and formulas is critical.

#### Bandwidth & Measurement Accuracy

The oscilloscope's analog bandwidth limits signal fidelity. Too low bandwidth introduces measurement error.

**Critical formula** - Bandwidth requirement for accurate amplitude measurement:

$$BW \geq 5 \times f_{signal}$$

Where:
- $BW$ = oscilloscope bandwidth (Hz)
- $f_{signal}$ = fundamental frequency of signal (Hz)

This ensures <2% amplitude error for sinusoidal signals. Example:

```
Measuring 100 kHz sine wave:
Required BW = 5 × 100 kHz = 500 kHz minimum
Acceptable scope: 1 MHz (sufficient)
Inadequate scope: 200 MHz (overkill for pure sine, but captures harmonics)
```

#### Sampling Rate & Nyquist Criterion

**Nyquist Sampling Theorem**:

$$f_{sample} \geq 2 \times BW$$

Where:
- $f_{sample}$ = oscilloscope sampling rate (Sa/s)
- $BW$ = signal bandwidth (Hz)

**Example - Logic analyzer capture**:

```
Capturing SPI clock @ 50 MHz (square wave):
Signal bandwidth ≈ 5 × 50 MHz = 250 MHz (includes harmonics)
Required sampling rate = 2 × 250 MHz = 500 MSa/s minimum

Real scope (1 GSa/s):
- Sufficient to capture 50 MHz SPI cleanly
- Can see edge transitions clearly
- Can detect timing violations
```

#### Rise Time & Scope Characteristics

The scope's rise time (10%-90%) determines edge resolution:

$$t_r = \frac{0.35}{BW}$$

Where:
- $t_r$ = rise time (seconds)
- $BW$ = oscilloscope bandwidth (Hz)

**Example - measuring PWM edge jitter**:

```
Measuring 10 MHz PWM with 5 ns edge jitter:
Required rise time ≤ 0.5 ns (10× signal jitter for visibility)
Required BW = 0.35 / 0.5e-9 = 700 MHz minimum

Scope specs:
- 100 MHz analog BW → t_r = 3.5 ns (inadequate, ~7× signal jitter)
- 500 MHz analog BW → t_r = 0.7 ns (adequate)
- 1 GHz analog BW → t_r = 0.35 ns (excellent)
```

#### Probe Impedance & Loading Effects

Standard oscilloscope probes use 10:1 attenuation with impedance model:

```
High impedance probe (10:1):
- Input impedance: 10 MΩ || 15 pF (parallel RC)
- Divider: R_probe = 9 MΩ, R_input = 1 MΩ
- Attenuation: (1M) / (1M + 9M) = 1/10 = -20 dB

Loading effect on circuit:
I_load = V_signal / Z_probe = V / 10MΩ
For 3.3V signal: I_load = 330 nA (acceptable on most circuits)

Critical for high-impedance nodes:
- Analog inputs (sensor readings)
- High-impedance sensors
- Phase-locked loops
```

**Probe compensation** (for reactive loading):

```
The 15 pF capacitance creates resonance:
f_resonance = 1 / (2π√(L_probe × C_scope))

Typical probe has 2-5 nH series inductance.
With 15 pF: f_res = 1/(2π√(3e-9 × 15e-12)) ≈ 4 GHz

At high frequencies, probe becomes capacitive:
Z_probe = -j/(2πfC) = -j/(2π × 1GHz × 15pF) ≈ -j10 Ω

This capacitive loading can cause:
- Phase shift on AC signals
- Measurement artifacts on fast edges
```

#### Trigger Modes & Protocol Decode

**Edge trigger** (fundamental):
```
Rising edge trigger at 1.5V:
- Captures when signal crosses threshold rising
- Useful for: clocks, state machine edges
```

**Pulse width trigger**:
```
Trigger on pulse width < 100 ns:
- Useful for: finding glitches, short pulses
- Common in: detecting EMI, hardware faults
```

**Protocol-specific triggers**:

| Protocol | Trigger Condition |
|---|---|
| UART | START bit (falling edge) or specific byte |
| SPI | Slave select + clock pattern |
| I2C | START (SDA↓ while SCL high) / STOP (SDA↑ while SCL high) |
| CAN | Frame ID matching, Error frame |

#### Protocol Decode: SPI Example

```
SPI capture and decode formula:
- Clock frequency: f_sck = 50 MHz
- Data per byte: 8 bits
- Bytes per transaction: 64

Bit duration: t_bit = 1/50MHz = 20 ns
Transaction duration: 64 bytes × 8 bits × 20 ns = 10.24 μs

Scope setup:
- Sampling rate: 500 MSa/s (20 samples per bit)
- Record length: 10 μs transaction × 100 transactions = 1 ms
- Memory depth: 1 ms × 500 MSa/s = 500k samples = 512 kB

Decoded view shows:
MOSI: 0xA5, 0x42, 0x3C, ...
MISO: 0x00, 0x5A, 0x7E, ...
```

---

### **Logic Analyzer**: Digital Timing & Protocol Decode

A logic analyzer captures digital signals with precise timing, ideal for protocol debugging.

#### Digital Capture & Timing Resolution

```
Logic analyzer specifications:
- Sample rate: 100 MHz (50 MSa/s, 100 MSa/s, 1 GSa/s common)
- Channels: 8, 16, 32 channels typical
- Memory depth: 1M, 10M, 100M samples

Timing resolution = 1 / sample_rate
Example: 100 MSa/s → timing resolution = 10 ns
```

#### Protocol Decode: I2C Setup

```
I2C capture requirements:
- Clock frequency: 100 kHz (standard mode)
- Bit duration: 1/100kHz = 10 μs
- Sample rate: 1 MSa/s sufficient (100 samples per bit)

Address detection formula:
START bit: SDA falling while SCL high
7-bit address: 0xA5 = 10100101 binary
With ACK bit, R/W bit = 9 bits total + START/STOP

Data capture:
START → ADDR[7:0] → R/W → ACK → DATA[7:0] → ACK → ... → STOP
   1μs    70 μs        10μs  10μs    80 μs   10μs      1 μs

Total transaction for 32 bytes: ~2.5 ms
Memory needed: 2.5 ms × 1 MSa/s = 2.5k samples
```

#### SPI Mode & CPOL/CPHA

SPI has 4 modes defined by clock polarity (CPOL) and phase (CPHA):

| Mode | CPOL | CPHA | Clock Idle | Capture Edge |
|---|---|---|---|---|
| 0 | 0 | 0 | LOW | Rising |
| 1 | 0 | 1 | LOW | Falling |
| 2 | 1 | 0 | HIGH | Falling |
| 3 | 1 | 1 | HIGH | Rising |

**Timing diagram for Mode 0 (CPOL=0, CPHA=0)**:

```
SCK:  ________┌─┐___┌─┐___┌─┐___┌─┐_
              │ │   │ │   │ │   │ │
             └─┘───└─┘───└─┘───└─┘
             
MOSI:  ────┬──X─D7─X──X─D6─X──...
            │      ↑      ↑
            └──────┴──────┴──── Master outputs before rising edge
            
MISO:  ────┬──────X─D7─X──X─D6─X
            │         ↑      ↑
            └─────────┴──────┴──── Slave data valid on rising edge

Timing:
- Master provides MOSI data stable 100 ns before rising edge
- Slave provides MISO data stable 100 ns after rising edge
- Setup time: 100 ns (data stable before clock)
- Hold time: 100 ns (data valid after clock)
```

#### UART Baud Rate Auto-Detection

Logic analyzer can measure actual baud rate from bit timing:

```
UART bitrate detection:
- Send known byte: 0x55 (alternating bits) = 01010101
- Measure bit duration: t_bit measured
- Actual baud rate = 1 / t_bit

START    10101010    STOP
 1        8 bits       1       = 10 total bits

Example capture:
START edge → bit 0 → bit 1 → ... → STOP
 0 μs       104 μs  208 μs      1040 μs (10 bits)

Bit duration = 1040 μs / 10 = 104 μs
Baud rate = 1 / 104 μs ≈ 9,615 baud ≈ 9600 (standard)
```

#### Timing Analysis: Setup & Hold Violations

Logic analyzer detects timing violations critical for digital system stability.

**Setup time** - data must be stable BEFORE clock edge:

$$t_{setup} = t_{data\_stable} - t_{clock\_edge}$$

Must satisfy: $t_{setup} \geq t_{setup\_min}$ (chip datasheet)

**Hold time** - data must remain stable AFTER clock edge:

$$t_{hold} = t_{data\_change} - t_{clock\_edge}$$

Must satisfy: $t_{hold} \geq t_{hold\_min}$ (chip datasheet)

**Example - I2C SDA setup/hold on SCL low-to-high transition**:

```
I2C timing spec (100 kHz mode):
- Setup time minimum: 100 ns
- Hold time minimum: 100 ns

Captured waveform:
SCL:   LOW ───────┐__HIGH__┌─ LOW
                  ↑         ↑
SDA:   ───┬───────X___HIGH__X── (data change at slave)
          │       ↑    ↑    ↑
Time:     0      80ns 200ns 220ns

Setup time = 80 ns (DATA changes BEFORE SCL) → VIOLATION! < 100 ns min
Hold time = 20 ns (DATA changes AFTER SCL) → VIOLATION! < 100 ns min

Root cause: Slave is pulling SDA high too slowly (weak pull-up resistor)
Solution: Increase pull-up resistor value (reduce to increase charge current)
```

#### Sampling Depth vs Duration Trade-off

```
Logic analyzer memory constraint:
Total_samples = sampling_rate × capture_duration
Memory_depth = Total_samples × bits_per_sample / 8

Example 1 - High speed, short capture:
- Sampling rate: 1 GSa/s
- Memory: 1 MB
- Capture duration = 1MB / 1GSa/s = 8 ms
- Resolution: 1 ns (very detailed, short window)

Example 2 - Lower speed, longer capture:
- Sampling rate: 100 MSa/s
- Memory: 1 MB
- Capture duration = 1MB / 100MSa/s = 80 ms
- Resolution: 10 ns (less detailed, 10× longer window)

Best practice:
For protocol debugging: use timing resolution ≥ 10× faster than
  signal edge rate. I2C @ 100 kHz → 100 ns edges → use ≥ 10 MSa/s
For edge jitter measurement: use timing resolution ≥ 100× faster than
  jitter magnitude. 5 ns jitter → use ≥ 500 MSa/s
```

#### PulseView: Open-Source Logic Analyzer Software

PulseView is a cross-platform (Windows, Linux, macOS), open-source logic analyzer GUI that supports cheap 8-channel USB FPGA analyzers via the libsigrok library.

**Hardware Requirements:**

- **USB Logic Analyzer:** FPGA-based, 8 channels, typically ~$30 (e.g., Saleae Logic clones)
- **Firmware:** fx2LAFw (Cypress FX2 firmware for USB analyzers)
- **Maximum sampling rate:** 24 MHz (at 8 channels)
- **Memory:** Typically 256 KB on-device (captures ~10 ms @ 24 MHz)

**Supported Protocol Decoders:**

PulseView includes built-in decoders for:
- **UART:** Baud rate auto-detection, parity checking
- **I2C:** Address/R-W bit extraction, ACK/NACK detection
- **SPI:** Mode (CPOL/CPHA) handling, byte-level view
- **CAN:** Frame ID, DLC, data payload parsing
- **Modbus:** RTU frame detection, function code identification

**Setup Instructions:**

**Windows:**
1. Install PulseView (binary download from sigrok.org)
2. Plug in USB analyzer
3. Use **Zadig** tool to assign WinUSB driver to the analyzer
   - Download Zadig from zadig.akeo.ie
   - Select USB analyzer → Replace FTDI driver with WinUSB
4. Launch PulseView → Device → Scan for devices
5. Select analyzer and begin capture

**Linux:**
1. Install PulseView and sigrok library:
   ```bash
   sudo apt install pulseview sigrok
   ```
2. Configure udev rules for USB access (avoid needing sudo):
   ```bash
   sudo cp /usr/share/doc/sigrok/contrib/60-libsigrok.rules /etc/udev/rules.d/
   sudo udevadm control --reload
   ```
3. Replug analyzer and launch PulseView

**Practical Configuration Tips:**

- **Pre-trigger ratio (0–5%):** Capture 95% post-trigger data to see event context after trigger fires
- **Sampling rate selection:** Choose ≥ 5× signal bandwidth
  - UART @ 115.2 kbps: use ≥ 1 MSa/s
  - SPI @ 1 MHz: use ≥ 5 MSa/s
  - I2C @ 400 kHz: use ≥ 2 MSa/s
- **Protocol decode:** Enable decoder, select data signals (CLK, MOSI, MISO, CS for SPI), decoder automatically parses and annotates frames
- **Zoom/pan:** Mouse wheel zooms time-axis; drag horizontally to pan

**Example Capture: I2C with PulseView Decoder**

```
Sampling rate: 1 MSa/s
Duration: 100 ms
Decoded view:
  
[00 ms] START condition (SDA↓ while SCL high)
[10 µs] Address byte: 0x68 (MPU6050)
[20 µs] R/W: Write (0)
[30 µs] ACK from slave
[50 µs] Data byte: 0x3B (ACCEL_XOUT_H register)
[70 µs] ACK from slave
[90 µs] STOP condition (SDA↑ while SCL high)

Total transaction: ~100 µs
```

---

### **Multimeter**: Voltage, Current & True RMS Measurement

Modern digital multimeters (DMMs) provide accurate AC/DC measurements with important limitations.

#### True RMS Measurement Theory

AC voltage measurement requires computing the Root Mean Square (RMS):

$$V_{rms} = \sqrt{\frac{1}{T} \int_0^T v^2(t) \, dt}$$

Where:
- $T$ = period (seconds)
- $v(t)$ = instantaneous voltage (volts)

**For sinusoidal voltage** $v(t) = V_{peak} \sin(2\pi f t)$:

$$V_{rms} = \frac{V_{peak}}{\sqrt{2}} \approx 0.707 \times V_{peak}$$

**Non-sinusoidal signals** require averaging over integer periods (True RMS):

```
Multimeter RMS calculation (True RMS DMM):
1. Sample voltage at ≥100 samples per period
2. Square each sample: v²
3. Average the squares: mean(v²)
4. Take square root: √(mean(v²)) = RMS

Example: PWM signal (50% duty cycle)
Vmax = 5V, Vmin = 0V, 50% duty cycle

V_rms = √(0.5 × 5² + 0.5 × 0²) = √12.5 ≈ 3.54 V

If multimeter assumes sine wave: incorrectly reports
V_rms_wrong = 5 / √2 ≈ 3.54 V (coincidentally correct for this case!)

Different duty cycle (30%):
Actual: V_rms = √(0.3 × 5²) ≈ 2.74 V
Sine assumption: 5 / √2 ≈ 3.54 V (ERROR!)
```

#### Crest Factor & Signal Type Detection

**Crest Factor** (peak-to-RMS ratio) indicates signal shape:

$$CF = \frac{V_{peak}}{V_{rms}}$$

Common signals:

| Signal | CF Formula | CF Value |
|---|---|---|
| Sine wave | $\frac{1}{\sin(90°)} = 1 / 1$ | √2 ≈ 1.414 |
| Square wave | $\frac{Vpeak}{Vpeak}$ | 1.0 |
| Triangle wave | $\frac{Vpeak}{Vpeak/√3}$ | √3 ≈ 1.732 |
| PWM (50%) | $\sqrt{4}$ | 2.0 |
| Pulse (10% width) | $\frac{Vpeak}{Vpeak \times \sqrt{0.1}}$ ≈ 3.16 |

**Practical example - measuring noisy DC supply**:

```
DC supply with ripple:
Nominal: 12 V DC
Ripple: 50 mV peak-to-peak @ 100 kHz switching frequency

Reading on True RMS DMM:
V_rms = √(12² + (0.025)²) = √(144 + 0.000625) ≈ 12.0026 V

Crest factor = 0.025 / 0.0260 ≈ 0.96 (nearly square wave-like ripple)

Interpretation: Supply has ~0.3 mA of 100 kHz ripple current into load impedance
```

#### Measurement Categories (CAT I-IV)

Multimeters are rated for installation categories based on overvoltage protection:

| Category | Typical Use | Voltage Limit | Example |
|---|---|---|---|
| CAT I | Low voltage signals | 600 V | Logic circuits, audio equipment |
| CAT II | Equipment-level | 600 V | Appliance testing, bench |
| CAT III | Building distribution | 600 V | Wall outlets, breakers |
| CAT IV | Utility-level | 600 V | Service entrance, power lines |

**Overvoltage protection architecture**:

```
Multimeter input stage:

  ┌──[R]──┬──[Spark gap]──┬──[Zener diode]──┐
  │      │                 │                  │
Signal  └─────────────────────────────────────┤ ADC input
  │                                           │
  └───────────────────────────────────────────┤
                                              │
                                           GND

Protection mechanisms:
1. Series resistor: 1 MΩ limits fault current
2. Spark gap: Arcs over > 600V spike
3. Zener diode: Clamps to safe voltage (~6V) during transient

For CAT IV: additional protection
- Heavy duty spark gaps
- Higher zener voltage rating
- Surge suppressors on AC input
```

---

## See Also

- [[Signal Integrity and EMI-EMC Fundamentals]]
- [[PCBA Testing and Manufacturing]]
- [[Design Tools]]
- [[Design for Manufacturing and Test]]

