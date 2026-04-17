---
title: "Wi-Fi"
aliases:
  - "802.11"
tags:
  - protocol
  - wireless
  - wifi
created: 2026-04-17
---

# Wi-Fi (802.11)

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
## See Also
- [[Communication Protocols MOC]]
- [[Communication Protocols MOC]]
