---
title: "UART Protocol"
aliases:
  - "UART"
  - "Serial"
tags:
  - protocol
  - uart
  - serial
  - baud-rate
  - board-level
created: 2026-04-14
---

## 5.6 UART (Universal Asynchronous Receiver/Transmitter) Protocol

### 5.6.1 Fundamental Theory

UART (Universal Asynchronous Receiver/Transmitter) is a **serial, asynchronous communication protocol** using a single TX (transmit) line and RX (receive) line. Unlike synchronous protocols (I²C, SPI), UART has **no shared clock line**; instead, both transmitter and receiver must independently agree on the baud rate (bits per second) and frame format beforehand.

The term "asynchronous" means data can be sent at any time; there is no continuous clock signal. Instead, each transmitted frame begins with a START bit (transition from idle HIGH to LOW) that signals the receiver to begin sampling. The receiver uses its own clock to sample the incoming signal at the expected bit times.

**Simplex vs Half-Duplex**:
- **Simplex**: One-direction only (not common for UART)
- **Half-duplex**: Two-way but not simultaneously
- **Full-duplex**: Two-way simultaneously (typical UART with separate TX and RX lines)

In full-duplex UART, the transmitter on device A drives its TX line (connected to the RX line of device B), while device B simultaneously transmits on its own TX line (connected to device A's RX). Both devices receive and transmit independently.

### 5.6.2 Baud Rate and Bit Timing

**Baud Rate Definition**:
$$\text{Baud Rate (bits/sec)} = \frac{1}{T_{bit}}$$

where $T_{bit}$ is the duration of one bit cell.

Common baud rates: 9600, 19200, 38400, 57600, 115200, 230400, 460800, 921600.

**Clock Accuracy Requirement**: Both devices must have clocks within ±2% of the nominal baud rate over a 10-bit frame (1 START + 8 DATA + 1 STOP) to reliably detect bit transitions. The total acceptable error is approximately ±5% per the RS-232 standard, but ±2% ensures comfortable margin.

$$\text{Frequency Error (\%)} = \frac{|f_{actual} - f_{desired}|}{f_{desired}} \times 100\%$$

For a 115200 baud link with a master clock of 16 MHz:
$$f_{desired} = 115200 \text{ bits/sec}$$
$$T_{bit} = \frac{1}{115200} = 8.68 \text{ µs}$$

**UBRR Calculation for AVR Microcontrollers** (UART with 16× oversampling):

The AVR UART uses a 16-bit baud rate register (UBRR) and 16× oversampling. The baud rate is:
$$\text{Baud} = \frac{f_{osc}}{16(UBRR + 1)}$$

Solving for UBRR:
$$UBRR = \frac{f_{osc}}{16 \times \text{Baud}} - 1$$

For $f_{osc} = 16$ MHz and Baud = 115200:
$$UBRR = \frac{16 \times 10^6}{16 \times 115200} - 1 = \frac{1000000}{1843200} - 1 = 8.68 - 1 = 7.68$$

The nearest integer is UBRR = 8 (or 0x08).

Actual baud rate achieved:
$$\text{Baud}_{actual} = \frac{16 \times 10^6}{16 \times (8 + 1)} = \frac{16 \times 10^6}{144} = 111,111 \text{ bits/sec}$$

Error:
$$\text{Error} = \frac{|111,111 - 115,200|}{115,200} \times 100\% = \frac{4,089}{115,200} \times 100\% = 3.55\%$$

This error is acceptable (< 5%) but marginal. A 16 MHz clock with 115200 baud is right at the edge; 14.7456 MHz (UART-optimized) crystals exist to reduce error.

### 5.6.3 Frame Structure

Each UART frame consists of:

1. **IDLE (HIGH)**: Line idles HIGH when no transmission
2. **START (LOW)**: Transmitter pulls LOW for one bit time (signals frame start)
3. **DATA Bits** (8, 7, or 9 bits): User data, LSB first
4. **PARITY** (optional): Error detection bit
5. **STOP** (1 or 2 bits HIGH): Returns line to HIGH; provides inter-frame gap

**Total Frame Duration**:
$$T_{frame} = (1_{START} + N_{DATA} + P_{PARITY} + N_{STOP}) \times T_{bit}$$

For 8 data bits, no parity, 1 stop bit:
$$T_{frame} = (1 + 8 + 0 + 1) \times 8.68 \text{ µs} = 86.8 \text{ µs}$$

**ASCII Timing Diagram** (8 data bits, no parity, 1 stop bit at 115200 baud):

```
Voltage:
3.3V  ├──────────────┐
      │              │
      │              │
0V    └──────────────┘
   Idle  START  D0-D7  STOP   (Idle)

      ├─ T_bit ─┤  (8.68 µs)

Bit:     Start   0  1  2  3  4  5  6  7   Stop
         └───┘┌──┐┌─ ... ─┐┌──┐
Timing:  ╲___/╲  ╱╲       ╱╲  ╱
         │<1>│<2>│<3  ... >│<9>│<10>
         
All bits sampled at bit center (≈ 0.5 × T_bit from start of bit)
with 16× oversampling, actual sample point is tick 8 of the oversampling clock
```

If transmitting 0xA5 (binary 10100101, LSB first → 10100101):
```
Frame: [IDLE] [START=0] [1] [0] [1] [0] [0] [1] [0] [1] [STOP=1]
        └─HIGH─┴─0──┴─1──┴─0──┴─1──┴─0──┴─0──┴─1──┴─0──┴─1──┴─HIGH─
```

### 5.6.4 Parity Bit

Parity is an optional error-detection mechanism using a single bit.

**Even Parity**: The parity bit is set such that the total count of 1s (data + parity) is EVEN.
$$P = D_0 \oplus D_1 \oplus D_2 \oplus D_3 \oplus D_4 \oplus D_5 \oplus D_6 \oplus D_7$$

Example: Data = 0xA5 = 10100101 has four 1s (even). P = 0 (parity bit = 0 keeps count even).
Data = 0xA4 = 10100100 has three 1s (odd). P = 1 (parity bit = 1 makes count even).

**Odd Parity**: Parity bit set to make total 1s ODD (complement of even parity).

**No Parity**: Many modern systems omit parity (relies on higher-layer checksums or real-time retransmission).

Parity detects single-bit errors but is limited; two bit errors can cancel out and go undetected. Modern systems often use CRC or Hamming codes instead.

### 5.6.5 Oversampling and Noise Immunity

UART receivers use **16× oversampling** to improve noise immunity. The receiver clock runs at $16 \times \text{Baud}$. For each incoming bit, 16 samples are collected, and a majority vote (sampling at ticks 8, 9, 10 and selecting the majority bit value) determines the final bit value.

**Sampling Diagram**:

```
Bit time:    ├──────────────────────────────────────────────┤
Oversample:  0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15

Signal:      HIGH──────────┐
                           │
             LOW ──────────┘
                           
Vote point:              8  9  10  (majority decides final value)
                         └──┬──┘
```

A spike or noise at tick 3-4 (outside the voting window) is rejected. Noise must persist through ticks 8, 9, and 10 to corrupt a bit, making the system robust against common noise.

### 5.6.6 Flow Control

**Hardware Flow Control (RTS/CTS)**:
- **RTS** (Request To Send): Output from the sender (connected to receiver's CTS), asserted (LOW) when ready to transmit
- **CTS** (Clear To Send): Input to the sender, checked before transmission; if LOW, transmitter can send

RTS/CTS is full-duplex; each direction has independent control:
```
Device A TX ──┐      ┌─── Device B RX
Device A RX ──┤      ├─── Device B TX
Device A RTS ─┤      ├─── Device B CTS
Device A CTS ─┴──────┴─ Device B RTS
```

When Device B's receive buffer fills, it de-asserts RTS (drives HIGH), signaling Device A to stop transmitting. When Device B processes data and frees buffer space, it re-asserts RTS (drives LOW) to resume.

**Software Flow Control (XON/XOFF)**:
- **XON** (0x11, Ctrl+Q): Resume transmission
- **XOFF** (0x13, Ctrl+S): Pause transmission

These are transmitted as data; when received, the local stack processes them and adjusts sending behavior. Simpler but less reliable than RTS/CTS (flow control characters can be mistaken for data if 8-bit binary is transmitted).

### 5.6.7 FIFO Buffers

Most modern UARTs include transmit (TX) and receive (RX) FIFO buffers to prevent data loss during high-speed transfers.

**FIFO Depth**: Typically 16 or 64 bytes per FIFO. A deep FIFO allows the CPU time to process incoming data or generate outgoing data without losing characters.

**Overflow**: If the RX FIFO fills completely and another character arrives before the CPU drains the buffer, an overflow error is generated. ISR-driven reception minimizes overflow risk.

**Trigger Levels**: Many UARTs support programmable FIFO trigger levels (e.g., interrupt when FIFO reaches 8 characters) to balance interrupt frequency and latency.

### 5.6.8 Baud Rate Error Analysis: Worked Example

**Scenario**: 9600 baud on an 8 MHz crystal.

$$UBRR = \frac{8 \times 10^6}{16 \times 9600} - 1 = \frac{500000}{153600} - 1 = 3.255 - 1 = 2.255$$

Rounding to UBRR = 2:
$$\text{Baud}_{actual} = \frac{8 \times 10^6}{16 \times (2 + 1)} = \frac{8 \times 10^6}{48} = 166,666.67 \text{ bits/sec}$$

This is wildly wrong! Let's recalculate: with UBRR=51 (typical for 8MHz @ 9600):
$$\text{Baud}_{actual} = \frac{8 \times 10^6}{16 \times (51 + 1)} = \frac{8 \times 10^6}{832} = 9615.4 \text{ bits/sec}$$

Error:
$$\text{Error} = \frac{|9615.4 - 9600|}{9600} \times 100\% = \frac{15.4}{9600} \times 100\% = 0.16\%$$

This is excellent (well below ±2% threshold).

### 5.6.9 ArduinoCore Serial Implementation

```cpp
void setup() {
  Serial.begin(115200);  // Initialize UART at 115200 baud
  // Arduino Uno: TX=pin 1, RX=pin 0
  // Baud rate is set in UBRR automatically
  
  Serial.println("Serial initialized");
}

void loop() {
  // Write string to serial
  Serial.print("Counter: ");
  Serial.println(millis());
  
  // Check if data available and read
  if (Serial.available()) {
    char c = Serial.read();
    Serial.print("Received: ");
    Serial.println(c);
  }
  
  delay(1000);
}
```

**Command Parser with Serial Input**:

```cpp
#define BUFFER_SIZE 64
char rx_buffer[BUFFER_SIZE];
uint8_t rx_index = 0;

void setup() {
  Serial.begin(115200);
  Serial.println("Ready for commands. Type 'help' for list.");
}

void loop() {
  // Read incoming characters
  while (Serial.available()) {
    char c = Serial.read();
    
    if (c == '\r' || c == '\n') {
      if (rx_index > 0) {
        rx_buffer[rx_index] = '\0';  // Null terminate
        process_command(rx_buffer);
        rx_index = 0;
      }
    } else if (rx_index < BUFFER_SIZE - 1) {
      rx_buffer[rx_index++] = c;
    }
  }
}

void process_command(const char *cmd) {
  Serial.print("CMD: ");
  Serial.println(cmd);
  
  if (strcmp(cmd, "help") == 0) {
    Serial.println("Commands: help, temp, status");
  } else if (strcmp(cmd, "temp") == 0) {
    float temp = readTemperature();
    Serial.print("Temperature: ");
    Serial.println(temp);
  } else if (strcmp(cmd, "status") == 0) {
    Serial.println("Status: OK");
  } else {
    Serial.println("Unknown command");
  }
}

float readTemperature() {
  // Placeholder
  return 25.0;
}
```

**SoftwareSerial for Secondary UART**:

Some AVR chips have only one hardware UART. SoftwareSerial provides a GPIO-based UART (software-only), useful for communicating with multiple serial devices:

```cpp
#include <SoftwareSerial.h>

// RX on pin 10, TX on pin 11
SoftwareSerial softSerial(10, 11);

void setup() {
  Serial.begin(115200);        // Hardware UART to PC
  softSerial.begin(9600);      // Software UART to GPS module
  
  Serial.println("Dual UART ready");
}

void loop() {
  // Read from hardware UART
  if (Serial.available()) {
    char c = Serial.read();
    softSerial.write(c);  // Forward to software UART
  }
  
  // Read from software UART
  if (softSerial.available()) {
    char c = softSerial.read();
    Serial.write(c);  // Forward to hardware UART
  }
}
```

### 5.6.10 RS-232 vs TTL UART

**TTL UART** (Transistor-Transistor Logic):
- Voltage levels: HIGH = 3.3V or 5V, LOW = 0V
- Short range (< 10m typical, up to 15m with quality cable)
- No level shifting needed for microcontroller-to-microcontroller links
- Arduino Uno/Nano boards have TTL-level UART on pins 0 (RX) and 1 (TX)

**RS-232 UART** (EIA-232):
- Voltage levels: HIGH = -3V to -15V, LOW = +3V to +15V (inverted from logic)
- Long range (up to 15m at lower speeds, 50m possible)
- Requires level converter (MAX232, MAX3232, etc.)
- Specified for legacy industrial and telecommunications equipment

**Level Converter Example** (5V to 3.3V):

A simple resistor divider can convert 5V logic to 3.3V:
```
5V Logic ────[10kΩ]────┬──── 3.3V Logic
                      │
                    [10kΩ]
                      │
                     GND
```

Output voltage: $V_{out} = V_{in} \times \frac{10k}{10k + 10k} = V_{in} \times 0.5$

5V input becomes 2.5V (valid HIGH for 3.3V CMOS). However, this only works one-way (5V to 3.3V). For bidirectional communication, a dedicated level shifter IC (BSS138, TXB0104, etc.) is required.

### 5.6.11 Common Issues and Debugging

**Baud Rate Mismatch**: Most common problem. If received characters appear as garbage, verify both ends are set to the same baud rate.

**Incorrect UBRR Configuration**: Leads to clock frequency errors > ±2%, causing bit misalignment.

**RX Buffer Overflow**: If data arrives faster than the ISR can drain the buffer, characters are lost. Solutions:
- Increase baud rate if possible (reduce bit time)
- Implement RTS/CTS flow control
- Use DMA for reception
- Use a faster microcontroller

**Frame Errors**: When the UART detects a STOP bit in the wrong state (LOW instead of HIGH), it sets the frame error flag. Causes:
- Baud rate mismatch
- Electrical noise
- TX/RX short circuit

**Parity Errors**: Detected by hardware if enabled. Indicates a single-bit corruption in that frame.

---

## See Also

- [[SPI Protocol]]
- [[I2C Protocol]]
- [[Industrial Protocols]]
- [[Microcontroller Platforms]]
- [[1-Wire Protocol]]

