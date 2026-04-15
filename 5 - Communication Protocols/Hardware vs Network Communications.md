---
title: "Hardware vs Network Communications"
aliases:
  - "Hardware Comms vs Network Comms"
  - "Communication Layers"
tags:
  - protocol
  - hardware-comms
  - network-comms
  - osi-model
  - embedded
  - board-level
  - tcp-ip
created: 2026-04-15
---

## Hardware Communications vs Network Communications

In embedded and IoT systems, "communication" spans two fundamentally different domains. Understanding where one ends and the other begins is critical for designing reliable systems.

**Hardware communications** move raw bits between chips on the same PCB or between nearby boards over short copper traces. **Network communications** move structured data between devices — potentially across buildings, cities, or continents — using layered protocol stacks.

The boundary between them maps roughly onto the OSI model:

```
┌──────────────────────────────────────────────────┐
│  Layer 7  Application    MQTT, CoAP, HTTP        │  ← Network
│  Layer 6  Presentation   JSON, CBOR, Protobuf    │    Communications
│  Layer 5  Session        TLS, DTLS               │
│  Layer 4  Transport      TCP, UDP                 │
│  Layer 3  Network        IP (IPv4/IPv6)           │
├──────────────────────────────────────────────────┤
│  Layer 2  Data Link      Ethernet MAC, Wi-Fi MAC │  ← Boundary
│  Layer 1  Physical       PHY, RF, copper, fiber  │
├──────────────────────────────────────────────────┤
│  (Below OSI)  Bus-level  I2C, SPI, UART, 1-Wire │  ← Hardware
│                          CAN, RS-485, RS-232     │    Communications
└──────────────────────────────────────────────────┘
```

---

## 1. Hardware Communications — Fundamentals

Hardware communication protocols operate at the electrical level. There is no IP address, no routing, no packet fragmentation. The master (or transmitter) directly controls the electrical state of shared wires.

### 1.1 Core Principle: Voltage Transitions Carry Data

Every hardware protocol encodes bits as voltage transitions on conductors. The fundamental relationship is:

$$t_{bit} = \frac{1}{f_{clock}} \quad \text{(synchronous)}$$

$$t_{bit} = \frac{1}{\text{Baud Rate}} \quad \text{(asynchronous)}$$

The maximum data rate is limited by the electrical characteristics of the physical medium — specifically the **RC time constant** of the trace:

$$\tau = R_{trace} \times C_{trace}$$

$$f_{max} \approx \frac{0.35}{t_{rise}} \quad \text{where } t_{rise} \approx 2.2\tau$$

This is why hardware protocols top out at tens of MHz over PCB traces, while network protocols achieve Gbps by using advanced modulation, equalization, and differential signaling at the PHY layer.

### 1.2 Synchronous vs Asynchronous

The fundamental divide in hardware communications:

**Synchronous** — a dedicated clock line defines when data is valid.

| Property | [[SPI Protocol\|SPI]] | [[I2C Protocol\|I2C]] |
|----------|------|------|
| Clock line | SCK (master generates) | SCL (master generates, slave can stretch) |
| Data valid | On clock edge (CPOL/CPHA) | During SCL HIGH |
| No baud rate agreement needed | ✓ | ✓ |
| Sampling error | 0% (clock-referenced) | 0% (clock-referenced) |

**Asynchronous** — no clock line; both sides must pre-agree on timing.

| Property | [[UART Protocol\|UART]] | [[1-Wire Protocol\|1-Wire]] |
|----------|--------|----------|
| Clock line | None | None |
| Timing reference | Baud rate (both sides must match ±2%) | Time-slot duration (µs-level) |
| Synchronization | START bit re-syncs each frame | Reset pulse re-syncs each transaction |
| Sampling error | Accumulates over frame bits | Minimal (short slots) |

The baud rate error budget for UART is derived from the requirement that by the last bit (the stop bit, bit 9 in a 10-bit frame), the cumulative timing drift must be less than half a bit period:

$$\text{Error}_{max} = \frac{0.5}{N_{bits}} = \frac{0.5}{10} = 5\%$$

In practice, ±2% is the safe limit to account for oscillator drift on both sides.

### 1.3 Bus Topology Comparison

```
Point-to-Point (UART, RS-232):
    ┌────┐  TX ──→ RX  ┌────┐
    │ MCU├─────────────┤Dev │
    │    ├─────────────┤    │
    └────┘  RX ←── TX  └────┘
    Only 2 devices. Full duplex. Simple.

Multi-Drop Bus (I2C, 1-Wire, CAN, RS-485):
              Vcc
               │
              R_p (pull-up)
               │
    ┌────┐    BUS    ┌────┐    ┌────┐
    │ M  ├────┤──────┤ S1 ├────┤ S2 │
    └────┘    │      └────┘    └────┘
             GND
    Addressing required. Half duplex. Scalable.

Star (SPI with independent CS):
    ┌────┐  MOSI ──→  ┌────┐
    │    ├─ MISO ←──  │ S1 │
    │    ├─ SCK  ──→  │    │
    │ M  ├─ CS1  ──→  └────┘
    │    │
    │    ├─ MOSI ──→  ┌────┐
    │    ├─ MISO ←──  │ S2 │
    │    ├─ SCK  ──→  │    │
    │    ├─ CS2  ──→  └────┘
    └────┘
    No addressing. Full duplex. Wire-heavy.
```

### 1.4 Addressing Mechanisms

Hardware protocols that share a bus need some way to select which device is being addressed:

| Protocol | Addressing | Address Space |
|----------|-----------|---------------|
| [[SPI Protocol\|SPI]] | Physical (CS pin per device) | Limited by MCU GPIO count |
| [[I2C Protocol\|I2C]] | Logical (7-bit address in data) | 112 usable addresses |
| [[UART Protocol\|UART]] | None (point-to-point) | N/A |
| [[1-Wire Protocol\|1-Wire]] | 64-bit ROM code per device | $2^{48}$ unique serial numbers |
| CAN | Message ID (not device address) | 2048 (11-bit) or 537M (29-bit) |
| RS-485/Modbus | Slave ID (1-247) | 247 devices |

The fundamental trade-off: **physical addressing** (SPI CS pins) is zero-overhead but doesn't scale, while **logical addressing** (I2C, Modbus) adds protocol overhead but scales freely.

### 1.5 Signal Integrity at the Hardware Level

For board-level protocols, signal integrity is governed by the transmission line model when:

$$l_{trace} > \frac{\lambda}{10} = \frac{v_{prop}}{10 \times f_{signal}}$$

where $v_{prop} = c / \sqrt{\epsilon_{eff}} \approx 0.5c \approx 1.5 \times 10^8$ m/s on FR-4 ($\epsilon_r \approx 4.2$).

For a 10 MHz SPI clock: $\lambda/10 = 1.5$ m — so any trace under 1.5 m is fine. But for 50 MHz SPI: $\lambda/10 = 0.3$ m — now even a 30 cm flex cable needs impedance matching.

**Reflection coefficient** at an impedance discontinuity:

$$\Gamma = \frac{Z_L - Z_0}{Z_L + Z_0}$$

An unterminated trace ($Z_L = \infty$) gives $\Gamma = 1$ — full reflection, meaning signal ringing and potential data corruption.

### 1.6 Summary Table: Hardware Protocols

| Protocol | Wires | Speed | Distance | Duplex | Topology | Use Case |
|----------|-------|-------|----------|--------|----------|----------|
| [[SPI Protocol\|SPI]] | 4+ | 1–50+ MHz | < 30 cm | Full | Star | ADC, flash, display |
| [[I2C Protocol\|I2C]] | 2 | 100 kHz–3.4 MHz | < 1 m | Half | Bus | Sensors, EEPROM |
| [[UART Protocol\|UART]] | 2 | 9.6–921.6 kbps | < 15 m | Full | Point | Debug, GPS, modem |
| [[1-Wire Protocol\|1-Wire]] | 1 | 16 kbps | < 100 m | Half | Bus | Temp sensors |
| CAN | 2 (diff) | 1 Mbps | < 1 km | Half | Bus | Automotive, industrial |
| RS-485 | 2 (diff) | 10 Mbps | < 1.2 km | Half | Bus | Industrial, SCADA |

