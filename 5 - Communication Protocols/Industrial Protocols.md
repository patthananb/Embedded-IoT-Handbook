---
title: "Industrial Protocols"
aliases:
  - "CAN Bus"
  - "RS-485"
  - "RS-232"
  - "Modbus"
tags:
  - protocol
  - can-bus
  - rs485
  - rs232
  - modbus
created: 2026-04-14
---

## 5.1 Industrial Protocols

### CAN Bus (Controller Area Network)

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

```
SOF | Arbitration | Control | Data | CRC | ACK | EOF | ITM
 1  | 11 or 29b  |  6 bits | 0-64 | 16  | 2   | 7   | 3
```

- **SOF**: 1 dominant bit
- **Arbitration Field**: 11-bit (standard) or 29-bit (extended) identifier, RTR bit
- **Control Field**: IDE bit, reserved, DLC[3:0]
- **Data**: 0-8 bytes (Classic CAN) or 0-64 bytes (CAN FD)
- **CRC**: 15-bit polynomial $G(x) = x^{15} + x^{14} + x^{10} + x^8 + x^7 + x^4 + x^3 + 1$
- **ACK**: Transmitter sends recessive, receivers override with dominant
- **EOF**: 7 recessive bits
- **ITM**: 3-bit intermission gap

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

### RS-485 (EIA-485)

RS-485 provides multi-drop differential serial communication with noise immunity for industrial environments.

**Differential Signaling:**
- Signal lines A (non-inverting), B (inverting)
- Differential voltage: $V_{AB} = V_A - V_B$
- Logic 1 (Mark): $V_{AB} > +0.2V$ (typically +1.5V to +5V)
- Logic 0 (Space): $V_{AB} < -0.2V$ (typically -1.5V to -5V)
- Common-mode range: $V_{cm} \in [-7V, +12V]$

**Multi-Drop Topology:**

Maximum nodes:

$$N_{max} = \left\lfloor \frac{32}{U_L} \right\rfloor$$

Where $U_L$ = unit load factor (1 for standard, 1/8 for low-current)

**Distance vs. Baud Rate:**

$$d_{max} = \frac{v_{prop} \times \tau_{skew}}{2 \times f_{baud} \times t_{data}}$$

Rule of thumb:
$$d_{max} \text{ (meters)} \approx \frac{60,000}{f_{baud} \text{ (bps)}}$$

Examples:
- 9.6 kbps: ~6.25 km
- 115.2 kbps: ~520 m
- 1 Mbps: ~60 m

**Termination & Biasing:**

```
      RS-485 Bus (A/B lines)
      │                   │
    120Ω                120Ω
    Termination       Termination
      │                   │
    ┌─┴─┐              ┌─┴─┐
    │ M │ ────────────── │ S │
    └───┘              └───┘
    Master           Slave 1
     │                │
    ┌┴─ Bias Pull-up (510-680Ω to +5V)
    │
    └─ Bias Pull-down (510-680Ω to GND)
```

**Bias and Termination Resistor Sizing Worked Example:**

For a 10-node RS-485 bus with 100m twisted pair cable:

**Termination resistors:**
- Cable impedance: ~100-120Ω (typical CAT5e)
- Termination: $R_{term} = Z_0 = 120\Omega$ (at both ends)
- Power dissipation per terminator at 5V: $P = \frac{V^2}{R} = \frac{25}{120} = 208 \text{ mW}$

**Bias resistor sizing:**
For 10-node bus, each node is a unit load (~100-300Ω input impedance).

Effective parallel impedance (node side):
$$R_{node} = \frac{R_{eq}}{N} \approx \frac{500\Omega}{10} = 50\Omega$$

Bias current requirement (ensure minimum differential voltage):
- Target idle state: differential voltage ≈ 0.5-1V (recessive)
- Minimum bias current: $I_{bias} = \frac{0.5V}{R_{pullup} + R_{pulldown}}$

Choose: $R_{pullup} = R_{pulldown} = 560\Omega$

Bias current: $I_{bias} = \frac{5V}{560 + 560} = 4.46 \text{ mA}$ (per bias pair)

Power: $P_{bias} = 5V \times 4.46mA = 22.3 \text{ mW}$

**Half-Duplex Protocol:**

Turn-around time: $t_{turnround} = 3.5 \times t_{char} = \frac{35 \text{ bits}}{f_{baud}}$

(10 bits per character: start + 8 data + stop)

At 115.2 kbps: $t_{turnround} = 303.8 \mu s$

**Collision Detection Strategies:**

