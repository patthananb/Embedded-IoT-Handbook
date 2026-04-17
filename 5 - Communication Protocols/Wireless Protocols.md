---
title: "Wireless Protocols"
aliases:
  - "BLE"
  - "Wi-Fi"
  - "Zigbee"
  - "LoRaWAN"
tags:
  - protocol
  - ble
  - wifi
  - zigbee
  - lorawan
  - wireless
created: 2026-04-14
---

## 5.2 Wireless Protocols

### BLE (Bluetooth Low Energy)

Low-power short-range with GAP (link layer) and GATT (data layer).

**GAP States:**

The advertiser broadcasts CON (connectable undirected) packets periodically (20–10240 ms interval). An initiator or scanner receives these packets and may initiate a connection request. Upon successful connection handshake, the two devices transition to Connected State, establishing a link with negotiated connection parameters.

**Connection Parameters:**

Connection interval: $T_{conn} \in [7.5, 4000] \text{ ms}$

Effective data rate: $f_{data} = \frac{\text{payload bytes}}{T_{conn}(1 + N_{latency})}$

**GATT Hierarchy:**

A Service (identified by 16-bit or 128-bit UUID) contains one or more Characteristics. Each Characteristic has a value, properties (read, write, notify, indicate), and optional descriptors including the Client Characteristic Configuration Descriptor (CCCD) for enabling notifications or indications.

**MTU Negotiation:**

Default: 23 bytes (3 ATT header + 20 payload)

Max ATT PDU: 255 bytes

$$MTU_{effective} = \min(MTU_{client}, MTU_{server})$$

Payload: $MTU_{effective} - 3$ bytes

**Power Consumption:**

$$E = P_{tx} \times t_{tx} + P_{rx} \times t_{rx} + P_{idle} \times t_{idle}$$

Example (1s interval):
- Tx: 10 µs × 1 mW = 10 nJ
- Rx: 1 ms × 8 mW = 8 µJ
- Idle: 999 ms × 20 µW = 20 µJ
- **Average: ~28 µW**

**Frequency Hopping:**

37 data channels, 3 advertising channels (2402, 2426, 2480 MHz)

Hop period: 625 µs

**PHY Modes:**
- **1M**: 1 Mbps, 2 µs/symbol
- **2M**: 2 Mbps, 1 µs/symbol
- **Coded (125/500 kbps)**: Extended range

**Advertising Packet Structure (31 bytes max):**

Each BLE advertising packet contains: Preamble (1 byte) | Access Code (4 bytes) | PDU Header (2 bytes) | Payload (0–31 bytes). The payload is structured as AD (Advertising Data) structures: [Length (1 byte)] [Type (1 byte)] [Data (variable)]. Common AD Types include: 0x01 = Flags; 0x02/0x03 = Incomplete/Complete 16-bit Service UUIDs; 0x06/0x07 = Incomplete/Complete 128-bit Service UUIDs; 0x08/0x09 = Shortened/Complete Local Name; 0x0A = TX Power; 0xFF = Manufacturer Specific Data.

Example beacon (iBeacon): 02 01 06 (Flags: LE General Discoverable, BR/EDR not supported) | 03 03 AA FE (UUID 0xFEAA Eddystone) | 1A FF 4C 00 02 15 (Manufacturer Apple iBeacon: 128-bit UUID + Major + Minor + RSSI).

**Connection Parameter Negotiation Formula:**

Target latency and power trade-off:

$$\text{Latency} = N_{peripheral\_latency} \times T_{connection\_interval}$$

Power consumption:
$$P_{avg} = f_{connect} \times (P_{tx} \times t_{tx} + P_{rx} \times t_{rx}) + P_{idle} \times (1 - f_{connect})$$

Where:
- $f_{connect} = \frac{1}{T_{connection\_interval}}$
- Typical: 50 ms interval, 500 µA TX, 5000 µA RX

