---
title: "I2C Protocol"
aliases:
  - "I²C"
  - "TWI"
tags:
  - protocol
  - i2c
  - wire
  - pull-up
  - board-level
created: 2026-04-14
---

## 5.4 I2C (Inter-Integrated Circuit) Protocol

### 5.4.1 Fundamental Theory

I²C (Inter-Integrated Circuit), also known as TWI (Two-Wire Interface), is a synchronous, multi-master, multi-slave bus protocol using only two bidirectional open-drain lines: Serial Data (SDA) and Serial Clock (SCL). Both lines are pulled HIGH by resistors and driven LOW by active devices, implementing **wired-AND logic**. This architecture enables multiple masters and slaves to coexist on the same bus without dedicated chip-select lines.

![[i2c-bus.png|520]]
*Canonical I²C multi-drop topology — one master, multiple slaves, two pull-ups to Vcc. (Image: Wikimedia Commons)*

**Open-Drain Operation**: Each device (master or slave) can only actively drive a line LOW (by sinking current to ground through its output transistor); it cannot actively drive HIGH. When a device releases the line, the pull-up resistor brings it back to VCC. This creates the fundamental property: if ANY device pulls a line LOW, the line remains LOW until ALL devices release it.

The wired-AND logic ensures that a dominant LOW overrides a recessive HIGH, similar to CAN bus arbitration. This allows for:
- **Multi-master capability**: Multiple masters can attempt to drive the bus, with arbitration occurring on the SDA line
- **Clock stretching**: Any device (slave) can hold SCL LOW to pause the master
- **Simple addressing**: No dedicated chip-select; addressing is done via data bytes on the SDA line
- **Reduced wiring**: Only two signal lines plus ground and power

### 5.4.2 Pull-Up Resistor Design

The pull-up resistor value is a critical design parameter that must satisfy competing constraints: fast rise time for high-speed operation versus low sink current from slaves.

**Minimum Pull-Up Resistance** (current limit):
$$R_{pullup\_min} = \frac{V_{cc} - V_{OL}}{I_{OL}}$$

where:
- $V_{cc}$ is the supply voltage (typically 3.3V or 5V)
- $V_{OL}$ is the maximum LOW voltage output (typically 0.4V for a standard open-drain transistor)
- $I_{OL}$ is the maximum sink current capability of the slave device (typically 3-20 mA for standard CMOS)

For example, with $V_{cc} = 3.3V$, $V_{OL} = 0.4V$, and $I_{OL} = 3mA$:
$$R_{pullup\_min} = \frac{3.3 - 0.4}{0.003} = 967 \text{ Ω}$$

**Maximum Pull-Up Resistance** (rise time limit):

The rise time is constrained by the RC charging network. A device releases a line, and the pull-up resistor charges the bus capacitance $C_{bus}$ toward $V_{cc}$. The line voltage follows:
$$V(t) = V_{cc}(1 - e^{-t/RC})$$

where $R$ is the pull-up resistance and $C$ is the total bus capacitance.

For I²C, the rise time must occur within the specified time constant for the chosen speed mode. At 70% of $V_{cc}$:
$$0.7 = 1 - e^{-t_{rise}/RC}$$
$$e^{-t_{rise}/RC} = 0.3$$
$$-\frac{t_{rise}}{RC} = \ln(0.3) = -1.204$$
$$R = \frac{t_{rise}}{1.204 \times C}$$

Using the standard approximation with $\ln(0.3) \approx -1.2$:
$$R_{pullup\_max} = \frac{t_{rise}}{0.8473 \times C_{bus}}$$

where $t_{rise}$ is the maximum rise time specified for the chosen speed mode and $C_{bus}$ is the total bus capacitance.

**Worked Example** (3.3V bus, 200 pF capacitance, Fast mode):

For Fast mode (400 kHz), the maximum rise time is typically 300 ns. With a bus capacitance of 200 pF:
$$R_{pullup\_max} = \frac{300 \times 10^{-9}}{0.8473 \times 200 \times 10^{-12}} = \frac{300}{0.16946} = 1770 \text{ Ω}$$

