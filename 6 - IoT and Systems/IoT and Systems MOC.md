---
title: "IoT and Systems MOC"
aliases:
  - "IoT Systems"
tags:
  - moc
  - iot
created: 2026-04-14
---

# IoT & Systems

> From factory floor to cloud dashboard — system architecture for Industrial IoT.

## Data Flow

```
Sensors → [[Industrial Protocols|Fieldbus]] → [[Gateway Design and Edge Computing|Edge Gateway]]
    → [[IoT Application Protocols|MQTT]] → [[Cloud Integration and Visualization|Cloud/Grafana]]
```

## Notes

- [[Industrial IoT (IIoT)]] — ISA-95, OPC-UA, Industry 4.0, predictive maintenance, building automation
- [[Gateway Design and Edge Computing]] — Protocol translation, edge processing, latency analysis
- [[Cloud Integration and Visualization]] — Mosquitto broker, Node-RED flows, Grafana dashboards
- [[Protocol Translation and Data Aggregation]] — Modbus→MQTT, store-and-forward, NTP/PTP sync

## Key Formulas

- **Edge Latency**: $t_{edge} = t_{sense} + t_{process} + t_{transmit}$
- **Cloud Latency**: $t_{cloud} = t_{sense} + t_{transmit} + t_{cloud\_proc} + t_{return}$
- **Bearing Fault (BPFO)**: $f = \frac{n}{2}\left(1 - \frac{B_d}{P_d}\cos\alpha\right) \times \frac{RPM}{60}$

---

**Parent**: [[Home]]