Example: 50 ms interval, 8 mA RX for 1 ms:
$$P_{avg} = \frac{1}{0.05} \times (1 \text{ mA} \times 100 \text{ µs} + 8 \text{ mA} \times 1 \text{ ms}) + 10 \text{ µA} \times (1 - 0.02)$$
$$P_{avg} \approx 160 \text{ µA average}$$

**ArduinoCore Example - ESP32 BLE Server with Custom Service:**

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

// BLE UUIDs
#define SERVICE_UUID        "180A"  // Device Information Service
#define CHAR_UUID_TEMP      "2A6E"  // Temperature characteristic
#define CHAR_UUID_HUMIDITY  "2A6F"  // Humidity characteristic
#define CHAR_UUID_WRITE     "00000001-0000-1000-8000-00805f9b34fb"  // Custom write

BLEServer* pServer = NULL;
BLECharacteristic* pCharTemp = NULL;
BLECharacteristic* pCharHumidity = NULL;
BLECharacteristic* pCharWrite = NULL;
bool deviceConnected = false;
bool oldDeviceConnected = false;

class MyServerCallbacks: public BLEServerCallbacks {
    void onConnect(BLEServer* pServer) {
      deviceConnected = true;
      Serial.println("[BLE] Device connected");
      
      // Adjust connection parameters for fast communication
      esp_ble_conn_update_params_t conn_params = {};
      memcpy(conn_params.bda, pServer->getRemoteDeviceAddress(), 6);
      conn_params.min_int = 0x06;      // 7.5 ms (minimum)
      conn_params.max_int = 0x06;      // 7.5 ms (for low latency)
      conn_params.latency = 0;
      conn_params.timeout = 400;       // 4000 ms supervision timeout
      esp_ble_gap_update_conn_params(&conn_params);
    };
    
    void onDisconnect(BLEServer* pServer) {
      deviceConnected = false;
      Serial.println("[BLE] Device disconnected");
    }
};

class MyCharCallbacks: public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pCharacteristic) {
      std::string rxValue = pCharacteristic->getValue();
      
      if (rxValue.length() > 0) {
        Serial.print("[BLE Write] Received: ");
        for (int i = 0; i < rxValue.length(); i++) {
          Serial.print((char)rxValue[i]);
        }
        Serial.println();
        
        // Echo back
        pCharWrite->setValue(rxValue);
      }
    }
    
    void onRead(BLECharacteristic *pCharacteristic) {
      Serial.println("[BLE Read] Characteristic read");
    }
};

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("BLE Server Starting...");
  
  // Initialize BLE device
  BLEDevice::init("ESP32_BLE_Server");
  
  // Create BLE Server
  pServer = BLEDevice::createServer();
  pServer->setCallbacks(new MyServerCallbacks());
  
  // Create BLE Service
  BLEService *pService = pServer->createService(SERVICE_UUID);
  
  // Create Temperature Characteristic (Read + Notify)
  pCharTemp = pService->createCharacteristic(
    CHAR_UUID_TEMP,
    BLECharacteristic::PROPERTY_READ | 
    BLECharacteristic::PROPERTY_NOTIFY |
    BLECharacteristic::PROPERTY_INDICATE
  );
  
  // Add Client Characteristic Configuration Descriptor for notifications
  pCharTemp->addDescriptor(new BLE2902());
  pCharTemp->setCallbacks(new MyCharCallbacks());
  
  // Create Humidity Characteristic (Read only)
  pCharHumidity = pService->createCharacteristic(
    CHAR_UUID_HUMIDITY,
    BLECharacteristic::PROPERTY_READ
  );
  
  // Create Write Characteristic (Write + Read)
  pCharWrite = pService->createCharacteristic(
    CHAR_UUID_WRITE,
    BLECharacteristic::PROPERTY_READ |
    BLECharacteristic::PROPERTY_WRITE
  );
  pCharWrite->setCallbacks(new MyCharCallbacks());
  pCharWrite->setValue("Initial Value");
  
  // Start service
  pService->start();
  
  // Setup advertising
  BLEAdvertising *pAdvertising = BLEDevice::getAdvertising();
  
  // Add service UUID to advertisement
  pAdvertising->addServiceUUID(SERVICE_UUID);
  pAdvertising->setMinPreferred(0x00);  // Set value to 0x00 to not advertise this parameter
  
  // Advertising flags
  pAdvertising->setFlags(
    ESP_BLE_ADV_FLAG_GEN_DISC |         // General Discoverable Mode
    ESP_BLE_ADV_FLAG_BREDR_NOT_SPT      // BR/EDR Not Supported
  );
  
  pAdvertising->start();
  
  Serial.println("BLE Server advertising started");
  Serial.println("Device Name: ESP32_BLE_Server");
}

