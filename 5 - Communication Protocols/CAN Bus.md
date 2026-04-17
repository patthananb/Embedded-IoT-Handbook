---
title: "CAN Bus"
aliases:
  - "Controller Area Network"
tags:
  - protocol
  - industrial
  - can-bus
created: 2026-04-17
---

# CAN Bus (Controller Area Network)

CAN is a robust, deterministic protocol designed for real-time automotive and industrial applications using differential signaling and collision-free arbitration.

**Physical Layer - Differential Signaling:**
- Two twisted pair lines: CAN_H and CAN_L
- Differential voltage: $V_{diff} = V_{CAN\_H} - V_{CAN\_L}$
- Dominant bit (0): $V_{diff} \approx 0V$ (drives bus to dominant state)
- Recessive bit (1): $V_{diff} \approx 2V$ (passive pull-ups dominate)
- Characteristic impedance: $Z_0 = 120\Omega$ (twisted pair)
- Termination resistors (120Ω) at bus ends prevent reflections

**Arbitration Mechanism (CSMA/CD+AMP):**

CAN uses Carrier Sense Multiple Access with Collision Detection and Arbitration on Message Priority:
- Messages prioritized by identifier value (lower = higher priority)
- Recessive bit loses to dominant bit in arbitration
- Arbitration continues bit-by-bit until one node backs off
- Non-destructive arbitration ensures no message loss

**Frame Structure:**

![[can-frame.png|520]]
*CAN base-format frame: SOF (1 bit) | Arbitration (11/29 bits) | Control (6 bits) | Data (0–8 bytes) | CRC (16 bits) | ACK (2 bits) | EOF (7 bits) | ITM (3 bits). (Image: Wikimedia Commons)*

**Bit Timing:**

$$\text{Baud Rate} = \frac{f_{osc}}{BRP \times (1 + TSEG1 + TSEG2)}$$

Where:
- $f_{osc}$ = oscillator frequency
- $BRP$ = Baud Rate Prescaler (1-1024)
- $TSEG1$ = Time segment 1 (phase 1 + phase 2)
- $TSEG2$ = Time segment 2 (phase 2)

Time quantum: $T_q = \frac{BRP}{f_{osc}}$

Sample point: $SP = \frac{1 + TSEG1}{1 + TSEG1 + TSEG2} \times 100\%$ (typically 75%)

**Worked Example - Bit Timing for 500 kbps with 16 MHz Oscillator:**

Given:
- Desired baud rate: 500 kbps
- Oscillator frequency: 16 MHz
- Target sample point: 75%

Step 1: Estimate total time quanta
$$T_q \times \text{Quanta} = \frac{f_{osc}}{\text{Baud Rate}} = \frac{16 \times 10^6}{500 \times 10^3} = 32 \text{ time quanta}$$

Step 2: Try BRP = 1 (standard setting)
$$T_q = \frac{1}{16 \times 10^6} = 62.5 \text{ ns}$$

Step 3: Calculate TSEG1 + TSEG2
$$1 + TSEG1 + TSEG2 = 32$$
$$TSEG1 + TSEG2 = 31$$

Step 4: Apply 75% sample point
$$SP = \frac{1 + TSEG1}{32} = 0.75$$
$$TSEG1 = 23, \quad TSEG2 = 8$$

**Verification:**
$$\text{Baud Rate} = \frac{16 \times 10^6}{1 \times (1 + 23 + 8)} = \frac{16 \times 10^6}{32} = 500 \text{ kbps} \checkmark$$

**Bit Stuffing Rule:**

After 5 consecutive identical bits, CAN automatically inserts a complement bit:
- Sequence: 1,1,1,1,1 → becomes 1,1,1,1,1,0,... (complement inserted)
- Effect on frame length: Maximum ~25% increase in transmitted bit count
- Example: 20-byte payload → ~200 bits nominal, up to ~250 bits with stuffing

**Bit Stuffing Algorithm:**
```
count = 0
last_bit = undefined
for each bit in frame:
    if bit == last_bit:
        count++
        if count == 5:
            insert (NOT bit)
            count = 0
    else:
        count = 1
    last_bit = bit
    transmit bit
```

**CAN FD (Flexible Data-rate):**

