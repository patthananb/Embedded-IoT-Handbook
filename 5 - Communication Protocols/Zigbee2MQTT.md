---
title: "Zigbee2MQTT"
aliases:
  - "Zigbee-to-MQTT Gateway"
tags:
  - protocol
  - gateway
  - zigbee
  - mqtt
created: 2026-04-17
---

# Zigbee2MQTT (Zigbee-to-MQTT Gateway)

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

This bridges the gap between the Zigbee mesh network (low-power, 250 kbps, 10–100 m) and standard IoT application protocols ([[MQTT]]), enabling Zigbee sensors to appear as standard MQTT topics.

---
## See Also
- [[Zigbee]]
- [[MQTT]]
- [[Gateway Design and Edge Computing]]