void loop() {
  // Simulate temperature sensor reading (in real scenario, read from sensor)
  static unsigned long lastUpdate = 0;
  static float temperature = 20.0;
  static float humidity = 50.0;
  
  if (millis() - lastUpdate > 1000) {  // Update every 1 second
    lastUpdate = millis();
    
    // Simulate temperature change
    temperature += (random(-10, 10) / 100.0);  // ±0.1°C variation
    humidity += (random(-5, 5) / 100.0);
    
    // Update characteristics (notify if connected)
    if (deviceConnected) {
      // Convert float to bytes for BLE transmission
      uint8_t tempBytes[4];
      memcpy(tempBytes, &temperature, sizeof(float));
      pCharTemp->setValue(tempBytes, 4);
      
      // Notify clients
      pCharTemp->notify();
      
      uint8_t humidityBytes[4];
      memcpy(humidityBytes, &humidity, sizeof(float));
      pCharHumidity->setValue(humidityBytes, 4);
      
      Serial.print("Temp: ");
      Serial.print(temperature);
      Serial.print("°C, Humidity: ");
      Serial.print(humidity);
      Serial.println("%");
    }
  }
  
  // Handle connection state changes
  if (!deviceConnected && oldDeviceConnected) {
    delay(500);  // Give device time to clean up
    pServer->startAdvertising();  // Restart advertising
    Serial.println("Restarting advertising...");
    oldDeviceConnected = deviceConnected;
  }
  
  if (deviceConnected && !oldDeviceConnected) {
    oldDeviceConnected = deviceConnected;
  }
  
  delay(10);
}

// Helper function to get current MTU size
void printMTUSize() {
  uint16_t mtu = BLEDevice::getMTU();
  Serial.print("Current MTU: ");
  Serial.println(mtu);
}

