---
title: "IoT Application Protocols"
aliases:
  - "MQTT"
  - "CoAP"
  - "HTTP/HTTPS"
tags:
  - protocol
  - mqtt
  - coap
  - http
  - iot
  - tls
created: 2026-04-14
---

## 5.3 IoT Application Protocols

### MQTT (Message Queuing Telemetry Transport)

Lightweight publish-subscribe over TCP/IP.

**Pub-Sub Model:**

![[mqtt-pubsub.png|520]]
*MQTT publish-subscribe architecture: Publishers send to a central broker organized by hierarchical topics; subscribers register interest in topics (with single-level + or multi-level # wildcards) and receive all published messages matching their subscriptions. (Image: Wikimedia Commons)*

**Quality of Service:**

**QoS 0 (At Most Once)**: Publisher sends PUBLISH with no ACK expected. Fire-and-forget; message may be lost.

**QoS 1 (At Least Once)**: Publisher sends PUBLISH with packet_id; broker acknowledges with PUBACK. Sender retransmits every 60 s until ACK received. Guarantees delivery but may deliver duplicates.

**QoS 2 (Exactly Once)**: Publisher sends PUBLISH; broker acknowledges with PUBREC; publisher sends PUBREL; broker acknowledges with PUBCOMP. Four-message handshake guarantees exactly-once delivery with highest overhead.

**Retained Messages:**

Broker stores last message with RETAIN=1:
- New subscriber receives immediately
- One per topic
- Cleared by empty payload + RETAIN

**Last Will & Testament (LWT):**

On abnormal disconnect, broker publishes:
```
WillTopic: "device/status"
WillMessage: "offline"
WillQoS: 1
WillRetain: false
```

Delay: ~15 seconds typical

**Keep-Alive (Ping):**

Client: PINGREQ every $T_{keepalive}$ seconds

$$T_{keepalive} \in [0, 65535] \text{ s}$$

Broker timeout: $1.5 \times T_{keepalive}$

**Session Persistence:**

**Clean Session = 1** (new):
- Discard previous state
- No subscriptions carried over
- QoS 1-2 messages queued: lost

**Clean Session = 0** (resumable):
- Broker stores subscriptions
- Broker stores QoS 1-2 messages
- Client reconnects -> resumes with same Client ID
- Typical queue: 1000-10000 messages

**Frame Structure:**

```
[Fixed Header] [Variable Header] [Payload]
   2-5 bytes       variable        variable
```

Fixed header:
- Byte 1: [Type (4b)][Flags (4b)]
- Bytes 2+: Remaining length (variable encoding, max 256 MB)

Remaining length (variable 7-bit encoding):

$$L = \sum_{i=0}^{3} (B_i \& 0x7F) \times 128^i$$

Continuation: bit 7 = 1

**Control Packets:**

1=CONNECT, 2=CONNACK, 3=PUBLISH, 4=PUBACK, 5=PUBREC, 6=PUBREL, 7=PUBCOMP, 8=SUBSCRIBE, 9=SUBACK, 10=UNSUBSCRIBE, 11=UNSUBACK, 12=PINGREQ, 13=PINGRESP, 14=DISCONNECT

**MQTT v5.0 New Features:**

- **Shared Subscriptions**: Multiple clients share message distribution
  - Syntax: `$share/group-id/topic-filter`
  - Use case: Load-balanced consumer groups
  
- **Message Expiry Interval**: Prevents stale data
  - Property in PUBLISH: 0-4294967295 seconds (uint32)
  - Broker discards if time-to-live exceeded
  
- **Reason Codes**: Replace simple success/failure with detailed codes
  - 0x00: Success
  - 0x04: Disconnect with Will Message
  - 0x10: No matching subscribers
  - 0x80: Unspecified error
  
- **Subscribe Options**: Fine-grained subscription control
  - Retain handling (0=send, 1=new subscribers only, 2=never)
  - No Local flag (don't receive own publishes)
  - Retain as Published flag

**Payload Encoding Comparison:**

| Encoding | Example Temp | Size | Overhead | Use Case |
|----------|--------------|------|----------|----------|
| JSON | `{"temp":22.5,"hum":45}` | 26 bytes | ~85% | Humans, flexible |
| CBOR | `0xa2 0x64 temp 0x38...` | 12 bytes | ~40% | Constrained IoT |
| Protobuf | Binary tagged | 8 bytes | ~25% | High throughput |
| MessagePack | Binary compact | 10 bytes | ~33% | Balance |

**CBOR (Concise Binary Object Representation) Example:**
```
JSON: {"temperature":22.5,"humidity":45}
CBOR hex: A2 6B 74656D7065726174757265 FB 4036800000000000 68687566756 D69747 19 002D

Breakdown:
A2      = Map with 2 items
6B...   = Text string "temperature"
FB...   = Double 22.5
...     = Text string "humidity"
19 002D = Unsigned integer 45
```

**ArduinoCore Example - ESP32 MQTT with PubSubClient (Mosquitto Broker):**

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>

// WiFi credentials
const char* ssid = "YourSSID";
const char* password = "YourPassword";

// MQTT Broker settings
const char* mqtt_server = "192.168.1.100";  // Mosquitto broker IP
const int mqtt_port = 1883;
const char* mqtt_user = "mqtt_user";
const char* mqtt_password = "mqtt_pass";
const char* client_id = "ESP32_Sensor_001";

// MQTT Topics
const char* topic_pub_temp = "sensor/room1/temperature";
const char* topic_pub_humidity = "sensor/room1/humidity";
const char* topic_sub_command = "commands/room1/#";
const char* topic_status = "device/room1/status";

WiFiClient wifiClient;
PubSubClient client(wifiClient);

unsigned long lastPublish = 0;
const long PUBLISH_INTERVAL = 30000;  // 30 seconds

// Sensor simulation
float temperature = 22.0;
float humidity = 50.0;

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  connectToWiFi();
  setupMQTT();
}

void loop() {
  // Maintain MQTT connection
  if (!client.connected()) {
    reconnectMQTT();
  }
  client.loop();
  
  // Publish sensor data periodically
  if (millis() - lastPublish > PUBLISH_INTERVAL) {
    lastPublish = millis();
    publishSensorData();
  }
  
  // Simulate sensor readings
  temperature += (random(-10, 10) / 100.0);
  humidity += (random(-5, 5) / 100.0);
  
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
  
  if (WiFi.status() == WL_CONNECTED) {
    Serial.println("\nWiFi connected");
    Serial.print("IP: ");
    Serial.println(WiFi.localIP());
  } else {
    Serial.println("\nFailed to connect WiFi");
  }
}

void setupMQTT() {
  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(onMessageReceived);
  Serial.println("MQTT setup complete");
}

boolean reconnectMQTT() {
  Serial.print("Attempting MQTT connection...");
  
  // Create CONNECT payload
  StaticJsonDocument<256> connectDoc;
  connectDoc["device_id"] = client_id;
  connectDoc["version"] = "1.0";
  
  if (client.connect(client_id, mqtt_user, mqtt_password)) {
    Serial.println(" connected");
    
    // Subscribe to command topic
    if (client.subscribe(topic_sub_command, 1)) {  // QoS 1
      Serial.print("Subscribed to: ");
      Serial.println(topic_sub_command);
    }
    
    // Publish online status (retained message)
    String statusPayload = client_id;
    statusPayload += " online";
    client.publish(topic_status, statusPayload.c_str(), true);  // retain=true
    
    return true;
  } else {
    Serial.print(" failed, rc=");
    Serial.print(client.state());
    Serial.println(" try again in 5 seconds");
    return false;
  }
}

void publishSensorData() {
  // Create JSON payload
  StaticJsonDocument<256> doc;
  doc["temperature"] = temperature;
  doc["humidity"] = humidity;
  doc["timestamp"] = millis();
  doc["device_id"] = client_id;
  
  String jsonPayload;
  serializeJson(doc, jsonPayload);
  
  Serial.print("Publishing: ");
  Serial.println(jsonPayload);
  
  // Publish temperature (QoS 1)
  if (client.publish(topic_pub_temp, jsonPayload.c_str(), false)) {
    Serial.println("Temperature published");
  } else {
    Serial.println("Publish failed");
  }
  
  // Publish humidity (QoS 0)
  String humPayload = String(humidity);
  client.publish(topic_pub_humidity, humPayload.c_str(), false);
}

void onMessageReceived(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message received on topic: ");
  Serial.println(topic);
  
  // Parse payload
  char buffer[512];
  memcpy(buffer, payload, length);
  buffer[length] = '\0';
  
  Serial.print("Payload: ");
  Serial.println(buffer);
  
  // Parse JSON command
  StaticJsonDocument<256> doc;
  DeserializationError error = deserializeJson(doc, buffer);
  
  if (error) {
    Serial.print("JSON parse error: ");
    Serial.println(error.f_str());
    return;
  }
  
  // Handle commands
  if (strcmp(topic, "commands/room1/setpoint") == 0) {
    float setpoint = doc["value"];
    Serial.print("Setting setpoint to: ");
    Serial.println(setpoint);
    
    // Acknowledge command
    String ack = "{\"command\":\"acknowledged\",\"setpoint\":";
    ack += setpoint;
    ack += "}";
    client.publish("commands/room1/ack", ack.c_str());
  }
  
  else if (strcmp(topic, "commands/room1/reset") == 0) {
    Serial.println("Reset command received");
    // Perform reset logic
    client.publish(topic_status, "resetting", false);
  }
}

// Advanced: Batch publish multiple values
void publishBatch() {
  // Create array of values
  StaticJsonDocument<512> doc;
  JsonArray data = doc.createNestedArray("sensors");
  
  JsonObject sensor1 = data.createNestedObject();
  sensor1["id"] = 1;
  sensor1["value"] = temperature;
  sensor1["unit"] = "celsius";
  
  JsonObject sensor2 = data.createNestedObject();
  sensor2["id"] = 2;
  sensor2["value"] = humidity;
  sensor2["unit"] = "percent";
  
  String payload;
  serializeJson(doc, payload);
  
  client.publish("sensors/batch", payload.c_str());
}

// Helper: Check MQTT connection state
void printMQTTStatus() {
  Serial.print("MQTT Status: ");
  switch (client.state()) {
    case MQTT_CONNECTED:
      Serial.println("CONNECTED");
      break;
    case MQTT_CONNECT_FAILED:
      Serial.println("CONNECT_FAILED");
      break;
    case MQTT_RECONNECT_FAILED:
      Serial.println("RECONNECT_FAILED");
      break;
    case MQTT_DISCONNECTED:
      Serial.println("DISCONNECTED");
      break;
    default:
      Serial.println("UNKNOWN");
  }
}
```

---

### CoAP (Constrained Application Protocol, RFC 7252)

Lightweight REST over UDP with optional reliability.

**Messaging (UDP-based):**

```
Application -> Reliability -> UDP
  (CoAP)      (retransmit)
```

**Packet Structure:**

```
     0
     0 1 2 3 4 5 6 7
   +-----+-------+---+
   |Ver|T |  TKL    | (8b)
   +-----+-------+---+
   |     Code        | (8b)
   +-----+-------+---+
   | Message ID      | (16b)
   +-----+-------+---+
   | Token           | (0-8b var)
   +-----+-------+---+
   | Options         | (variable)
   +-----+-------+---+
   | Payload         | (variable)
   +-----+-------+---+
```

- **Version**: 2b = 01
- **Type (T)**:
  - 00 = CON (confirmable, requires ACK)
  - 01 = NON (non-confirmable)
  - 10 = ACK (response to CON)
  - 11 = RST (reset/error)
- **Token Length (TKL)**: 0-8 bytes
- **Code**: 8b (3b class + 5b detail)
  - Requests: 0.01-0.31 (GET, POST, PUT, DELETE)
  - Responses: 2.xx (success), 4.xx (client error), 5.xx (server error)
- **Message ID**: 16b (duplicate detection)
- **Token**: Client-supplied, echoed in response

**Interaction:**

**Confirmable (CON):**
```
GET /temp -> Server receives -> ACK + Content -> Client
  ID=0x1234   (stored)         ID=0x1234
```

**Non-Confirmable (NON):**
```
GET /temp -> Server receives -> NON + Content -> Client
  ID=0x5678   (no ACK)         ID=0x5679 (new)
             (match by Token)
```

**Retransmission:**

Timeout: $\tau_{retry} = ACK\_TIMEOUT \times 2^{attempt}$

Defaults:
- $ACK\_TIMEOUT = 2$ s
- $ACK\_RANDOM\_FACTOR = 1.5$ (jitter)
- $MAX\_RETRANSMIT = 4$ attempts

Total time: ~60 s worst case

**Observe (RFC 7641) - Push Notifications:**

```
GET /sensor, Observe=0 -> Server ACK, Observe=1
                         -> (time passes)
                         -> NON, Observe=2 (unsolicited)
                         -> NON, Observe=3
             (Client cancels with CON, no Observe)
```

Observe value: 24b sequence number

**Block-wise Transfer (RFC 7959):**

Splits large payloads:

Block option:
- Bits [23:4]: Block Number (up to 2^19 blocks)
- Bits [3:1]: SZX = size exponent
  - Size = 16 * 2^SZX bytes (16-1024)
- Bit 0: M = more blocks

**Example** (4 KB resource, 256-byte blocks):
```
GET /bigfile, Block2=0,5,0 -> Content [256b], Block2=0,5,1
GET /bigfile, Block2=1,5,0 -> Content [256b], Block2=1,5,1
...
GET /bigfile, Block2=15,5,0 -> Content [256b], Block2=15,5,0
```

**DTLS Security:**

Datagram TLS over UDP:

```
ClientHello -> ServerHello, Certificate, ServerKeyExchange
           <- ClientKeyExchange, ChangeCipherSpec, Finished
           -> ChangeCipherSpec, Finished
           Secure communication
```

Session derivation from shared secret

**Options (Selected):**

| Num | Name | Type | Repeatable |
|-----|------|------|-----------|
| 1 | If-Match | opaque | Yes |
| 3 | Uri-Path | string | Yes |
| 4 | Content-Format | uint | No |
| 5 | Uri-Query | string | Yes |
| 6 | Accept | uint | No |
| 11 | Observe | uint | No |
| 12 | Max-Age | uint | No |
| 20 | Block2 | uint | No |
| 27 | Block1 | uint | No |

**Content Formats:**

- 0: text/plain
- 40: application/link-format
- 50: application/json
- 60: application/cbor

**CoAP vs MQTT Comparison:**

| Feature | CoAP | MQTT |
|---------|------|------|
| **Transport** | UDP | TCP |
| **Connection** | Connectionless | Persistent |
| **Header Size** | 4 bytes + options | Variable 2-5 bytes |
| **Overhead/Msg** | ~50-100 bytes | ~80-200 bytes |
| **Request-Response** | Built-in (REST) | Publish-Subscribe |
| **Reliability** | Optional CON/ACK | QoS 0/1/2 |
| **Latency** | Ultra-low (<100ms) | Low (100-500ms) |
| **Power (idle)** | Very low (10-100 µA) | Moderate (1-10 mA) |
| **Scalability** | Good (P2P) | Excellent (broker) |
| **Use Case** | Sensors, IoT devices | IoT, MQTT brokers |

**ArduinoCore Example - CoAP with microcoap Library:**

```cpp
#include <WiFi.h>
#include <WiFiUdp.h>
#include <coap_server.h>

// WiFi
const char* ssid = "YourSSID";
const char* password = "YourPassword";

// CoAP Server
const int COAP_PORT = 5683;
WiFiUDP udp;

// Sensor values
float temperature = 22.5;
float humidity = 50.0;

// CoAP resource handlers
void handleGetTemp(coap_rw_buffer_t *scratch, const coap_packet_t *inpkt, 
                   coap_packet_t *outpkt, uint8_t id_hi, uint8_t id_lo) {
  outpkt->code = COAP_RSPCODE_CONTENT;
  outpkt->content.type = COAP_CONTENTTYPE_TEXT_PLAIN;
  
  char response[32];
  snprintf(response, sizeof(response), "%.1f°C", temperature);
  
  outpkt->payload.p = (uint8_t*)response;
  outpkt->payload.len = strlen(response);
}

void handleGetHumidity(coap_rw_buffer_t *scratch, const coap_packet_t *inpkt,
                       coap_packet_t *outpkt, uint8_t id_hi, uint8_t id_lo) {
  outpkt->code = COAP_RSPCODE_CONTENT;
  outpkt->content.type = COAP_CONTENTTYPE_TEXT_PLAIN;
  
  char response[32];
  snprintf(response, sizeof(response), "%.1f%%", humidity);
  
  outpkt->payload.p = (uint8_t*)response;
  outpkt->payload.len = strlen(response);
}

void handleGetJSON(coap_rw_buffer_t *scratch, const coap_packet_t *inpkt,
                   coap_packet_t *outpkt, uint8_t id_hi, uint8_t id_lo) {
  outpkt->code = COAP_RSPCODE_CONTENT;
  outpkt->content.type = COAP_CONTENTTYPE_APPLICATION_JSON;
  
  char response[128];
  snprintf(response, sizeof(response), 
           "{\"temp\":%.1f,\"humidity\":%.1f,\"ts\":%lu}",
           temperature, humidity, millis());
  
  outpkt->payload.p = (uint8_t*)response;
  outpkt->payload.len = strlen(response);
}

void handlePostSetTemp(coap_rw_buffer_t *scratch, const coap_packet_t *inpkt,
                       coap_packet_t *outpkt, uint8_t id_hi, uint8_t id_lo) {
  // Parse request payload
  if (inpkt->payload.len > 0) {
    char buffer[64] = {0};
    memcpy(buffer, inpkt->payload.p, inpkt->payload.len);
    
    float newTemp = atof(buffer);
    Serial.print("Setting temperature to: ");
    Serial.println(newTemp);
    temperature = newTemp;
    
    outpkt->code = COAP_RSPCODE_CHANGED;  // 2.04
  } else {
    outpkt->code = COAP_RSPCODE_BAD_REQUEST;  // 4.00
  }
}

// CoAP resources table
const coap_endpoint_t endpoints[] = {
  {COAP_METHOD_GET, (const char *)"temperature", handleGetTemp, NULL, 0},
  {COAP_METHOD_GET, (const char *)"humidity", handleGetHumidity, NULL, 0},
  {COAP_METHOD_GET, (const char *)"status", handleGetJSON, NULL, 0},
  {COAP_METHOD_POST, (const char *)"settemp", handlePostSetTemp, NULL, 0},
  {(coap_method_t)0, NULL, NULL, NULL, 0}
};

void setup() {
  Serial.begin(115200);
  delay(1000);
  
  connectToWiFi();
  
  // Start CoAP server
  udp.begin(COAP_PORT);
  
  Serial.print("CoAP Server listening on port ");
  Serial.println(COAP_PORT);
}

void loop() {
  // Handle incoming CoAP packets
  int packetSize = udp.parsePacket();
  
  if (packetSize > 0) {
    uint8_t buf[packetSize];
    int n = udp.read(buf, sizeof(buf));
    
    coap_packet_t inpkt, outpkt;
    uint8_t scratch_raw[32];
    coap_rw_buffer_t scratch = {scratch_raw, sizeof(scratch_raw)};
    
    // Parse incoming CoAP packet
    if (0 == coap_parse(&inpkt, buf, n)) {
      // Handle the request
      coap_handle_req(&scratch, &inpkt, &outpkt);
      
      // Send response
      uint8_t response[128];
      size_t rsplen = coap_build(response, sizeof(response), &outpkt);
      
      udp.beginPacket(udp.remoteIP(), udp.remotePort());
      udp.write(response, rsplen);
      udp.endPacket();
      
      Serial.print("Sent CoAP response: ");
      Serial.print(rsplen);
      Serial.println(" bytes");
    }
  }
  
  // Simulate sensor changes
  static unsigned long lastUpdate = 0;
  if (millis() - lastUpdate > 5000) {
    lastUpdate = millis();
    temperature += (random(-5, 5) / 10.0);
    humidity += (random(-3, 3) / 10.0);
  }
  
  delay(10);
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
  }
}
```

---

### HTTP/HTTPS for IoT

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

- [[Wireless Protocols]]
- [[Cloud Integration and Visualization]]

