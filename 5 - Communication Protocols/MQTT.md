---
title: "MQTT"
aliases:
  - "Message Queuing Telemetry Transport"
tags:
  - protocol
  - iot
  - mqtt
created: 2026-04-17
---

# MQTT (Message Queuing Telemetry Transport)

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
## See Also
- [[Communication Protocols MOC]]
- [[Zigbee2MQTT]]