// Helper to update connection parameters
void updateConnectionParams(uint16_t minInt, uint16_t maxInt) {
  // Note: Connection parameter update is initiated by client typically
  // Server can suggest via L2CAP
  Serial.print("Requesting conn params: min=");
  Serial.print(minInt);
  Serial.print(", max=");
  Serial.println(maxInt);
}
```

---

### Wi-Fi (802.11)

Frequency bands: 2.4 GHz (channels 1-14), 5 GHz (UNII bands)

**CSMA/CA Medium Access:**

Before transmitting, a station senses the channel. If busy, it waits for DIFS (Distributed Interframe Space) and then defers. Once idle, the station picks a random backoff counter in the range [0, CW−1] and decrements it for each idle slot. When the counter reaches zero, the station transmits. Upon successful ACK, the contention window resets to CWmin (31 for 802.11b, 15 for 802.11g/n). On collision/timeout, the window doubles: CW = 2×CW + 1 (max 1023), implementing exponential backoff.

**Link Budget:**

$$P_r (\text{dBm}) = P_t + G_t - \text{FSPL} + G_r$$

**Free-Space Path Loss:**

$$\text{FSPL (dB)} = 20\log_{10}(d) + 20\log_{10}(f) + 32.44$$

Where:
- $d$ = distance (km)
- $f$ = frequency (MHz)

**Example** (2.4 GHz, 100 m):
$$\text{FSPL} = 20\log_{10}(0.1) + 20\log_{10}(2400) + 32.44 = 80.04 \text{ dB}$$

**Modulation (802.11g):**

| Rate | Modulation | SNR Required |
|------|-----------|--------------|
| 6 Mbps | OFDM BPSK | 3 dB |
| 12 Mbps | OFDM QPSK | 6 dB |
| 24 Mbps | OFDM QAM-16 | 10 dB |
| 54 Mbps | OFDM QAM-64 | 17 dB |

Sensitivity: -82 to -89 dBm

**Channel Bandwidth:**
- 802.11b: 22 MHz
- 802.11g/n (20 MHz): 20 MHz
- 802.11n (40 MHz): 40 MHz
- 802.11ac: 20/40/80/160 MHz

**WPA2/WPA3 Security Overview:**

**WPA2 (Wi-Fi Protected Access 2):**
- Encryption: AES-CCMP (Counter with CBC-MAC Protocol)
- Key exchange: 4-way handshake (EAPOL)
- Session key size: 256 bits
- Vulnerability: KRACK attack (key reinstallation)

**WPA3 (Next Generation):**
- Encryption: AES-GCMP-256 (stronger)
- Key exchange: Simultaneous Authentication of Equals (SAE)
- Forward secrecy: Better protection against offline dictionary attacks
- Individualized Data Encryption (OWE): Encryption on open networks

**Authentication Sequence (WPA2):**

(1) Client scans for SSID and sends Probe Request. (2) AP responds with Probe Response including security capabilities. (3) Client sends Association Request. (4) AP sends Association Response. (5–6) 4-Way Handshake: (5a) AP transmits Nonce (ANonce) and Group Temporal Key (GTK); (5b) Client transmits its Nonce (SNonce) and Message Integrity Code (MIC); (5c) AP transmits GTK and Group Key handshake message; (5d) Client acknowledges GTK. (7) Pairwise Master Key (PMK) is established, and the link is encrypted.

**Roaming and Handoff:**

Seamless transition between APs:
1. **Passive Scanning**: Listen for beacons
2. **Active Scanning**: Send Probe Request on each channel
3. **Pre-authentication**: Begin 4-way handshake before disconnecting
4. **Fast Roaming (802.11r)**: Cache FT (Fast Transition) Material
5. **Opportunistic Key Caching**: Cache credentials for AP roaming

Roaming decision metric:
$$\text{Score} = \text{RSSI} - \text{Path Loss} - \text{Interference}$$

Target: Seamless <50 ms handoff with video/VoIP

**ArduinoCore Example - ESP32 Wi-Fi with HTTP Client:**

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

const char* ssid = "YourSSID";
const char* password = "YourPassword";
const char* server = "http://api.example.com";

unsigned long lastSensorRead = 0;
const unsigned long INTERVAL = 10000;  // 10 seconds

// Mock sensor values
float temperature = 22.5;
float humidity = 45.3;
int sensorId = 1;

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  connectToWiFi();
}

void loop() {
  // Check if still connected
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("WiFi disconnected, reconnecting...");
    connectToWiFi();
    return;
  }
  
  // Read sensor and publish data
  if (millis() - lastSensorRead > INTERVAL) {
    lastSensorRead = millis();
    
    // Simulate sensor reading
    temperature += (random(-20, 20) / 100.0);
    humidity += (random(-10, 10) / 100.0);
    
    publishSensorData();
    printWiFiDiagnostics();
  }
  
  delay(100);
}

void connectToWiFi() {
  Serial.println("Connecting to WiFi...");
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  
  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 20) {
    delay(500);
    Serial.print(".");
    attempts++;
  }
  
  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nWiFi connected!");
    Serial.print("IP address: ");
    Serial.println(WiFi.localIP());
    Serial.print("RSSI: ");
    Serial.print(WiFi.RSSI());
    Serial.println(" dBm");
    Serial.print("Channel: ");
    Serial.println(WiFi.channel());
  } else {
    Serial.println("\nFailed to connect to WiFi");
  }
}

void publishSensorData() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("WiFi not connected");
    return;
  }
  
  HTTPClient http;
  
  // Create JSON payload
  StaticJsonDocument<256> doc;
  doc["sensor_id"] = sensorId;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  doc["timestamp"] = millis();
  doc["rssi"] = WiFi.RSSI();
  
  String jsonStr;
  serializeJson(doc, jsonStr);
  
  // POST request
  String url = String(server) + "/api/telemetry";
  http.begin(url);
  http.addHeader("Content-Type", "application/json");
  
  Serial.print("Sending: ");
  Serial.println(jsonStr);
  
  int httpCode = http.POST(jsonStr);
  
  Serial.print("HTTP Response Code: ");
  Serial.println(httpCode);
  
  if (httpCode == 200 || httpCode == 201) {
    Serial.println("Data published successfully");
    String response = http.getString();
    Serial.println("Response: " + response);
  } else {
    Serial.print("HTTP Error: ");
    Serial.println(http.errorToString(httpCode));
  }
  
  http.end();
}

void printWiFiDiagnostics() {
  Serial.println("\n=== WiFi Diagnostics ===");
  Serial.print("Status: ");
  
  switch (WiFi.status()) {
    case WL_IDLE_STATUS:
      Serial.println("IDLE");
      break;
    case WL_NO_SSID_AVAIL:
      Serial.println("SSID Not Available");
      break;
    case WL_SCAN_COMPLETED:
      Serial.println("Scan Completed");
      break;
    case WL_CONNECTED:
      Serial.println("CONNECTED");
      break;
    case WL_CONNECT_FAILED:
      Serial.println("Connect Failed");
      break;
    case WL_CONNECTION_LOST:
      Serial.println("Connection Lost");
      break;
    case WL_DISCONNECTED:
      Serial.println("DISCONNECTED");
      break;
    default:
      Serial.println("Unknown");
  }
  
  Serial.print("SSID: ");
  Serial.println(WiFi.SSID());
  
  Serial.print("RSSI (Signal Strength): ");
  Serial.print(WiFi.RSSI());
  Serial.println(" dBm");
  
  Serial.print("Channel: ");
  Serial.println(WiFi.channel());
  
  Serial.print("BSSID: ");
  for (int i = 0; i < 6; i++) {
    uint8_t mac[6];
    WiFi.BSSID(mac);
    if (i > 0) Serial.print(":");
    if (mac[i] < 16) Serial.print("0");
    Serial.print(mac[i], HEX);
  }
  Serial.println();
  
  Serial.print("Local IP: ");
  Serial.println(WiFi.localIP());
  
  Serial.print("Gateway: ");
  Serial.println(WiFi.gatewayIP());
  
  Serial.print("DNS: ");
  Serial.println(WiFi.dnsIP());
}

// Scan for available networks
void scanNetworks() {
  Serial.println("Scanning WiFi networks...");
  int networks = WiFi.scanNetworks();
  
  Serial.print("Found ");
  Serial.print(networks);
  Serial.println(" networks");
  
  for (int i = 0; i < networks; i++) {
    Serial.print(i + 1);
    Serial.print(": ");
    Serial.print(WiFi.SSID(i));
    Serial.print(" (");
    Serial.print(WiFi.RSSI(i));
    Serial.print(" dBm) ");
    
    // Print encryption type
    switch (WiFi.encryptionType(i)) {
      case WIFI_AUTH_OPEN:
        Serial.print("Open");
        break;
      case WIFI_AUTH_WEP:
        Serial.print("WEP");
        break;
      case WIFI_AUTH_WPA_PSK:
        Serial.print("WPA");
        break;
      case WIFI_AUTH_WPA2_PSK:
        Serial.print("WPA2");
        break;
      case WIFI_AUTH_WPA_WPA2_PSK:
        Serial.print("WPA/WPA2");
        break;
      default:
        Serial.print("Other");
    }
    Serial.print(" Channel ");
    Serial.println(WiFi.channel(i));
  }
}
```