1. **Echo cancellation**: Transmitter monitors its own transmission, detects collision
2. **Time-division**: Master gives explicit turn permission to each slave
3. **Token passing**: Nodes pass right-to-transmit token sequentially
4. **Silence detection**: Node waits for bus idle before transmitting

**ArduinoCore Example - RS-485 with MAX485 Transceiver:**

```cpp
#include <HardwareSerial.h>

// Arduino pins
#define RS485_RX_PIN 0    // Hardware UART RX
#define RS485_TX_PIN 1    // Hardware UART TX
#define DE_PIN 2          // Driver Enable (Transmit Enable)
#define RE_PIN 3          // Receiver Enable (active LOW)

#define BAUD_RATE 115200
#define SLAVE_ADDR 0x01

void setup() {
  Serial.begin(BAUD_RATE);
  Serial1.begin(BAUD_RATE, SERIAL_8N1);  // Hardware UART for RS-485
  
  // Configure DE/RE pins
  pinMode(DE_PIN, OUTPUT);
  pinMode(RE_PIN, OUTPUT);
  
  // Start in receive mode
  digitalWrite(DE_PIN, LOW);   // Disable transmit
  digitalWrite(RE_PIN, LOW);   // Enable receive
  
  Serial.println("RS-485 Module initialized");
}

void loop() {
  // Send data periodically
  static unsigned long lastTx = 0;
  
  if (millis() - lastTx > 500) {
    transmitMessage(SLAVE_ADDR, 0x03, 0x0001, 10);  // Read 10 holding registers
    lastTx = millis();
  }
  
  // Listen for responses
  if (Serial1.available()) {
    uint8_t data = Serial1.read();
    Serial.print("RX: 0x");
    Serial.println(data, HEX);
  }
}

void transmitMessage(uint8_t slaveAddr, uint8_t funcCode, 
                     uint16_t regAddr, uint16_t numRegs) {
  // Enable transmit mode (driver)
  digitalWrite(DE_PIN, HIGH);  // Enable transmit
  digitalWrite(RE_PIN, HIGH);  // Disable receive
  
  delay(1);  // Small delay for line transition
  
  // Build message frame
  uint8_t frame[8];
  frame[0] = slaveAddr;
  frame[1] = funcCode;
  frame[2] = (regAddr >> 8) & 0xFF;
  frame[3] = regAddr & 0xFF;
  frame[4] = (numRegs >> 8) & 0xFF;
  frame[5] = numRegs & 0xFF;
  
  // Calculate CRC-16
  uint16_t crc = calculateCRC(frame, 6);
  frame[6] = crc & 0xFF;
  frame[7] = (crc >> 8) & 0xFF;
  
  // Transmit frame
  for (int i = 0; i < 8; i++) {
    Serial1.write(frame[i]);
  }
  Serial1.flush();  // Wait for transmission to complete
  
  delay(10);  // Inter-frame delay
  
  // Switch back to receive mode
  digitalWrite(DE_PIN, LOW);   // Disable transmit
  digitalWrite(RE_PIN, LOW);   // Enable receive
  
  Serial.print("TX: Slave=0x");
  Serial.print(slaveAddr, HEX);
  Serial.print(" Func=0x");
  Serial.println(funcCode, HEX);
}

uint16_t calculateCRC(uint8_t *data, uint8_t len) {
  uint16_t crc = 0xFFFF;
  for (int i = 0; i < len; i++) {
    crc ^= data[i];
    for (int j = 0; j < 8; j++) {
      if (crc & 0x0001) {
        crc = (crc >> 1) ^ 0xA001;
      } else {
        crc >>= 1;
      }
    }
  }
  return crc;
}

// Collision detection (optional)
bool detectCollision() {
  // Monitor bus voltage during transmission
  // If transmitted bit != monitored bit, collision detected
  // Arduino: Use ADC to monitor differential voltage
  
  uint16_t busVoltage = analogRead(A0);  // Measure A-B voltage
  
  // Typical idle (recessive): ~2.5V (centered voltage divider)
  // Dominant (collision): different voltage
  
  const uint16_t IDLE_THRESHOLD = 512;  // 2.5V = 512 (10-bit ADC, 5V ref)
  
  if (abs((int)busVoltage - (int)IDLE_THRESHOLD) > 100) {
    return true;  // Collision detected
  }
  return false;
}
```

---

### RS-232 (EIA-232)

Point-to-point serial standard with single-ended signaling for short-range I/O and diagnostics.

**Voltage Levels:**
- Binary 1 (Mark): -15V to -3V (typically -5V to -12V)
- Binary 0 (Space): +3V to +15V (typically +5V to +12V)
- Undefined region: -3V to +3V

