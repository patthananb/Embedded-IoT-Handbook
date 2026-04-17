---
title: "1-Wire Protocol"
aliases:
  - "OneWire"
  - "Dallas"
tags:
  - protocol
  - one-wire
  - ds18b20
  - parasitic-power
  - board-level
created: 2026-04-14
---

## 5.7 1-Wire Protocol

### 5.7.1 Fundamental Theory

The **1-Wire protocol** (also called One-Wire or 1WP) is a low-cost, serial communication bus developed by Dallas Semiconductor (now Maxim Integrated) that requires only a single data line plus ground. The remarkable feature is **parasitic power**: devices can draw power from the data line itself, eliminating the need for a dedicated power supply in many applications.

**Bus Topology**:
- **Data line**: Open-drain (pulled HIGH by single resistor, typically 4.7 kΩ)
- **Ground**: Shared return
- **No power supply line** (in parasitic power mode)

A master (typically a microcontroller) initiates all communication; slaves are passive devices that respond to commands. Multiple slaves can coexist on the same bus, differentiated by unique 64-bit ROM codes.

**Open-Drain Configuration**:

Like I²C, the 1-Wire bus uses open-drain outputs. Devices pull the line LOW to transmit a logic 0; they release the line (allow the pull-up resistor to drive it HIGH) to transmit a logic 1. This wired-AND property allows multiple devices without collision detection overhead.

### 5.7.2 Parasitic Power Theory

In parasitic power mode, a 1-Wire device stores energy in an internal capacitor during HIGH periods and consumes that energy during data transmission and processing. Understanding the power budget is critical for reliable operation.

**Energy Storage Formula**:
$$E_{stored} = \frac{1}{2} C \times V^2$$

where $C$ is the on-chip storage capacitor (typically 300 pF to 800 pF for Dallas devices) and $V$ is the voltage across the capacitor.

**Example**: DS18B20 temperature sensor with $C = 500 \text{ pF}$ and $V = 3.3 \text{ V}$ (nominal bus voltage):
$$E_{stored} = \frac{1}{2} \times 500 \times 10^{-12} \text{ F} \times (3.3)^2 = \frac{1}{2} \times 500 \times 10^{-12} \times 10.89 = 2.7 \text{ nanojoules}$$

A temperature conversion at the DS18B20 consumes approximately 2 mJ (2,000 nanojoules), far exceeding parasitic storage. To complete a conversion, the master must hold the bus HIGH (strong pull-up, 48 mA or higher) for the duration of the conversion.

**Timing Constraint for Conversions**:

During a conversion, the DS18B20 holds the bus LOW internally. The master must provide a "strong pull-up" (low-impedance driver, not just a passive resistor) during this period:
$$T_{strong\_pull\_up} \geq T_{conversion}$$

where $T_{conversion}$ depends on resolution:
- 9-bit (0.5°C): ~94 ms
- 10-bit (0.25°C): ~188 ms
- 11-bit (0.125°C): ~375 ms
- 12-bit (0.0625°C): ~750 ms

### 5.7.3 Bus Timing: Reset, Presence, and Bit Transfers

All 1-Wire communication begins with a **reset pulse**, followed by a **presence pulse**, then command/data bytes.

**Reset Sequence** (Initialization):

1. Master pulls bus LOW for 480 µs (±60 µs)
2. Master releases bus (pull-up brings it HIGH)
3. Slaves detect LOW-to-HIGH transition and respond by pulling LOW for 60–240 µs (presence pulse)

```
Master:    └────480µs LOW─────┘
Bus:       ┌──────────────────────────────────┐
           │                                  │
Slave:                └─60-240µs LOW─┘ (presence pulse)
           ├── Reset ──┤├─── Presence ─┤├─ Slots ─┤
           
If master samples at ≈250-480µs, it detects presence pulse (LOW)
If no slave present, bus remains HIGH
```

**Write Bit (Logic 0)**:

Master transmits a logic 0 by pulling the bus LOW for 60–120 µs (longer, to overpower the pull-up):

```
┌─────────────────────────────────────┐
│ Master drives LOW for 60-120 µs     │
│ (longer than write 1, ensures 0)    │
│                                     │
├─────────┤ ← Master sample point     │
Bus: ├────┴──────────────────────────┐
     └───────────────────────────────┘ (pull-up releases)
     0                                 1
```