---

### Zigbee (IEEE 802.15.4)

Mesh IoT with self-healing, multiple topologies.

**PHY Layer:**

Bands:
- 2.4 GHz: 16 channels (15-26), 5 MHz spacing, 250 kbps
- 915 MHz: 10 channels, 40 kbps
- 868 MHz: 1 channel, 20 kbps

Modulation: DSSS + OQPSK

**MAC:**

CSMA-CA, backoff: 320 µs/slot

Min CCA: 128 µs

**Network Topologies:**

**Star**: All devices connect to a central coordinator. Centralized but range-limited.

**Tree**: A coordinator is the root; routers form a spanning tree hierarchy with end devices (ED) attached at leaf nodes. Supports multi-hop with depth up to 15 levels.

**Mesh**: All nodes (N) can relay for each other, forming a fully connected peer-to-peer network. Provides maximum resilience and self-healing but higher overhead.

**Addressing:**

- PAN ID: 16-bit
- IEEE addr: 64-bit
- Network addr: 16-bit (assigned by parent)
- Depth: max 15 levels

**AODV Routing:**

Ad Hoc On-Demand Distance Vector (AODV) operates in two phases: (1) RREQ phase: Source broadcasts a Route Request; intermediate nodes relay it until it reaches the destination. (2) RREP phase: Destination unicasts a Route Reply back along the reverse path, recording the next-hop. Data frames then use the recorded route to reach the destination.