**DB9 Pinout (DTE):**

| Pin | Signal | Direction |
|-----|--------|-----------|
| 1 | DCD | In |
| 2 | RXD | In |
| 3 | TXD | Out |
| 4 | DTR | Out |
| 5 | GND | — |
| 6 | DSR | In |
| 7 | RTS | Out |
| 8 | CTS | In |
| 9 | RI | In |

**Frame Structure:**

```
[START][D0][D1][D2][D3][D4][D5][D6][D7][PARITY][STOP1][STOP2]
  1b    1b  1b  1b  1b  1b  1b  1b  1b    1b     1b    1b
```

- START: 1 low bit
- Data: 7 or 8 bits, LSB first
- Parity: Even or odd, $P = D_0 \oplus D_1 \oplus ... \oplus D_7$
- STOP: 1 or 2 high bits

Total: 10-11 bits per character

**Baud Rate:**

$$\text{Baud Rate} = \frac{f_{osc}}{16 \times (UBRR + 1)}$$

Character time: $t_{char} = \frac{10}{f_{baud}}$

At 115.2 kbps: $t_{char} = 86.8 \mu s$

**Limitations:**
- Max cable length: ~15 m
- Point-to-point only
- Single-ended (noise-susceptible)

**MAX232 Level Shifter Circuit:**

The MAX232 converts between RS-232 voltage levels (-12V to +12V) and TTL/CMOS levels (0V to +5V) using a charge pump and external capacitors.

**Internal Architecture:**
```
UART TX (0-5V)  → [Inverter & Level Shifter] → RS-232 OUT (-12 to +12V)
RS-232 IN (-12 to +12V) → [Comparator] → UART RX (0-5V)

Charge Pump: Internal oscillator (1.5 MHz typical)
  Generates ±10V from single +5V supply using 4 external capacitors
```

**External Capacitor Requirements:**

MAX232 uses a voltage doubler circuit:
```
     +5V
      │
      ├──[C1]──┬──[Charge Pump]──(generates +10V)
      │        │
     GND      GND
      │
      ├──[C3]──┬──[Charge Pump]──(generates -10V)
      │        │
     GND      GND
      │
C2: Smoothing (+ rail)
C4: Smoothing (- rail)
```

Typical capacitor values:
- C1, C3 (charge pump): 1 µF ceramic or film
- C2, C4 (output smoothing): 1 µF ceramic

**Example Schematic:**
```
         +5V
          │
          ├──[1µF C1]──┬─ [MAX232]
          │            │
         GND          GND
         
         TXD (TTL) ──→ [1→2] MAX232 ──→ -12V to +12V → RS-232 TXD
         RXD (TTL) ←── [13→12] MAX232 ← -12V to +12V ← RS-232 RXD
         
         CTS (TTL) ←── [11→12] MAX232 ← RS-232 CTS
         RTS (TTL) ──→ [14→13] MAX232 ──→ RS-232 RTS
```

**Null Modem Cable Wiring (DTE-to-DTE Crossover):**

Used to connect two DTE devices (computers) directly without a DCE (modem):

```
DTE1 (Computer A)          DTE2 (Computer B)
Pin 2 (RXD) ────────────→ Pin 3 (TXD)
Pin 3 (TXD) ←──────────── Pin 2 (RXD)
Pin 7 (RTS) ────────────→ Pin 8 (CTS)
Pin 8 (CTS) ←──────────── Pin 7 (RTS)
Pin 4 (DTR) ────────┬───→ Pin 6 (DSR)
                    │
Pin 1 (DCD) ────────┘
Pin 5 (GND) ────────────→ Pin 5 (GND)
```

**Handshake Sequence:**
1. DTE A: Sets DTR (Pin 4) → Low
2. DTE B: Echoes DTR→DSR and DTR→DCD (loopback)
3. DTE A: Asserts RTS (Pin 7) → Low (wants to transmit)
4. DTE B: Echoes RTS→CTS (loopback)
5. Data exchange begins

---

### Modbus RTU/TCP

Application-layer master-slave protocol for industrial control.

**RTU Frame:**

```
[SLAVE_ID][FUNCTION_CODE][DATA][CRC_LOW][CRC_HIGH]
  1 byte      1 byte       n      1 byte    1 byte
```

**CRC-16 (Modbus Polynomial):**

$$G(x) = x^{16} + x^{15} + x^2 + 1$$

Polynomial: **0xA001** (reversed)