**Write Bit (Logic 1)**:

Master pulls LOW for only 1–15 µs, then releases immediately. The pull-up resistor rapidly brings the bus back HIGH:

```
┌─┐ ← Master pulls LOW for 1-15 µs
│ │
├─┴──────────────────────────────────┐
Bus: ├─┘                             (pull-up brings HIGH)
     0                              1
     ├─ Slot ─┤ (60 µs nominal, requires rise time + settling)
```

**Read Bit**:

Master pulls LOW for 1–15 µs to initiate a read slot, then releases and samples at ~15 µs. A slave transmits a logic 0 by holding LOW for the entire ~60 µs slot; it transmits a logic 1 by releasing immediately:

```
Read slot (initiated by master):
├──────────────────────────────────────┐
│                                      │
Master pulls LOW, then releases        │
                                       │
┌─┐                                    │
│ └──────────────────────────────────────┐
Bus: ├─┘                                (pull-up brings HIGH)
     │← sample at ~15 µs                │
     └────────────────────────────────┘ (60µs slot)

If slave holds LOW: bit = 0
If slave releases: bit = 1
```

**ASCII Timing Diagram - Complete Byte Transfer**:

```
Slot 0 (Bit 0)  Slot 1 (Bit 1)  ... Slot 7 (Bit 7)
├──────────┤    ├──────────┤         ├──────────┤
┌──┐              ┌────────────────────┐
│  │              │                    │
├──┴──────────────┴────────────────────┘────────
Bus:
│ 60µs │  60µs  │

(For an example: writing bits 0,1,0,1,0,1,0,1 = 0xAA)
```

### 5.7.4 ROM Commands

All 1-Wire slaves store a **64-bit ROM code**:
- Bits [7:0]: 8-bit family code (device type)
- Bits [55:8]: 48-bit unique serial number
- Bits [63:56]: 8-bit CRC checksum

**Standard ROM Commands**:

| Command | Code | Description |
|---------|------|-------------|
| Read ROM | 0x33 | Master reads the ROM code; only works if one slave on bus |
| Match ROM | 0x55 | Master provides 64-bit ROM; selected slave responds |
| Search ROM | 0xF0 | Master discovers all ROM codes on bus (complex procedure) |
| Skip ROM | 0xCC | Master commands all slaves simultaneously (multicast) |
| Alarm Search | 0xEC | Like Search ROM but only devices in alarm state respond |

**ROM Code Structure**: 64 bits total = Family (8 bits) | Serial Number (48 bits) | CRC-8 (8 bits). Example: DS18B20 has Family code 0x28; the full ROM is the family code plus a unique 48-bit serial number, with an 8-bit CRC over the first 56 bits.

### 5.7.5 CRC-8 (Dallas/Maxim)

Dallas/Maxim 1-Wire devices use **CRC-8** with polynomial $P(x) = x^8 + x^5 + x^4 + 1$ (0x31).

The CRC is computed over the ROM code and data, bit by bit:

```cpp
uint8_t crc8(const uint8_t *data, size_t len) {
  uint8_t crc = 0;
  
  for (size_t i = 0; i < len; i++) {
    uint8_t byte = data[i];
    
    for (int j = 0; j < 8; j++) {
      uint8_t bit = (byte >> j) & 1;
      uint8_t carry = (crc >> 7) & 1;
      
      crc = (crc << 1) & 0xFF;
      
      if (carry ^ bit) {
        crc ^= 0x31;  // Polynomial
      }
    }
  }
  
  return crc;
}
```

For valid ROM codes, `crc8(rom_code, 8)` should return 0.

### 5.7.6 DS18B20 Temperature Sensor Example

The **DS18B20** is an extremely popular 1-Wire temperature sensor with ±0.5°C accuracy. It measures from -55°C to +125°C with selectable 9-, 10-, 11-, or 12-bit resolution.

**Temperature Conversion Command (0x44)**:

After issuing the Convert T command, the DS18B20 begins conversion. In parasitic power mode, the master must hold the bus HIGH (strong pull-up) for the full conversion time.

**Read Scratchpad Command (0xBE)**:

Reads the 9-byte scratchpad:
```
Byte 0-1: Temperature (12-bit, LSB first)
Byte 2: T_H (alarm threshold high)
Byte 3: T_L (alarm threshold low)
Byte 4: Configuration register
Byte 5-7: Reserved
Byte 8: CRC of bytes 0-7
```

**Temperature Calculation**:

The 12-bit raw temperature is stored in bytes 0 and 1 with bit 0 of byte 0 as the LSB:
$$T_{°C} = \frac{\text{RawValue}}{16}$$

Each LSB represents 0.0625°C (1/16°C).

**Example**: Raw value = 0x0150 (336 decimal):
$$T = \frac{336}{16} = 21.0°C$$

Raw value = 0xFFC0 (−64 in two's complement):
$$T = \frac{-64}{16} = -4.0°C$$

**Conversion Time vs Resolution**:

| Resolution (bits) | Time | LSB |
|---------|------|-----|
| 9 | 94 ms | 0.5°C |
| 10 | 188 ms | 0.25°C |
| 11 | 375 ms | 0.125°C |
| 12 | 750 ms | 0.0625°C |

### 5.7.7 ArduinoCore Implementation with Libraries

The **OneWire library** (by Jim Studt, Paul Stoffregen, others) provides low-level 1-Wire protocol handling. The **DallasTemperature library** (Miles Burton) builds on OneWire to simplify DS18B20 use.

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

// Data wire is plugged into digital pin 2 on the Arduino
#define ONE_WIRE_BUS 2

// Setup a oneWire instance to communicate with OneWire devices
OneWire oneWire(ONE_WIRE_BUS);

// Pass oneWire reference to Dallas Temperature
DallasTemperature sensors(&oneWire);

void setup() {
  Serial.begin(115200);
  
  // Locate devices on the bus
  sensors.begin();
  Serial.print("Found ");
  Serial.print(sensors.getDeviceCount());
  Serial.println(" temperature devices.");
}

void loop() {
  // Request temperature conversion on all devices
  sensors.requestTemperatures();
  
  // Get number of sensors found
  int device_count = sensors.getDeviceCount();
  
  for (int i = 0; i < device_count; i++) {
    // Address of the sensor
    DeviceAddress addr;
    sensors.getAddress(addr, i);
    
    // Print address
    Serial.print("Sensor ");
    Serial.print(i);
    Serial.print(" (");
    printAddress(addr);
    Serial.print("): ");
    
    // Get temperature
    float temp = sensors.getTempC(addr);
    Serial.print(temp);
    Serial.println(" C");
  }
  
  delay(1000);
}

void printAddress(DeviceAddress deviceAddress) {
  for (int i = 0; i < 8; i++) {
    if (deviceAddress[i] < 0x10) Serial.print("0");
    Serial.print(deviceAddress[i], HEX);
  }
}
```

**Multi-Sensor Bus with Address Discovery**:

```cpp
#include <OneWire.h>
#include <DallasTemperature.h>

#define ONE_WIRE_BUS 2

OneWire oneWire(ONE_WIRE_BUS);
DallasTemperature sensors(&oneWire);

// Store addresses of all sensors
DeviceAddress sensor_addrs[10];
int sensor_count = 0;

void setup() {
  Serial.begin(115200);
  
  sensors.begin();
  discoverSensors();
  
  // Set resolution to 12 bits (750ms conversion)
  for (int i = 0; i < sensor_count; i++) {
    sensors.setResolution(sensor_addrs[i], 12);
  }
}

void loop() {
  // Trigger all conversions
  sensors.requestTemperatures();
  
  // Read all sensors
  for (int i = 0; i < sensor_count; i++) {
    float temp = sensors.getTempC(sensor_addrs[i]);
    
    Serial.print("Sensor ");
    Serial.print(i);
    Serial.print(": ");
    Serial.print(temp, 2);
    Serial.println(" C");
  }
  
  delay(1000);
}

void discoverSensors() {
  oneWire.reset_search();
  uint8_t addr[8];
  
  sensor_count = 0;
  while (oneWire.search(addr)) {
    // Verify CRC
    if (oneWire.crc8(addr, 7) == addr[7]) {
      memcpy(sensor_addrs[sensor_count], addr, 8);
      sensor_count++;
      
      Serial.print("Found sensor ");
      Serial.print(sensor_count);
      Serial.print(": ");
      for (int i = 0; i < 8; i++) {
        if (addr[i] < 0x10) Serial.print("0");
        Serial.print(addr[i], HEX);
      }
      Serial.println();
    }
  }
  
  Serial.println("Discovery complete");
}
```

**Low-Level Manual Control** (without DallasTemperature library):

```cpp
#include <OneWire.h>

#define ONE_WIRE_BUS 2
OneWire oneWire(ONE_WIRE_BUS);

void setup() {
  Serial.begin(115200);
}

void loop() {
  uint8_t rom[8];
  
  // Reset and find first device
  if (!oneWire.search(rom)) {
    oneWire.reset_search();
    Serial.println("No devices found");
    delay(1000);
    return;
  }
  
  // Verify CRC
  if (oneWire.crc8(rom, 7) != rom[7]) {
    Serial.println("CRC mismatch!");
    return;
  }
  
  Serial.print("ROM: ");
  for (int i = 0; i < 8; i++) {
    if (rom[i] < 0x10) Serial.print("0");
    Serial.print(rom[i], HEX);
  }
  Serial.println();
  
  // Issue Convert T command
  oneWire.reset();
  oneWire.select(rom);        // Select this device
  oneWire.write(0x44);        // Convert T
  
  // Wait for conversion (750ms for 12-bit)
  delay(800);
  
  // Read scratchpad
  oneWire.reset();
  oneWire.select(rom);
  oneWire.write(0xBE);        // Read scratchpad
  
  uint8_t scratchpad[9];
  for (int i = 0; i < 9; i++) {
    scratchpad[i] = oneWire.read();
  }
  
  // Extract temperature
  int16_t raw = scratchpad[0] | (scratchpad[1] << 8);
  float temp = raw / 16.0;
  
  Serial.print("Temperature: ");
  Serial.print(temp, 2);
  Serial.println(" C");
  
  delay(1000);
}
```

### 5.7.8 Bus Length and Practical Limits

1-Wire buses are electrically similar to I²C: open-drain with pull-up resistor, limited by capacitance.

**Capacitance Limit**:
$$C_{total} \leq C_{spec}$$

Typical spec: $C_{max} \approx 600 \text{ pF}$ for 1-Wire (more generous than I²C).

**Maximum Bus Length**:
$$L_{max} = \frac{C_{max} - \sum C_{device}}{C_{cable}}$$

With twisted pair at ~50 pF/m and device capacitance ~100 pF:
$$L_{max} = \frac{600 - 100}{50} = 10 \text{ meters}$$

In practice, **< 100 meters** is typical for 1-Wire buses with quality twisted pair cable and careful pull-up sizing. Longer runs require repeater circuits or multiple buses.

**Resistive Drops at High Current**:

During strong pull-up (48 mA) for parasitic power, voltage drops across cable resistance. For a 10m run of #24 twisted pair (≈85 mΩ per meter):
$$V_{drop} = I \times R = 0.048 \text{ A} \times (2 \times 85 \text{ mΩ}) = 8.16 \text{ mV}$$

Minimal; typically not a concern until bus lengths exceed 50m.

### 5.7.9 Common Issues and Solutions

**No Presence Pulse**: No devices found on bus.
- Verify pull-up resistor (4.7 kΩ typical) is connected between data line and VCC
- Check for short circuits on the bus
- Verify device power connections (if not parasitic)

**CRC Errors**: Device ROM or scratchpad CRC doesn't match.
- Indicates data corruption (electrical noise, reflections)
- Add ferrite beads or series resistors on the data line
- Shorten the bus if possible
- Reduce baud rate (slower 1-Wire timing)

**Conversion Timeout**: DS18B20 conversion doesn't complete.
- Verify strong pull-up is active during conversion (master pulls HIGH)
- Check conversion time matches selected resolution
- Ensure parasitic power cap isn't damaged (external device with dedicated power)

**Parasite Power Marginal**: Temperature conversions incomplete or unreliable.
- Pull-up resistor value too high (weak pull-up, slow charging)
- Bus capacitance too high (large buffer caps causing voltage sag)
- Multiple devices on bus competing for parasitic power
- Solution: reduce number of devices, use external power for some devices, or use dedicated power

---

## See Also

- [[I2C Protocol]]
- [[UART Protocol]]
- [[Microcontroller Platforms]]
- [[SPI Protocol]]