---

## 2. Network Communications — Fundamentals

Network communications add **abstraction layers** on top of the physical medium. Instead of raw voltage transitions, data is organized into packets with headers, addresses, checksums, and routing information.

### 2.1 Core Principle: Layered Protocol Stack

The TCP/IP model (used in virtually all IoT) has 4 functional layers:

```
┌─────────────────────────────────────────┐
│ Application    │ MQTT, CoAP, HTTP       │  ← Your IoT data
├─────────────────────────────────────────┤
│ Transport      │ TCP (reliable stream)  │  ← Delivery guarantee
│                │ UDP (unreliable dgram) │
├─────────────────────────────────────────┤
│ Internet       │ IPv4 / IPv6            │  ← Global addressing
├─────────────────────────────────────────┤
│ Network Access │ Ethernet, Wi-Fi, PPP   │  ← Physical delivery
└─────────────────────────────────────────┘
```

Each layer adds a header, increasing overhead. For a 10-byte sensor reading published to topic `sensors/temp` over MQTT/TCP/IP/Wi-Fi:

$$\text{Overhead} = \underbrace{30}_{\text{Wi-Fi MAC}} + \underbrace{20}_{\text{IP}} + \underbrace{20}_{\text{TCP}} + \underbrace{16}_{\text{MQTT}} = 86 \text{ bytes}$$

The MQTT overhead includes the fixed header (2 bytes) plus the variable header — topic length field (2 bytes) and the topic string itself (12 bytes for `sensors/temp`). This is often underestimated.

**Protocol efficiency**:

$$\eta = \frac{\text{Payload}}{\text{Payload} + \text{Overhead}} = \frac{10}{10 + 86} = 10.4\%$$

For comparison, sending 10 bytes over I2C: overhead = 2 bytes (address + register) → $\eta = 83\%$. This is why hardware protocols are preferred for local sensor reads, and network protocols are reserved for device-to-device or device-to-cloud communication.

### 2.2 Addressing: Local vs Global

**Hardware addressing** is flat and local — an I2C address `0x68` only means something on that specific bus.

**Network addressing** is hierarchical and globally routable:

| Layer | Address | Scope | Example |
|-------|---------|-------|---------|
| Data Link (L2) | MAC address | Local network segment | `AA:BB:CC:DD:EE:FF` |
| Network (L3) | IP address | Global or LAN (routable) | `192.168.1.50` (LAN) / `203.0.113.5` (WAN) |
| Transport (L4) | Port number | Per-device service | `:1883` (MQTT) |
| Application (L7) | Topic / URI | Per-application | `/sensors/temp` |

The MAC address is burned into the Wi-Fi/Ethernet chip (L2). The IP address is assigned by DHCP or configured statically (L3). The port number identifies which service handles the packet (L4). The MQTT topic or HTTP URI identifies the specific data stream (L7).

**Address Resolution Protocol (ARP)** bridges L2 and L3:

$$\text{ARP: "Who has } 192.168.1.1\text{?" → "I do, my MAC is AA:BB:CC:DD:EE:FF"}$$

### 2.3 Reliable vs Unreliable Transport

This is the fundamental transport-layer decision in embedded networking:

**TCP (Transmission Control Protocol)** — reliable, ordered, connection-oriented:

```
SYN →          ← SYN-ACK         → ACK         (3-way handshake)
DATA(seq=1) →  ← ACK(ack=2)                    (reliable transfer)
DATA(seq=2) →  ← ACK(ack=3)
FIN →          ← FIN-ACK         → ACK         (teardown)
```

TCP guarantees delivery via retransmission with exponential backoff:

$$t_{retransmit} = \text{RTO} \times 2^{n} \quad \text{where } \text{RTO} = \text{SRTT} + 4 \times \text{RTTVAR}$$

- $\text{SRTT}$ = smoothed round-trip time
- $\text{RTTVAR}$ = RTT variance
- $n$ = retransmission attempt number

**TCP overhead**: 20-byte header + 3-way handshake latency + ACK traffic. A single sensor reading requires minimum 7 packets for the full lifecycle (SYN, SYN-ACK, ACK+DATA, ACK, FIN, FIN-ACK, ACK).

**UDP (User Datagram Protocol)** — unreliable, unordered, connectionless:

```
DATA →         (sent and forgotten)
```

**UDP overhead**: 8-byte header, no handshake, no ACK. One packet, one sensor reading.

**Decision framework for embedded**:

| Factor | Use TCP | Use UDP |
|--------|---------|---------|
| Data loss acceptable? | No → TCP | Yes → UDP |
| Real-time constraint? | No → TCP | Yes → UDP |
| Battery powered? | No → TCP | Yes → UDP (less traffic) |
| Protocol on top | MQTT, HTTP → TCP | CoAP, DNS → UDP |
| Memory budget | > 10 KB → TCP | < 5 KB → UDP |

TCP's RAM cost comes from maintaining connection state (socket buffers, retransmission queues). On a constrained MCU like ESP32, each TCP connection costs ~10-16 KB of RAM.

### 2.4 The Embedded TCP/IP Stack

On a microcontroller, the TCP/IP stack is a software library — not a hardware feature. Common stacks:

| Stack | Size (ROM) | Size (RAM) | Used By |
|-------|-----------|-----------|---------|
| lwIP | 40–80 KB | 10–40 KB | ESP-IDF, STM32, Zephyr |
| uIP | 5–10 KB | 1–2 KB | Contiki (minimal) |
| NetX (ThreadX) | 10–30 KB | 5–15 KB | Azure RTOS |
| POSIX sockets | OS-dependent | OS-dependent | Linux-based gateways |

On ArduinoCore (ESP32), the lwIP stack is abstracted behind `WiFi.h` and `WiFiClient`:

```cpp
#include <WiFi.h>

WiFiClient client;

void setup() {
    WiFi.begin("SSID", "password");
    while (WiFi.status() != WL_CONNECTED) delay(500);
    
    // TCP connection — lwIP handles SYN/SYN-ACK/ACK internally
    if (client.connect("broker.local", 1883)) {
        client.write(mqttPacket, packetLen);
    }
}
```

Under the hood, `client.connect()` triggers the full TCP 3-way handshake through lwIP → Wi-Fi driver → RF hardware.

### 2.5 Network Latency Budget

The total latency for a sensor reading to reach the cloud:

$$t_{total} = t_{sample} + t_{process} + t_{stack} + t_{transmit} + t_{propagate} + t_{server}$$

Typical values for ESP32 → MQTT broker over Wi-Fi:

| Component | Typical | Description |
|-----------|---------|-------------|
| $t_{sample}$ | 1–10 ms | ADC conversion or I2C sensor read |
| $t_{process}$ | 0.1–1 ms | Filtering, formatting JSON |
| $t_{stack}$ | 1–5 ms | TCP/IP stack processing (lwIP) |
| $t_{transmit}$ | 0.5–2 ms | Wi-Fi frame transmission |
| $t_{propagate}$ | 1–50 ms | Network round-trip (LAN vs WAN) |
| $t_{server}$ | 1–100 ms | Broker processing, DB write |
| **Total** | **5–170 ms** | **End-to-end** |

Compare with hardware communication: an I2C sensor read takes 0.2–1 ms total. The network adds 10–100× latency, which is why [[Gateway Design and Edge Computing|edge computing]] processes time-critical control locally and only sends aggregated data over the network.

---

## 3. Where Hardware Meets Network — The Gateway Pattern

