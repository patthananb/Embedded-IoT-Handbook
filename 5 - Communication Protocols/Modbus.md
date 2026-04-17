---
title: "Modbus"
aliases:
  - "Modbus RTU"
  - "Modbus TCP"
tags:
  - protocol
  - industrial
  - modbus
created: 2026-04-17
---

# Modbus RTU/TCP

Application-layer master-slave protocol for industrial control.

**RTU Frame:**

Modbus RTU uses a compact binary format: [Slave_ID (1 byte)] [Function_Code (1 byte)] [Data (n bytes)] [CRC_Low (1 byte)] [CRC_High (1 byte)]. The slave ID (1–247) selects the target device; the function code (01–16, or 01–06 and 15–16 in subsets) specifies the operation (e.g., 0x03 = read holding registers); data bytes contain parameters and register values; CRC-16 (polynomial 0xA001) covers all preceding bytes.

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

### SDM120 Power Meter — Real-World Modbus RTU Example

The SDM120 is a single-phase power meter commonly used in industrial and commercial applications, communicating via Modbus RTU over RS-485.

**Device Specifications:**

- **Voltage range:** 176–276 V AC (50/60 Hz)
- **Current range:** 0.25–5 A (maximum 45 A overload)
- **Accuracy:** 0.5% (Class 1 meter)
- **Protocol:** Modbus RTU, function code 0x04 (Read Input Registers)
- **Default baud rate:** 2400 bps (configurable via potentiometer)
- **Default slave address:** 1 (configurable via DIP switches)

**Key Register Addresses (Input Registers, function code 0x04):**

| Parameter | Address | Data Type | Notes |
|-----------|---------|-----------|-------|
| Voltage (V) | 0x0000 | 32-bit float | RMS voltage across L-N |
| Current (A) | 0x0006 | 32-bit float | RMS current |
| Active Power (W) | 0x000C | 32-bit float | Instantaneous power |
| Energy (kWh) | 0x0150 | 32-bit float | Cumulative energy |

**Protocol Details:**

Modbus RTU reads from the SDM120 use function code 0x04 (Read Input Registers). Each 32-bit float spans two consecutive 16-bit registers. For example, reading voltage at 0x0000 requires reading 2 registers (addresses 0x0000 and 0x0001); the master combines them as:

$$V = (H_{0x0000} \ll 16) | L_{0x0001}$$

where $H$ and $L$ denote high and low 16-bit words.

CRC-16 checksum validation (Modbus polynomial 0xA001) is required for all frames.

**ArduinoCore Example — Reading SDM120 Voltage and Current:**

```cpp
#include <ModbusMaster.h>
#include <SoftwareSerial.h>

SoftwareSerial sdm_serial(10, 11);  // RX=10, TX=11
ModbusMaster sdm_node;

#define SDM120_ADDR 1
#define DE_PIN 2

void preTransmission() {
  digitalWrite(DE_PIN, HIGH);  // Enable transmit
}

void postTransmission() {
  digitalWrite(DE_PIN, LOW);   // Enable receive
}

void setup() {
  Serial.begin(115200);
  sdm_serial.begin(2400);      // SDM120 default baud
  
  pinMode(DE_PIN, OUTPUT);
  sdm_node.begin(SDM120_ADDR, sdm_serial);
  sdm_node.preTransmission(preTransmission);
  sdm_node.postTransmission(postTransmission);
}

void loop() {
  // Read voltage (0x0000, 2 registers = 1 float)
  uint8_t result = sdm_node.readInputRegisters(0x0000, 2);
  
  if (result == sdm_node.ku8MBSuccess) {
    // Combine two 16-bit registers into 32-bit float
    uint32_t voltage_raw = (sdm_node.getResponseBuffer(0) << 16) | 
                           sdm_node.getResponseBuffer(1);
    float voltage_V = *(float*)&voltage_raw;
    
    Serial.print("Voltage: ");
    Serial.print(voltage_V, 1);
    Serial.println(" V");
  }
  
  // Read current (0x0006, 2 registers = 1 float)
  result = sdm_node.readInputRegisters(0x0006, 2);
  
  if (result == sdm_node.ku8MBSuccess) {
    uint32_t current_raw = (sdm_node.getResponseBuffer(0) << 16) | 
                           sdm_node.getResponseBuffer(1);
    float current_A = *(float*)&current_raw;
    
    Serial.print("Current: ");
    Serial.print(current_A, 2);
    Serial.println(" A");
  }
  
  delay(1000);  // Read every second
}
```

---
## See Also
- [[RS-485]]
- [[Communication Protocols MOC]]
