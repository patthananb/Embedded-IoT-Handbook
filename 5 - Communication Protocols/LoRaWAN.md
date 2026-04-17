---
title: "LoRaWAN"
aliases:
  - "LoRa"
tags:
  - protocol
  - wireless
  - lorawan
created: 2026-04-17
---

# LoRaWAN

Long-range (2-10 km urban, 10+ km rural) using chirp spread spectrum.

**CSS Modulation:**

Chirp sweep: $f(t) = f_0 + \frac{BW}{T_s} \times t$

**Spreading Factor (SF):**

$SF \in \{7, 8, 9, 10, 11, 12\}$

Symbol time: $T_s = \frac{2^{SF}}{BW}$

Data rate: $DR = SF \times \frac{BW}{2^{SF}}$ bits/symbol

Processing gain: $10\log_{10}(2^{SF}) = 3.01 \times SF$ dB

**Time-on-Air:**

$$T_{oA} = T_{preamble} + T_{payload}$$

Preamble symbols: $N_{preamble} = 8.25$ -> $T_{preamble} = 10.5 \times T_s$

Payload symbols:

$$N_{symbols} \approx \left\lceil \frac{8 \times PL}{4(SF - 2DE)} \right\rceil + 12$$

Where:
- $PL$ = payload length (bytes)
- $DE$ = low data rate optimization (1 if SF>=11)

$$T_{payload} = N_{symbols} \times T_s$$

**Example** (SF=12, BW=125 kHz, PL=20 bytes):
- $T_s = 32.768$ ms
- $N_{symbols} \approx 16$
- $T_{payload} = 524.3$ ms
- $T_{preamble} = 344.1$ ms
- **Total ~868 ms**

**Link Budget:** ~157 dB (exceptional range)

Sensitivity: -130 dBm (SF12, BW=125kHz)

**Data Rate vs. Range:**

Spreading Factor determines range-data rate trade-off: SF7 = 5.47 kbps, ~8 km; SF8 = 2.44 kbps, ~12 km; SF9 = 1.22 kbps, ~14 km; SF10 = 610 bps, ~16 km; SF11 = 305 bps, ~18 km; SF12 = 153 bps, ~20 km (max). Doubling SF increases range approximately 2.5× but halves the data rate.

**Classes:**

- **Class A**: Uplink anytime, downlink after uplink (1-2s delay)
- **Class B**: Scheduled downlink slots
- **Class C**: Continuous receiver (highest power)

**Duty Cycle:**

Regional limits:
- Europe: 1% max ($T_{on} \le T_{total}/100$)
- US: 10-50% (sub-band dependent)
- Dwell time: max 400 ms continuous per region

**Adaptive Data Rate (ADR) Algorithm:**

ADR adjusts SF and TX power to optimize range and battery life. If uplink success rate exceeds a threshold, SF decreases (increasing data rate and reducing time-on-air). If uplink failures exceed a threshold, SF increases (improving range and reliability). TX power is adjusted based on link margin = RX power − RX sensitivity, targeting a 10 dB margin. ADR index calculation: $$\text{ADR\_index} = \frac{\text{SNR} + \text{Link\_Margin}}{3 \text{ dB/step}}$$

**Frequency Plans:**

**EU868 (Europe):**
- Uplink: 3 default channels (868.1, 868.3, 868.5 MHz)
- Bandwidth: 125 kHz
- SFs: 7-12
- Max TX power: 14 dBm (25 mW)
- Duty cycle: 1%

