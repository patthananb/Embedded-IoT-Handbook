---
title: "Communication Protocols MOC"
aliases:
  - "Protocols"
  - "Comms"
tags:
  - moc
  - protocol
created: 2026-04-14
---

# Communication Protocols

> Every protocol an embedded engineer needs — from board-level buses to industrial fieldbus to wireless IoT.

## Board-Level (Chip-to-Chip)

| Protocol | Wires | Duplex | Speed | Use Case |
|----------|-------|--------|-------|----------|
| [[I2C Protocol\|I2C]] | 2 (SDA+SCL) | Half | 100 kHz–3.4 MHz | Sensors, EEPROMs |
| [[SPI Protocol\|SPI]] | 4 (MOSI+MISO+SCK+CS) | Full | Up to 50+ MHz | ADCs, displays, flash |
| [[UART Protocol\|UART]] | 2 (TX+RX) | Full | 9.6–921.6 kbps | Debug, GPS, modems |
| [[1-Wire Protocol\|1-Wire]] | 1 (DQ) | Half | 16 kbps | Temperature sensors |

## Industrial (Device-to-Device)

| Protocol | Medium | Distance | Use Case |
|----------|--------|----------|----------|
| [[Industrial Protocols\|CAN Bus]] | Differential pair | 1 km | Automotive, machinery |
| [[Industrial Protocols\|RS-485]] | Differential pair | 1.2 km | Industrial I/O, PLCs |
| [[Industrial Protocols\|Modbus RTU/TCP]] | RS-485 / Ethernet | Varies | SCADA, energy meters |
| [[Industrial Protocols\|RS-232]] | Single-ended | 15 m | Legacy, debug consoles |

## Wireless

| Protocol                        | Range           | Data Rate      | Use Case             |
| ------------------------------- | --------------- | -------------- | -------------------- |
| [[Wireless Protocols\|BLE]]     | 10–100 m        | 1–2 Mbps       | Wearables, beacons   |
| [[Wireless Protocols\|Wi-Fi]]   | 50–100 m        | Up to 600 Mbps | High-bandwidth IoT   |
| [[Wireless Protocols\|Zigbee]]  | 10–100 m (mesh) | 250 kbps       | Home automation      |
| [[Wireless Protocols\|LoRaWAN]] | 2–20 km         | 0.3–50 kbps    | Remote sensors, agri |
| [[Wireless Protocols\|ESP-NOW]] | ~200 m          | 1 Mbps         | P2P sensor clusters  |
|                                 |                 |                |                      |

## Application Layer (IoT)

- [[IoT Application Protocols|MQTT]] — Pub/sub over TCP, QoS 0/1/2
- [[IoT Application Protocols|CoAP]] — REST over UDP for constrained devices
- [[IoT Application Protocols|HTTP/HTTPS]] — Standard REST APIs with TLS
- [[Wireless Protocols|Zigbee2MQTT]] — Open-source Zigbee-to-MQTT bridge (2000+ devices)

## Conceptual Overview

- [[Hardware vs Network Communications]] — OSI mapping, latency/energy/overhead comparison, gateway pattern

---

**Parent**: [[Home]]