In a real IoT system, both communication types coexist. The **gateway** is the node where hardware protocols terminate and network protocols begin:

```
┌──────────┐  I2C   ┌──────────────────────────────┐  MQTT/TCP   ┌────────┐
│ Temp     ├───────→│                              ├────────────→│        │
│ Sensor   │        │     ESP32 Gateway            │             │ Cloud  │
└──────────┘        │                              │  Wi-Fi      │ Broker │
┌──────────┐  SPI   │  ┌────────┐  ┌───────────┐  │             │        │
│ ADC      ├───────→│  │Hardware│→ │ TCP/IP    │  ├────────────→│        │
│ MCP3008  │        │  │ Driver │  │ Stack     │  │             └────────┘
└──────────┘        │  └────────┘  └───────────┘  │
┌──────────┐  UART  │                              │
│ GPS      ├───────→│  Local processing:           │
│ Module   │        │  - Filtering, averaging      │
└──────────┘        │  - Protocol translation      │
┌──────────┐  RS485 │  - Edge decisions            │
│ Modbus   ├───────→│  - Buffering for offline     │
│ Meter    │        └──────────────────────────────┘
└──────────┘
```

**Data flow through the gateway**:

1. **Hardware read**: MCU reads sensor via I2C/SPI → raw bytes in register
2. **Processing**: Convert raw → engineering units, apply filter
3. **Serialization**: Pack into JSON/CBOR payload
4. **Network transmit**: MQTT publish over TCP/IP over Wi-Fi

**ArduinoCore example** — reading I2C sensor, publishing over MQTT:

```cpp
#include <Wire.h>
#include <WiFi.h>
#include <PubSubClient.h>

#define BME280_ADDR 0x76

WiFiClient espClient;
PubSubClient mqtt(espClient);

void setup() {
    // Hardware layer
    Wire.begin(21, 22);           // I2C on GPIO21 (SDA), GPIO22 (SCL)
    Wire.setClock(400000);        // Fast mode: 400 kHz
    
    // Network layer
    WiFi.begin("MyNetwork", "password");
    while (WiFi.status() != WL_CONNECTED) delay(500);
    mqtt.setServer("broker.local", 1883);
    mqtt.connect("esp32-gateway");
}

void loop() {
    // ─── Hardware Communication (I2C) ───
    Wire.beginTransmission(BME280_ADDR);
    Wire.write(0xF7);            // Start register for burst read
    Wire.endTransmission();
    Wire.requestFrom(BME280_ADDR, 8);
    
    uint8_t raw[8];
    for (int i = 0; i < 8; i++) raw[i] = Wire.read();
    
    // ─── Local Processing ───
    float temperature = compensateTemp(raw);  // Apply calibration
    float pressure    = compensatePres(raw);
    
    // ─── Network Communication (MQTT over TCP/IP over Wi-Fi) ───
    char payload[64];
    snprintf(payload, sizeof(payload),
             "{\"temp\":%.2f,\"pres\":%.1f}", temperature, pressure);
    
    mqtt.publish("sensors/env/bme280", payload);
    mqtt.loop();
    
    delay(5000);
}
```

This single sketch crosses the entire communication stack: I2C bus timing at 400 kHz (hardware) → JSON serialization → MQTT QoS 0 → TCP segment → IP packet → Wi-Fi frame → RF transmission (network).

---

## 4. Key Differences at a Glance