Algorithm:
```
CRC = 0xFFFF
for each byte B:
    CRC ^= B
    for i = 1 to 8:
        if (CRC & 0x0001):
            CRC = (CRC >> 1) ^ 0xA001
        else:
            CRC >>= 1
```

**Function Codes:**

| Code | Operation | Max Items |
|------|-----------|-----------|
| 01 | Read Coils | 2000 |
| 02 | Read Discrete Inputs | 2000 |
| 03 | Read Holding Registers | 125 |
| 04 | Read Input Registers | 125 |
| 05 | Write Single Coil | 1 |
| 06 | Write Single Register | 1 |
| 15 | Write Multiple Coils | 1968 |
| 16 | Write Multiple Registers | 123 |

**Exception Codes:**

| Code | Name | Reason |
|------|------|--------|
| 01 | Illegal Function | Function code not supported |
| 02 | Illegal Address | Register address out of range |
| 03 | Illegal Value | Data value out of range |
| 04 | Device Failure | Device hardware error |
| 05 | Acknowledge | Processing long duration, send later |
| 06 | Device Busy | Processing multiple requests |
| 08 | Memory Parity | CRC error in memory |

Exception response frame: `[SLAVE_ID][FUNCTION_CODE + 0x80][EXCEPTION_CODE][CRC]`

**RTU Timing:**

Character: $t_{char} = \frac{11}{f_{baud}}$ (start + 8 data + parity + stop)

Silence timeout (3.5 chars): $\tau_{silence} = \frac{38.5}{f_{baud}}$

**Worked Example - Read 10 Holding Registers Starting at Address 40001:**

**Request Frame:**
- Slave ID: 0x01
- Function Code: 0x03 (Read Holding Registers)
- Starting Address: 40001 (decimal) = 0x2711 (hex, internal address 0x0000 offset)
  - Modbus registers use 40001-40000 = address 0 in the PDU
- Quantity of Registers: 10
- CRC: calculated

Frame construction:
```
Byte 0: Slave ID = 0x01
Byte 1: Function = 0x03
Byte 2-3: Address = 0x0000 (0-based offset from 40001)
Byte 4-5: Quantity = 0x000A (10 registers)
Byte 6-7: CRC-16
```

**Example data (Big-Endian):**
```
Slave  Func  Addr High  Addr Low  Qty High  Qty Low  CRC Low  CRC High
0x01   0x03  0x00       0x00      0x00      0x0A     ?        ?
```

CRC calculation for `[0x01, 0x03, 0x00, 0x00, 0x00, 0x0A]`:
- CRC = 0xFFFF initially
- After byte 0x01: CRC = 0xF0F0
- After byte 0x03: CRC = 0xF1CF
- After byte 0x00: CRC = 0x79CF
- After byte 0x00: CRC = 0xF1CF
- After byte 0x00: CRC = 0x79CF
- After byte 0x0A: CRC = 0x8800

CRC bytes: Low=0x00, High=0x88

**Complete Request:** `01 03 00 00 00 0A 00 88`

**Response Frame (Example):**

Assuming device returns registers with values 0x1234, 0x5678, etc.:

```
Byte 0: Slave ID = 0x01
Byte 1: Function = 0x03
Byte 2: Byte Count = 0x14 (20 bytes for 10 registers × 2)
Bytes 3-22: Register Data (10 × 2-byte registers)
Bytes 23-24: CRC-16
```

**Example response:**
```
01 03 14 12 34 56 78 9A BC DE F0 01 02 03 04 05 06 07 08 09 0A ?? ??
     │    └─ Register 40001  Register 40002  ...  Register 40010
     └─ Byte count (20)
```

**TCP Variant:**

MBAP Header + RTU payload:

```
[TRANSACTION_ID][PROTOCOL_ID][LENGTH][UNIT_ID][FUNCTION][DATA][CRC]
   2 bytes        2 bytes      2 bytes  1 byte     1         n    2
```

Port: TCP 502

MBAP (Modbus Application Protocol) layer adds:
- Transaction ID: Match requests to responses
- Protocol ID: 0x0000 for Modbus TCP
- Length: Number of bytes after this field (Unit ID through CRC)

---

**ArduinoCore Example - ModbusMaster Library (Reading from PLC):**