**US915 (North America):**
- Uplink: 64 channels (902-928 MHz)
- 8 channels per sub-band (500 kHz spacing)
- Bandwidth: 125 kHz
- SFs: 7-10 (915 MHz can't use SF11/12)
- Max TX power: 30 dBm (1 W)
- Duty cycle: 10-50% (sub-band dependent)

**ArduinoCore Example - LoRa with SX1276/SX1278 (Arduino with LoRa library):**

```cpp
#include <LoRa.h>
#include <SPI.h>

// LoRa pin definitions (adjust per your board)
#define SCK 5
#define MISO 19
#define MOSI 27
#define SS 18
#define RST 14
#define DIO0 26

// LoRaWAN parameters
#define FREQUENCY 868E6           // 868 MHz for Europe
#define SPREADING_FACTOR 9        // SF9
#define SIGNAL_BANDWIDTH 125E3    // 125 kHz
#define CODING_RATE 5             // 4/5
#define TX_POWER 20               // dBm

unsigned long lastSendTime = 0;
const long SEND_INTERVAL = 60000; // 1 minute

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  Serial.println("LoRa Sender");
  
  // SPI configuration
  SPI.begin(SCK, MISO, MOSI);
  
  // LoRa initialization
  LoRa.setPins(SS, RST, DIO0);
  
  if (!LoRa.begin(FREQUENCY)) {
    Serial.println("LoRa init failed. Check your connections.");
    while (1);
  }
  
  // Configure LoRa parameters
  LoRa.setSpreadingFactor(SPREADING_FACTOR);
  LoRa.setSignalBandwidth(SIGNAL_BANDWIDTH);
  LoRa.setCodingRate4(CODING_RATE);
  LoRa.setTxPower(TX_POWER);
  LoRa.enableCrc();
  
  Serial.println("LoRa initialized");
  printLoRaConfig();
}

void loop() {
  // Check for incoming packets
  int packetSize = LoRa.parsePacket();
  if (packetSize) {
    receiveLoRaPacket(packetSize);
  }
  
  // Send periodic packet
  if (millis() - lastSendTime > SEND_INTERVAL) {
    lastSendTime = millis();
    sendLoRaPacket();
  }
  
  delay(10);
}

void sendLoRaPacket() {
  Serial.println("Sending LoRa packet...");
  
  LoRa.beginPacket();
  
  // Construct payload (simple format)
  String payload = "ID:001,TEMP:22.5,HUM:45.3";
  LoRa.print(payload);
  
  if (LoRa.endPacket()) {
    Serial.println("Packet sent successfully");
    
    // Calculate time-on-air
    float timeOnAir = calculateTimeOnAir(payload.length());
    Serial.print("Time-on-Air: ");
    Serial.print(timeOnAir);
    Serial.println(" ms");
    
  } else {
    Serial.println("Failed to send packet");
  }
}

void receiveLoRaPacket(int packetSize) {
  Serial.println("Received LoRa packet:");
  
  String rxData = "";
  while (LoRa.available()) {
    rxData += (char)LoRa.read();
  }
  
  Serial.print("Payload: ");
  Serial.println(rxData);
  
  Serial.print("RSSI: ");
  Serial.print(LoRa.packetRssi());
  Serial.println(" dBm");
  
  Serial.print("SNR: ");
  Serial.print(LoRa.packetSnr());
  Serial.println(" dB");
  
  Serial.print("Frequency Error: ");
  Serial.print(LoRa.packetFrequencyError());
  Serial.println(" Hz");
}

void printLoRaConfig() {
  Serial.println("\n=== LoRa Configuration ===");
  Serial.print("Frequency: ");
  Serial.print(FREQUENCY / 1E6);
  Serial.println(" MHz");
  
  Serial.print("Spreading Factor: ");
  Serial.println(SPREADING_FACTOR);
  
  Serial.print("Bandwidth: ");
  Serial.print(SIGNAL_BANDWIDTH / 1000);
  Serial.println(" kHz");
  
  Serial.print("Coding Rate: 4/");
  Serial.println(CODING_RATE);
  
  Serial.print("TX Power: ");
  Serial.print(TX_POWER);
  Serial.println(" dBm");
}

// Calculate time-on-air (simplified)
float calculateTimeOnAir(int payloadLength) {
  // Preamble time
  float Ts = (1 << SPREADING_FACTOR) / SIGNAL_BANDWIDTH;  // Symbol time in ms
  
  float Tpreamble = 10.5 * Ts;  // 8.25 symbols + 2.25 guard
  
  // Payload time
  int nPayload = 8 * payloadLength / (4 * (SPREADING_FACTOR - 2));
  int nSymbols = nPayload + 12;  // Add header/CRC
  
  float Tpayload = nSymbols * Ts;
  
  float ToA = Tpreamble + Tpayload;
  
  return ToA;
}

// ADR simulation (simplified)
void adaptiveDataRate(int rxQuality) {
  // rxQuality: 0 (bad) to 10 (excellent)
  
  if (rxQuality > 8 && SPREADING_FACTOR > 7) {
    // Good signal, reduce SF to lower ToA
    Serial.println("ADR: Reducing SF for faster uplink");
    LoRa.setSpreadingFactor(SPREADING_FACTOR - 1);
  } else if (rxQuality < 3 && SPREADING_FACTOR < 12) {
    // Poor signal, increase SF for better range
    Serial.println("ADR: Increasing SF for better range");
    LoRa.setSpreadingFactor(SPREADING_FACTOR + 1);
  }
}

// Monitor duty cycle
float getDutyCyclePercent(unsigned long txDuration, unsigned long totalTime) {
  return (txDuration * 100.0) / totalTime;
}
```

---
## See Also
- [[Communication Protocols MOC]]
- [[Industrial IoT (IIoT)]]