- Payload: up to 64 bytes (vs 8 in Classic CAN)
- Dual bit rate: Nominal bit rate for arbitration, faster rate for data phase
- DLC field (Data Length Code) allows non-standard sizes: 12, 16, 20, 24, 32, 48, 64 bytes
- Frame format:
  ```
  [SOF][Arbitration][Control][Data Phase (faster)][CRC][ACK][EOF]
  ```
- Bandwidth increase: ~3-5x depending on data rate ratio

**ArduinoCore Example - CAN Bus with MCP2515 (SPI-based CAN Controller):**

```cpp
#include <CAN.h>  // Arduino built-in or Seeed CAN library
#include <SPI.h>

// MCP2515 pinout: CS=10, MOSI=11, MISO=12, SCK=13
// INT connected to Arduino pin 2

#define CAN_CS_PIN 10
#define CAN_INT_PIN 2

void setup() {
  Serial.begin(115200);
  
  // Initialize CAN at 500 kbps (16 MHz oscillator)
  if (!CAN.begin(500E3)) {
    Serial.println("CAN initialization failed!");
    while (1);
  }
  
  Serial.println("CAN Bus Initialized at 500 kbps");
  
  // Optional: Set filter and mask
  // CAN.filter(0x100, 0x7FF);  // Accept only ID 0x100-0x1FF
  
  attachInterrupt(digitalPinToInterrupt(CAN_INT_PIN), canInterruptHandler, LOW);
}

void loop() {
  // Transmit a CAN frame every 100ms
  sendCANFrame();
  delay(100);
  
  // Check for received frames
  int packetSize = CAN.parsePacket();
  if (packetSize) {
    receiveCANFrame(packetSize);
  }
}

void sendCANFrame() {
  static uint16_t messageID = 0x123;  // 11-bit extended identifier
  uint8_t data[8] = {0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08};
  
  CAN.beginPacket(messageID, 8);  // ID, data length
  for (int i = 0; i < 8; i++) {
    CAN.write(data[i]);
  }
  
  if (CAN.endPacket()) {
    Serial.print("Sent CAN frame ID: 0x");
    Serial.println(messageID, HEX);
  } else {
    Serial.println("Failed to send CAN frame");
  }
}

void receiveCANFrame(int packetSize) {
  uint32_t id = CAN.packetId();
  bool rtr = CAN.packetRtr();
  
  Serial.print("Received CAN frame ID: 0x");
  Serial.print(id, HEX);
  Serial.print(" DLC: ");
  Serial.print(packetSize);
  Serial.print(" Data: ");
  
  while (CAN.available()) {
    Serial.print(CAN.read(), HEX);
    Serial.print(" ");
  }
  Serial.println();
}

void canInterruptHandler() {
  // ISR for CAN interrupt (optional)
  Serial.println("CAN Interrupt triggered");
}

// CAN FD Example (Arduino with CAN FD controller)
void sendCANFDFrame() {
  // Requires CAN FD-capable hardware (e.g., SAMD51, STM32)
  uint32_t id = 0x456;
  uint8_t dlc = 64;  // Max payload for CAN FD
  uint8_t data[64];
  
  // Fill with data
  for (int i = 0; i < 64; i++) {
    data[i] = i & 0xFF;
  }
  
  // Transmit CAN FD frame (pseudocode, library-dependent)
  // CAN_FD.beginPacket(id, dlc, true);  // true = CAN FD
  // for (int i = 0; i < 64; i++) CAN_FD.write(data[i]);
  // CAN_FD.endPacket();
}
```

**Error Handling:**

Error types:
- Bit error: transmitted ≠ monitored
- Stuff error: >5 consecutive identical bits
- Form error: invalid fixed field bit pattern
- CRC error: received CRC ≠ computed
- ACK error: no acknowledgment received

Node states:
1. **Error Active**: TEC/REC ≤ 127, sends active error frame (6 dominant bits)
2. **Error Passive**: TEC/REC > 127, cannot request bus
3. **Bus Off**: TEC ≥ 256, isolated from bus

Recovery: 128 × 11 consecutive recessive bits

---
## See Also
- [[RS-485]]
- [[Modbus]]
- [[Communication Protocols MOC]]