| Aspect | Hardware Comms | Network Comms |
|--------|---------------|---------------|
| **Scope** | Chip-to-chip, board-to-board | Device-to-device, device-to-cloud |
| **Distance** | cm to ~1 km (RS-485) | LAN to global |
| **Addressing** | Pin (CS), 7-bit (I2C), none (UART) | 48-bit MAC, 32/128-bit IP, 16-bit port |
| **Routing** | None (direct wire) | Multi-hop (IP routing tables) |
| **Overhead** | 1–3 bytes (address + control) | 50–100+ bytes (MAC + IP + TCP + app) |
| **Latency** | µs to ms | ms to hundreds of ms |
| **Reliability** | Wire-level (CRC, ACK bit) | Protocol-level (TCP retransmit, MQTT QoS) |
| **Error model** | Bit errors from noise/reflections | Packet loss, reordering, duplication |
| **Power** | µA (bus idle) | mA–hundreds mA (radio active) |
| **Stack complexity** | Register-level driver (~1 KB code) | Full TCP/IP stack (~40–80 KB) |
| **Clock** | Explicit (SCK) or agreed (baud) | NTP/PTP synchronized |
| **Security** | None (trusted PCB) | TLS, DTLS, certificate pinning |
| **Typical data** | Raw register values, ADC counts | Structured payloads (JSON, CBOR) |
| **Standards body** | NXP (I2C), Motorola (SPI), TIA (RS-485) | IETF (TCP/IP), IEEE (802.11/802.3) |

---

## 5. Energy Cost Comparison

For battery-powered IoT, the energy per bit transmitted is the critical metric:

$$E_{bit} = \frac{P_{active} \times t_{transaction}}{N_{bits}}$$

| Protocol | $P_{active}$ | $t_{transaction}$ (100 bytes) | $E_{bit}$ |
|----------|-------------|-------------------------------|-----------|
| I2C (400 kHz) | ~1 mW | 2 ms | ~2.5 nJ |
| SPI (10 MHz) | ~5 mW | 80 µs | ~0.5 nJ |
| UART (115200) | ~3 mW | 8.7 ms | ~33 nJ |
| BLE (1 Mbps) | ~30 mW | 2 ms (incl. IFS + overhead) | ~75 nJ |
| Wi-Fi (54 Mbps) | ~200 mW | 5 ms (incl. CSMA + ACK) | ~1250 nJ |
| LoRa (SF7) | ~100 mW | 36 ms | ~4500 nJ |

Note: BLE and Wi-Fi transaction times include protocol overhead (inter-frame spacing, contention, ACKs) not just raw data transmission. Wi-Fi in particular has significant wake-up and association overhead for duty-cycled devices.

Key insight: network protocols cost 10–1000× more energy per bit than hardware protocols, because of radio power, protocol overhead (handshakes, headers), and stack processing time. This is why the [[Gateway Design and Edge Computing|gateway pattern]] aggregates many local hardware reads into fewer network transmissions.

---

## 6. Security Considerations

**Hardware communications** have no built-in security. An I2C or SPI bus on a PCB is considered a trusted domain — if an attacker has physical access to your board, security at the bus level is the least of your concerns.

**Network communications** traverse untrusted media (Wi-Fi, internet). Security is essential:

| Layer | Threat | Mitigation |
|-------|--------|------------|
| Data Link | Wi-Fi eavesdropping, MAC spoofing | WPA3 encryption, 802.1X authentication |
| Network | IP spoofing, routing attacks | IPsec, firewall rules, VPN |
| Transport | MITM, connection hijacking | TLS 1.3 / DTLS, certificate pinning |
| Application | Unauthorized publish/subscribe | MQTT ACL, API keys, OAuth2 |

**TLS handshake cost on ESP32**:

$$t_{TLS} \approx 1\text{–}3 \text{ seconds (RSA-2048)} \quad \text{or} \quad 200\text{–}500 \text{ ms (ECC P-256)}$$

$$\text{RAM} \approx 40\text{–}60 \text{ KB per TLS session}$$

This is why IoT devices prefer **MQTT with persistent TLS connections** — pay the handshake cost once, then reuse the session for thousands of publish/subscribe operations.

---

## See Also

- [[I2C Protocol]]
- [[SPI Protocol]]
- [[UART Protocol]]
- [[1-Wire Protocol]]
- [[Industrial Protocols]]
- [[Wireless Protocols]]
- [[IoT Application Protocols]]
- [[Gateway Design and Edge Computing]]
- [[Signal Integrity and EMI-EMC Fundamentals]]
- [[Communication Protocols MOC]]
