---
title: "CoAP"
aliases:
  - "Constrained Application Protocol"
tags:
  - protocol
  - iot
  - coap
created: 2026-04-17
---

# CoAP (Constrained Application Protocol, RFC 7252)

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
## See Also
- [[Communication Protocols MOC]]
- [[MQTT]]