The practical pull-up resistance must fall between $R_{pullup\_min}$ and $R_{pullup\_max}$. Standard values like 4.7 kΩ or 10 kΩ often violate the maximum constraint for fast modes; designers may use 2.2 kΩ or 1.5 kΩ for Fast and Fast-Plus modes, but must verify the minimum is also satisfied.

### 5.4.3 Addressing Modes

I²C supports two addressing schemes:

**7-Bit Addressing**: The first byte after START contains the slave address in bits [7:1] and the R/W bit in bit [0]:
$$\text{Address Byte} = [A_6 : A_5 : A_4 : A_3 : A_2 : A_1 : A_0 : R/W]$$

7-bit addressing provides 128 total addresses ($2^7 = 128$). However, 16 addresses are reserved for special purposes:
- 0x00 (0000000): General Call
- 0x01 (0000001): CBUS address
- 0x02-0x03 (000001X): Reserved for future use
- 0x04-0x05 (000010X): Reserved (HS-mode master code)
- 0x06-0x07 (000011X): Reserved for device ID
- 0x78-0x7F (01111XX): 10-bit addressing prefix and 100 kHz-only addresses

This leaves **112 usable addresses** for general-purpose devices.

**10-Bit Addressing**: Two bytes are used. The first byte contains the 10-bit addressing prefix (11110XX in bits [7:2]) and the two high bits of the address (A9:A8) in bits [1:0], with R/W in the second byte. The second byte is then transmitted with the lower 8 address bits (A7:A0). This provides $2^{10} = 1024$ addresses.

### 5.4.4 Bus Timing and Speed Modes

I²C defines several standard speed modes, each with specific timing parameters:

| Mode | Frequency | t_LOW | t_HIGH | t_SU_STA | t_HD_STA | t_SU_STO |
|------|-----------|-------|--------|----------|----------|----------|
| Standard | 100 kHz | 4.7 µs | 4.0 µs | 4.7 µs | 4.0 µs | 4.0 µs |
| Fast | 400 kHz | 1.3 µs | 0.6 µs | 0.6 µs | 0.6 µs | 0.6 µs |
| Fast-Plus | 1 MHz | 0.5 µs | 0.26 µs | 0.1 µs | 0.1 µs | 0.1 µs |
| High-Speed | 3.4 MHz | 0.16 µs | 0.09 µs | 0.02 µs | 0.02 µs | 0.02 µs |

where:
- $t_{LOW}$ = SCL LOW time per bit
- $t_{HIGH}$ = SCL HIGH time per bit
- $t_{SU\_STA}$ = Setup time before START condition
- $t_{HD\_STA}$ = Hold time after START (SDA LOW with SCL HIGH)
- $t_{SU\_STO}$ = Setup time before STOP (SDA must be LOW before SCL goes HIGH)

The bit period is $T_{bit} = t_{LOW} + t_{HIGH}$.

### 5.4.5 Data Transfer Protocol

I²C communication follows a defined sequence:

**START Condition**: Master simultaneously pulls SDA LOW while SCL is HIGH. This signals the beginning of transmission.

**Address Byte**: The master transmits 7 address bits (MSB first) followed by the R/W bit. Each bit is transmitted as follows:
1. Master places bit on SDA
2. Master releases SCL (waits for any clock stretching by slaves)
3. Master pulls SCL LOW
4. Repeat for next bit

**Slave ACK/NACK** (9th clock): After the address byte, the bus-master releases both lines. The addressed slave pulls SDA LOW during the 9th SCL pulse to acknowledge. If no slave acknowledges, SDA remains HIGH (NACK).

**Data Bytes**: Subsequent data bytes follow the same bit protocol (8 data bits, then ACK/NACK). The master continues transmission or releases the bus depending on its intent.

**STOP Condition**: Master pulls SDA LOW, then releases SCL (which rises via pull-up), then releases SDA (which rises via pull-up).

**Timing Diagram - Write Transaction (Master writes 0xA5 to slave at 0x50)**:

```
        |<---- t_SU_STA ---->|
SDA:    ├─────────────────────┐           
        |                     └─ bit 0
SCL:    ├─────────────────────┴───────────┐
        |                                 └─────...
        START                 Address(0x50=0101000) + Write(0)
        
        Bit 0      Bit 1      Bit 2      Bit 3      Bit 4
SDA: ─┐         ┌──────┐         ┌──────┐────...
      └─────────┘      └─────────┘      
SCL: ─┐         ┌──────┐         ┌──────┐
      └─────────┘      └─────────┘      └──────...
      
       t_LOW   t_HIGH  t_LOW   t_HIGH
       
        ACK (9th bit)
SCL: ─┐                           ┌──────┐
      └───────────────────────────┘      
SDA: ─────────────────────────────┐
                                  └──(slave pulls low)

        Data Byte (0xA5)
SDA: ─┐                     ┌──────┐
      └─────────────────────┘      
SCL: ─┐   ... (8 bits) ...  ┌──────┐
      └───────────────────────┘      

        STOP Condition
        |<t_SU_STO>|
SDA:    └─────────────────┐
                          |
SCL:             ┌────────┘
                 └─────────────┐
```

Each bit on SDA is valid only while SCL is HIGH; SDA transitions are only permitted while SCL is LOW (except for the intentional START/STOP transitions, which are defined as violations of this rule). The bit period is $T_{bit} = t_{LOW} + t_{HIGH}$.

### 5.4.6 Clock Stretching

Clock stretching allows any device on the bus (master or slave) to temporarily halt communication by holding SCL LOW. The master must monitor SCL and wait for it to return HIGH before proceeding to the next clock pulse. This mechanism enables:
- **Slave processing**: A slave can acquire SCL to perform internal operations before responding
- **Arbitration recovery**: Prevents data corruption during arbitration
- **Power management**: Devices can slow down clock as needed

A slave holding SCL LOW can cause the master to wait indefinitely if the slave malfunctions. Recovery requires a bus reset (9 clock pulses on SCL with SDA released).

### 5.4.7 Arbitration

When multiple masters attempt to drive the bus simultaneously, collision avoidance occurs on the SDA line. Each master monitors SDA after writing a bit; if SDA doesn't match the expected value (i.e., a dominant LOW from another master), the master ceases transmission and becomes a slave. This wired-AND arbitration ensures the device with the lower address (more LOWs) wins.

### 5.4.8 Bus Capacitance Limit

The I²C specification limits bus capacitance to $C_{bus} \leq 400 \text{ pF}$ in standard mode. This constraint stems from:
1. Rise time requirements (slower rise times degrade timing margins)
2. Output current limitations of slave devices

For a bus with multiple devices, the total capacitance includes device pin capacitance and PCB trace capacitance. The maximum bus length can be estimated:
$$L_{max} = \frac{C_{max} - \sum C_{device}}{C_{cable\_per\_meter}}$$

For example, if the maximum cable is 0.05 pF/mm (50 pF/m) and total device capacitance is 50 pF, the max length is $(400 - 50) / 50 = 7$ meters.

### 5.4.9 ArduinoCore Wire Library Implementation

The Arduino Wire library provides a high-level interface to the I²C peripheral:

```cpp
#include <Wire.h>
#include <MPU6050.h>  // Example: InvenSense MPU6050 6-axis IMU

MPU6050 mpu;

void setup() {
  Serial.begin(115200);
  Wire.begin();                    // Initialize I2C as master, SCL=A5, SDA=A4 (AVR)
  Wire.setClock(400000);           // Set to Fast mode (400 kHz)
  
  // Initialize MPU6050
  mpu.initialize();
  if (!mpu.testConnection()) {
    Serial.println("MPU6050 connection failed");
    while (1);
  }
  Serial.println("MPU6050 ready");
}

void loop() {
  // Read accelerometer data
  int16_t ax, ay, az;
  mpu.getAcceleration(&ax, &ay, &az);
  
  // Convert to g (±2g range, 16384 LSB/g)
  float ax_g = ax / 16384.0;
  float ay_g = ay / 16384.0;
  float az_g = az / 16384.0;
  
  Serial.print("Accel(g): ");
  Serial.print(ax_g, 3); Serial.print(", ");
  Serial.print(ay_g, 3); Serial.print(", ");
  Serial.println(az_g, 3);
  
  delay(100);
}
```

