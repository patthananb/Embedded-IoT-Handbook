---
title: "ESP-NOW"
aliases:
  - "Espressif Peer-to-Peer"
tags:
  - protocol
  - wireless
  - espnow
created: 2026-04-17
---

# ESP-NOW (Espressif Peer-to-Peer)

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
## See Also
- [[Wi-Fi]]
- [[BLE]]
- [[Communication Protocols MOC]]
