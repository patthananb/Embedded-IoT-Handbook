---
title: "HTTP-HTTPS"
aliases:
  - "HTTP"
  - "HTTPS"
tags:
  - protocol
  - iot
  - http
  - tls
created: 2026-04-17
---

# HTTP/HTTPS for IoT

REST-based over TCP/IP, less efficient than CoAP/MQTT for constrained devices.

**TLS Handshake:**

Full (6 round-trips):
```
ClientHello -> ServerHello, Cert, KeyEx, Done
           <- ClientKeyEx, ChangeCipherSpec, Finished
           -> ChangeCipherSpec, Finished
           Latency: 100-500 ms, 3-5 KB payload
```

**Session Resumption** (2 round-trips):
```
ClientHello (resume) -> ServerHello (resumed)
                       Latency: 50-100 ms
```

**Certificate Pinning:**

Hash verification:

$$H_{received} = SHA256(\text{certificate})$$

Valid if: $H_{received} \in \{H_{pin1}, H_{pin2}\}$ (2 pins typical)

Survives renewal if using public key hash

**REST API for IoT:**

1. **Minimal Payload**: JSON verbose (~80b) vs CBOR binary (~15b)

2. **Compression**: Gzip 70-90% reduction
   ```
   Content-Encoding: gzip
   Content-Length: 45 (vs 350)
   ```

3. **Keep-Alive**: Reuse TCP, skip TLS handshake
   ```
   Connection: keep-alive
   Keep-Alive: timeout=5, max=100
   ```

4. **Batch Endpoints**: Multiple sensors per request

5. **Conditional**: Only send if data changed
   ```
   If-Modified-Since: Wed, 21 Oct 2025 07:28:00 GMT
   ETag: "33a64df551425fcc55e4d42a148795d9f25f89d4"
   ```

**mbed TLS:**

Optimized embedded TLS library.

Memory footprint:
- Minimal: 40-50 KB
- Full (RSA+AES+HMAC): 100-150 KB

**Algorithms:**
- Asymmetric: RSA (1024-4096b), ECC (P-256/384/521)
- Symmetric: AES (128/192/256b), 3DES
- Hash: SHA-1, SHA-256, SHA-512
- MAC: HMAC, CMAC

**HTTP Status Codes:**

| Code | Meaning | IoT Use |
|------|---------|---------|
| 200 | OK | Data received |
| 201 | Created | Resource created |
| 202 | Accepted | Async processing |
| 204 | No Content | Success, no body |
| 400 | Bad Request | Malformed JSON |
| 401 | Unauthorized | Invalid API key |
| 403 | Forbidden | Permission denied |
| 404 | Not Found | Resource missing |
| 429 | Too Many | Rate limited |
| 500 | Server Error | Processing failed |
| 503 | Unavailable | Maintenance |

**Rate Limiting (Token Bucket):**

Available tokens:

$$\text{Tokens} = \min\left(\text{capacity}, \text{tokens} + \frac{\text{refill\_rate}}{t}\right)$$

Example: 100 req/min = refill 100/60 = 1.67 tokens/s

Headers:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 42
X-RateLimit-Reset: 1681234567 (Unix timestamp)
```

**Webhook Pattern for IoT Event Notification:**

Instead of polling, server pushes events to client-specified URL:

```
1. Device registers webhook:
   POST /api/webhooks
   {
     "event_type": "sensor.temperature.threshold",
     "url": "https://device.local/callback",
     "retry_policy": {"max_attempts": 3, "backoff_ms": 1000}
   }

2. Server detects event, sends HTTP POST to webhook:
   POST https://device.local/callback
   {
     "timestamp": 1681234567,
     "sensor_id": 123,
     "event": "threshold_exceeded",
     "value": 35.2,
     "threshold": 30.0
   }