```cpp
#include <ModbusMaster.h>
#include <SoftwareSerial.h>

// Using SoftwareSerial for ModbusMaster communication
// Hardware: Arduino RX=0, TX=1 remain free for debug
SoftwareSerial modbus(10, 11);  // RX=pin10, TX=pin11

// Modbus object, slave ID 1
ModbusMaster node;

// RS-485 control
#define DE_PIN 2   // Driver Enable

unsigned long lastTime = 0;

void preTransmission() {
  // Enable transmit mode before sending
  digitalWrite(DE_PIN, HIGH);
}

void postTransmission() {
  // Return to receive after sending
  digitalWrite(DE_PIN, LOW);
}

void setup() {
  Serial.begin(115200);  // Debug serial
  modbus.begin(9600);    // Modbus serial
  
  pinMode(DE_PIN, OUTPUT);
  digitalWrite(DE_PIN, LOW);  // Start in receive mode
  
  // Modbus configuration
  node.begin(1, modbus);  // Slave ID 1
  node.preTransmission(preTransmission);
  node.postTransmission(postTransmission);
  
  Serial.println("Modbus RTU Master initialized");
}

void loop() {
  // Read holding registers every 500ms
  if (millis() - lastTime >= 500) {
    lastTime = millis();
    
    // Example: Read 10 registers starting at 40001 (internal address 0)
    uint8_t result = node.readHoldingRegisters(0x0000, 10);
    
    if (result == node.ku8MBSuccess) {
      Serial.println("=== Register Read Success ===");
      
      for (int i = 0; i < 10; i++) {
        uint16_t regValue = node.getResponseBuffer(i);
        Serial.print("Register 40");
        Serial.print(i + 1, DEC);
        Serial.print(": 0x");
        Serial.println(regValue, HEX);
      }
      
      // Example: Convert dual registers to 32-bit value
      uint32_t temp32 = (node.getResponseBuffer(0) << 16) | 
                        node.getResponseBuffer(1);
      Serial.print("Combined 32-bit value: 0x");
      Serial.println(temp32, HEX);
      
    } else {
      Serial.print("Modbus error: ");
      Serial.println(result);
    }
  }
}

// Alternative: Read Input Registers (read-only)
void readInputRegisters() {
  uint8_t result = node.readInputRegisters(0x0000, 5);  // 5 input registers
  
  if (result == node.ku8MBSuccess) {
    Serial.println("Input Register Read OK");
    for (int i = 0; i < 5; i++) {
      Serial.println(node.getResponseBuffer(i));
    }
  }
}

// Write Single Register
void writeSingleRegister(uint16_t address, uint16_t value) {
  uint8_t result = node.writeSingleRegister(address, value);
  
  if (result == node.ku8MBSuccess) {
    Serial.print("Register 0x");
    Serial.print(address, HEX);
    Serial.print(" = 0x");
    Serial.println(value, HEX);
  } else {
    Serial.print("Write failed: ");
    Serial.println(result);
  }
}

// Write Multiple Registers
void writeMultipleRegisters(uint16_t startAddr, uint16_t *values, uint16_t count) {
  // Copy values to transmission buffer
  for (int i = 0; i < count; i++) {
    node.setTransmitBuffer(i, values[i]);
  }
  
  uint8_t result = node.writeMultipleRegisters(startAddr, count);
  
  if (result == node.ku8MBSuccess) {
    Serial.print("Wrote ");
    Serial.print(count);
    Serial.println(" registers");
  }
}

// Read Coils (digital outputs)
void readCoils(uint16_t address, uint16_t count) {
  uint8_t result = node.readCoils(address, count);
  
  if (result == node.ku8MBSuccess) {
    for (int i = 0; i < count; i++) {
      uint8_t byte_idx = i / 8;
      uint8_t bit_idx = i % 8;
      uint8_t coilState = (node.getResponseBuffer(byte_idx) >> bit_idx) & 0x01;
      Serial.print("Coil ");
      Serial.print(address + i);
      Serial.print(": ");
      Serial.println(coilState);
    }
  }
}

// Write Multiple Coils
void writeMultipleCoils(uint16_t address, uint8_t *values, uint16_t count) {
  // Pack bits into bytes
  uint8_t byte_count = (count + 7) / 8;
  
  for (int i = 0; i < count; i++) {
    uint8_t byte_idx = i / 8;
    uint8_t bit_idx = i % 8;
    
    if (values[i]) {
      node.setTransmitBuffer(byte_idx, 
        node.getTransmitBuffer(byte_idx) | (1 << bit_idx));
    }
  }
  
  uint8_t result = node.writeMultipleCoils(address, count);
  
  if (result == node.ku8MBSuccess) {
    Serial.println("Coils written successfully");
  }
}
```

---

## See Also

- [[UART Protocol]]
- [[SPI Protocol]]
- [[Gateway Design and Edge Computing]]
- [[Wireless Protocols]]
- [[Protocol Translation and Data Aggregation]]
- [[Industrial IoT (IIoT)]]