**Manual Register Read Example** (without library):

```cpp
#include <Wire.h>

#define MPU6050_ADDR 0x68
#define ACCEL_XOUT_H 0x3B

void setup() {
  Serial.begin(115200);
  Wire.begin();
  Wire.setClock(400000);
}

void loop() {
  // Read 6 bytes of accelerometer data
  Wire.beginTransmission(MPU6050_ADDR);
  Wire.write(ACCEL_XOUT_H);        // Register address
  Wire.endTransmission(false);      // Repeated START
  
  Wire.requestFrom(MPU6050_ADDR, 6); // Request 6 bytes
  
  int16_t accel_x = (Wire.read() << 8) | Wire.read();
  int16_t accel_y = (Wire.read() << 8) | Wire.read();
  int16_t accel_z = (Wire.read() << 8) | Wire.read();
  
  Serial.print("AX: "); Serial.print(accel_x);
  Serial.print(", AY: "); Serial.print(accel_y);
  Serial.print(", AZ: "); Serial.println(accel_z);
  
  delay(100);
}
```

### 5.4.10 Common Issues and Solutions

**Bus Lockup**: If a device (especially a slave) is reset while holding SDA LOW, the bus becomes stuck. The I²C specification provides a recovery procedure: assert 9 SCL pulses manually to allow any slave to complete its transaction.

```cpp
// Emergency bus unlock (GPIO toggle)
void unlock_i2c_bus() {
  pinMode(A5, OUTPUT);  // SCL
  pinMode(A4, OUTPUT);  // SDA
  
  // Release both lines
  digitalWrite(A5, HIGH);
  digitalWrite(A4, HIGH);
  
  // Generate 9 clock pulses
  for (int i = 0; i < 9; i++) {
    digitalWrite(A5, LOW);
    delayMicroseconds(10);
    digitalWrite(A5, HIGH);
    delayMicroseconds(10);
  }
  
  // Issue STOP condition
  digitalWrite(A4, LOW);
  delayMicroseconds(10);
  digitalWrite(A5, HIGH);
  delayMicroseconds(10);
  digitalWrite(A4, HIGH);
  
  // Re-initialize Wire
  Wire.begin();
}
```

**Level Shifting (3.3V to 5V)**: If mixing 3.3V and 5V devices, a level shifter is required. Resistive dividers on the 5V side (e.g., 10kΩ to 5V, 10kΩ to GND) reduce 5V logic to ~2.5V, within the 3.3V threshold. For bidirectional signals, a dedicated level shifter IC (e.g., TXB0108) is safer.

**Address Collision**: Always verify slave addresses to avoid conflicts. The default address for many sensors (0x68 for MPU6050) conflicts with other devices; use address pins to select alternate addresses if multiple identical sensors are present.

---

### 5.4.11 AHT2x Temperature/Humidity Sensor — Practical I2C Example

The AHT20/AHT21 are low-cost I2C temperature and humidity sensors with integrated 20-bit ADCs and CRC8 checksum validation, making them ideal for environmental monitoring applications.

**Device Specifications:**

- **I2C Address:** 0x38 (or 0x39 via ADDR pin)
- **Supply voltage:** 2.4–5.5V
- **Measurement range (T):** -40°C to +85°C, accuracy ±0.3°C
- **Measurement range (RH):** 0–100%, accuracy ±2% RH
- **Output:** 20-bit raw values for both temperature and humidity
- **Conversion time:** 80 ms after measurement trigger
- **Data format:** 7 bytes (status byte + 3 bytes RH + 3 bytes T + CRC8)

**Conversion Formulas:**

From the 20-bit raw ADC values ($S_{RH}$ and $S_T$), temperature and relative humidity are computed as:

$$RH [\%] = \frac{S_{RH}}{2^{20}} \times 100$$