3. Device responds with 200 OK to acknowledge
```

**ArduinoCore Example - ESP32 HTTP POST with JSON:**

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

// WiFi credentials
const char* ssid = "YourSSID";
const char* password = "YourPassword";

// API endpoint
const char* apiServer = "https://api.example.com";
const char* apiEndpoint = "/api/v1/telemetry";
const char* apiKey = "your_api_key_here";

// Sensor pins and values
const int TEMP_SENSOR_PIN = A0;
const int HUMIDITY_SENSOR_PIN = A1;

unsigned long lastSendTime = 0;
const long SEND_INTERVAL = 60000;  // 60 seconds

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  connectToWiFi();
}

void loop() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("WiFi disconnected, reconnecting...");
    connectToWiFi();
    return;
  }
  
  if (millis() - lastSendTime > SEND_INTERVAL) {
    lastSendTime = millis();
    publishSensorDataHTTP();
  }
  
  delay(1000);
}

void connectToWiFi() {
  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);
  
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  
  int attempts = 0;
  while (WiFi.status() != WL_CONNECTED && attempts < 20) {
    delay(500);
    Serial.print(".");
    attempts++;
  }
  
  Serial.println();
  if (WiFi.status() == WL_CONNECTED) {
    Serial.print("WiFi connected. IP: ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("Failed to connect to WiFi");
  }
}

void publishSensorDataHTTP() {
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("WiFi not connected");
    return;
  }
  
  HTTPClient http;
  
  // Read sensor values (simulated)
  float temperature = 22.5 + (random(-10, 10) / 10.0);
  float humidity = 50.0 + (random(-10, 10) / 10.0);
  
  // Create JSON payload
  StaticJsonDocument<256> doc;
  doc["device_id"] = "ESP32_001";
  doc["sensor_type"] = "DHT22";
  doc["temperature_celsius"] = temperature;
  doc["humidity_percent"] = humidity;
  doc["timestamp"] = millis();
  doc["signal_strength_dbm"] = WiFi.RSSI();
  
  String jsonPayload;
  serializeJson(doc, jsonPayload);
  
  // Construct full URL
  String url = String(apiServer) + String(apiEndpoint);
  
  Serial.print("Connecting to: ");
  Serial.println(url);
  
  // Send POST request
  http.begin(url);
  http.addHeader("Content-Type", "application/json");
  http.addHeader("Authorization", String("Bearer ") + String(apiKey));
  http.addHeader("Connection", "keep-alive");
  http.setConnectTimeout(5000);
  http.setTimeout(10000);
  
  Serial.print("Payload: ");
  Serial.println(jsonPayload);
  
  int httpCode = http.POST(jsonPayload);
  
  Serial.print("HTTP Response Code: ");
  Serial.println(httpCode);
  
  if (httpCode == 200 || httpCode == 201) {
    Serial.println("Data published successfully");
    String response = http.getString();
    Serial.println("Response: " + response);
  } else if (httpCode == 429) {
    Serial.println("Rate limited - backing off");
    // Implement exponential backoff
  } else {
    Serial.print("HTTP Error: ");
    Serial.println(http.errorToString(httpCode));
  }
  
  http.end();
}

// Alternative: Webhook receiver (device waits for incoming JSON)
void setupWebhookReceiver() {
  // Would require local HTTP server running on ESP32
  // Can use simple HTTP server library
  Serial.println("Webhook receiver setup (requires HTTP server library)");
}

// Batch publish multiple sensor readings
void publishBatchHTTP() {
  HTTPClient http;
  
  StaticJsonDocument<512> doc;
  JsonArray sensors = doc.createNestedArray("readings");
  
  // Collect multiple readings
  for (int i = 0; i < 5; i++) {
    JsonObject reading = sensors.createNestedObject();
    reading["sensor_id"] = i;
    reading["value"] = 20.0 + i;
    reading["timestamp"] = millis() - (i * 1000);
  }
  
  String jsonPayload;
  serializeJson(doc, jsonPayload);
  
  String url = String(apiServer) + "/api/v1/batch";
  
  http.begin(url);
  http.addHeader("Content-Type", "application/json");
  int httpCode = http.POST(jsonPayload);
  
  Serial.print("Batch publish response: ");
  Serial.println(httpCode);
  
  http.end();
}

// Handle conditional requests (only send if changed)
class SensorBuffer {
private:
  float lastTemp = 0;
  float lastHumidity = 0;
  const float DELTA_THRESHOLD = 0.5;  // Only send if changed >0.5 units
  
public:
  bool hasChanged(float temp, float humidity) {
    bool tempChanged = abs(temp - lastTemp) > DELTA_THRESHOLD;
    bool humChanged = abs(humidity - lastHumidity) > DELTA_THRESHOLD;
    
    if (tempChanged || humChanged) {
      lastTemp = temp;
      lastHumidity = humidity;
      return true;
    }
    return false;
  }
};

SensorBuffer sensorBuffer;

void publishOnChanges() {
  float temp = 22.5;
  float humidity = 50.0;
  
  if (sensorBuffer.hasChanged(temp, humidity)) {
    Serial.println("Significant change detected, publishing...");
    // publishSensorDataHTTP();
  } else {
    Serial.println("No significant change");
  }
}
```

---
## See Also
- [[Communication Protocols MOC]]
- [[Wi-Fi]]