**Channel Selection (2.4 GHz):**

16-channel bitmask (channels 15-26):
- Channel N: bit (N-15) set
- All: 0x7FFF

---

### LoRaWAN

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

### ESP-NOW (Espressif Peer-to-Peer)

ESP-NOW is an infrastructure-less peer-to-peer wireless protocol by Espressif, operating on 2.4 GHz using IEEE 802.11 Vendor-Specific Action Frames (OUI `18:FE:34`). It requires **no Wi-Fi router or access point** — devices communicate directly, making it ideal for low-latency sensor networks and remote controls.

**Key Specifications:**

| Parameter | Value |
|-----------|-------|
| Frequency | 2.4 GHz (same as Wi-Fi) |
| Range | ~200 m (line of sight) |
| Payload | 250 bytes (v1.0), 1490 bytes (v2.0) |
| Latency | < 5 ms (typical) |
| Encryption | AES-128 (unicast only) |
| Unencrypted peers | 20 max |
| Encrypted peers | 6 max |

**Fundamental theory**: ESP-NOW transmits raw 802.11 action frames without association or handshake. The sender addresses the receiver by its 6-byte MAC address. Since there is no TCP/IP stack overhead, the energy cost per packet is far lower than MQTT-over-Wi-Fi:

$$E_{packet} \approx P_{tx} \times t_{frame} \quad \text{where } t_{frame} \approx 1\text{–}2 \text{ ms}$$

Compare with MQTT/TCP/Wi-Fi at ~5–10 ms total per publish.

**ArduinoCore Example — ESP32 Sender:**

```cpp
#include <esp_now.h>
#include <WiFi.h>

// Receiver MAC address
uint8_t peerAddr[] = {0xAA, 0xBB, 0xCC, 0xDD, 0xEE, 0xFF};

typedef struct {
  float temperature;
  float humidity;
  uint32_t timestamp;
} SensorData_t;

esp_now_peer_info_t peerInfo;

void onDataSent(const uint8_t *mac, esp_now_send_status_t status) {
  Serial.print("Send status: ");
  Serial.println(status == ESP_NOW_SEND_SUCCESS ? "OK" : "FAIL");
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);           // Station mode (no AP needed)
  
  if (esp_now_init() != ESP_OK) {
    Serial.println("ESP-NOW init failed");
    return;
  }
  
  esp_now_register_send_cb(onDataSent);
  
  // Register peer
  memcpy(peerInfo.peer_addr, peerAddr, 6);
  peerInfo.channel = 0;           // Use current channel
  peerInfo.encrypt = false;       // No encryption (set true + key for AES-128)
  esp_now_add_peer(&peerInfo);
}

void loop() {
  SensorData_t data;
  data.temperature = 25.3;
  data.humidity = 60.1;
  data.timestamp = millis();
  
  esp_now_send(peerAddr, (uint8_t *)&data, sizeof(data));
  delay(1000);
}
```