$$T [°C] = \frac{S_T}{2^{20}} \times 200 - 50$$

**Example Calculation:**

For $S_{RH} = 655360$ (approximately midscale) and $S_T = 819200$:

$$RH = \frac{655360}{1048576} \times 100 = 62.5\%$$

$$T = \frac{819200}{1048576} \times 200 - 50 = 156.25 - 50 = 106.25°C$$

(Note: The second value is out of device operating range, used for illustration.)

**Protocol Sequence:**

1. Write trigger byte (0xAC 0x33 0x00) to initiate measurement
2. Wait ≥80 ms for conversion
3. Read 7 bytes: status (1) + humidity (3) + temperature (3) + CRC8 (1)
4. Extract 20-bit RH from bytes 1-3 (bits 19-0)
5. Extract 20-bit T from bytes 3-6 (bits 19-0), skipping status bits

**ArduinoCore Raw I2C Read Example:**

```cpp
#include <Wire.h>

#define AHT20_ADDR 0x38

void readAHT20(float &temperature, float &humidity) {
  // Step 1: Trigger measurement
  Wire.beginTransmission(AHT20_ADDR);
  Wire.write(0xAC);  // Command: trigger measurement
  Wire.write(0x33);  // Parameter 1 (mode)
  Wire.write(0x00);  // Parameter 2 (mode)
  Wire.endTransmission();
  
  // Step 2: Wait for conversion
  delay(80);  // 80 ms minimum
  
  // Step 3: Read 7 bytes
  Wire.requestFrom(AHT20_ADDR, 7);
  
  uint8_t data[7];
  for (int i = 0; i < 7; i++) {
    if (Wire.available()) {
      data[i] = Wire.read();
    }
  }
  
  // Step 4: Extract 20-bit RH (bytes 1-3)
  // Humidity occupies bits [19:0] across bytes 1-2 (partial), byte 2 (full), byte 3 (partial)
  uint32_t rh_raw = ((uint32_t)data[1] << 12) | ((uint32_t)data[2] << 4) | (data[3] >> 4);
  humidity = (rh_raw / 1048576.0) * 100.0;
  
  // Step 5: Extract 20-bit T (bytes 3-6)
  // Temperature occupies bits [19:0] across byte 3 (partial), bytes 4-5 (full), byte 6 (partial)
  uint32_t t_raw = (((uint32_t)data[3] & 0x0F) << 16) | ((uint32_t)data[4] << 8) | data[5];
  temperature = (t_raw / 1048576.0) * 200.0 - 50.0;
  
  // Step 6: Validate CRC8 (optional)
  uint8_t crc_received = data[6];
  uint8_t crc_computed = computeCRC8(data, 6);
  if (crc_received != crc_computed) {
    Serial.println("AHT20 CRC error!");
  }
}

uint8_t computeCRC8(uint8_t *data, uint8_t len) {
  uint8_t crc = 0xFF;
  for (int i = 0; i < len; i++) {
    crc ^= data[i];
    for (int j = 0; j < 8; j++) {
      if (crc & 0x80) {
        crc = (crc << 1) ^ 0x31;  // Polynomial 0x31 (CRC-8)
      } else {
        crc <<= 1;
      }
    }
  }
  return crc;
}

void setup() {
  Serial.begin(115200);
  Wire.begin();
  Wire.setClock(100000);  // Standard I2C mode
}

void loop() {
  float temp, humidity;
  readAHT20(temp, humidity);
  
  Serial.print("Temperature: ");
  Serial.print(temp, 1);
  Serial.print(" C, Humidity: ");
  Serial.print(humidity, 1);
  Serial.println(" %");
  
  delay(2000);  // Read every 2 seconds
}
```

**CRC-8 Polynomial (AHT20):**

The AHT20 uses CRC-8 with polynomial $G(x) = x^8 + x^5 + x^4 + 1$ (0x31). The computation shifts and XORs as shown in the `computeCRC8()` function above.

---

## See Also

- [[SPI Protocol]]
- [[UART Protocol]]
- [[Microcontroller Platforms]]
- [[1-Wire Protocol]]