**ArduinoCore Example — ESP32 Receiver:**

```cpp
#include <esp_now.h>
#include <WiFi.h>

typedef struct {
  float temperature;
  float humidity;
  uint32_t timestamp;
} SensorData_t;

void onDataRecv(const uint8_t *mac, const uint8_t *data, int len) {
  SensorData_t received;
  memcpy(&received, data, sizeof(received));
  Serial.printf("T=%.1f°C H=%.1f%% t=%lu ms\n",
    received.temperature, received.humidity, received.timestamp);
}

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  
  if (esp_now_init() != ESP_OK) return;
  esp_now_register_recv_cb(onDataRecv);
}

void loop() {
  // Nothing — all handled in callback
}
```

**ESP-NOW vs MQTT/Wi-Fi decision:**

| Factor | ESP-NOW | MQTT/Wi-Fi |
|--------|---------|------------|
| Infrastructure | None | Requires AP + broker |
| Latency | < 5 ms | 50–200 ms |
| Range | ~200 m | 50–100 m (through AP) |
| Payload | 250 bytes | Unlimited (TCP stream) |
| Power | Very low | High (full TCP/IP stack) |
| Internet access | No | Yes |
| Best for | Sensor clusters, remotes | Cloud connectivity, dashboards |

---

### Zigbee2MQTT (Zigbee-to-MQTT Gateway)

Zigbee2MQTT is an open-source bridge that translates Zigbee mesh traffic into MQTT messages, enabling integration of 2000+ Zigbee end devices with any MQTT broker without vendor-specific hubs. It runs on Node.js (v18+) and requires a ZigBee USB coordinator (CC2652P, EFR32MG21, or older CC2531).

**Architecture:**

Zigbee End Devices ↔ **ZigBee Coordinator (USB)** ↔ **Zigbee2MQTT (Node.js)** ↔ **MQTT Broker** ↔ Home Assistant / Node-RED / custom dashboards

**Configuration essentials** (`data/configuration.yaml`):

```yaml
mqtt:
  server: 'mqtt://localhost:1883'
serial:
  port: /dev/ttyUSB0
  adapter: zstack                 # zstack for CC2652P, ember for EFR32
advanced:
  channel: 15                     # Zigbee channel (11-25; 15/20/25 avoid Wi-Fi overlap)
  network_key: GENERATE           # Auto-generate AES-128 key
frontend:
  port: 8080                      # Web UI
```

**Channel selection**: Zigbee channels 15, 20, and 25 overlap minimally with Wi-Fi channels 1, 6, and 11 respectively. Choosing these reduces cross-technology interference.

**MQTT topic structure**: `zigbee2mqtt/<device_name>` publishes JSON payloads, e.g.:

```json
{"temperature": 22.5, "humidity": 60, "battery": 87, "linkquality": 120}
```

This bridges the gap between the Zigbee mesh network (low-power, 250 kbps, 10–100 m) and standard IoT application protocols ([[IoT Application Protocols|MQTT]]), enabling Zigbee sensors to appear as standard MQTT topics.

---

## See Also

- [[IoT Application Protocols]]
- [[Industrial IoT (IIoT)]]
- [[Gateway Design and Edge Computing]]
- [[Industrial Protocols]]
- [[Protocol Translation and Data Aggregation]]

