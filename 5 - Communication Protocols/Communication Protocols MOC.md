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
| [[USB\|USB]] | 4+ | Full | 12 Mbps–5 Gbps | Debug, peripheral data |

## Industrial (Device-to-Device)

| Protocol | Medium | Distance | Use Case |
|----------|--------|----------|----------|
| [[CAN Bus\|CAN Bus]] | Differential pair | 1 km | Automotive, machinery |
| [[RS-485\|RS-485]] | Differential pair | 1.2 km | Industrial I/O, PLCs |
| [[Modbus\|Modbus RTU/TCP]] | RS-485 / Ethernet | Varies | SCADA, energy meters |
| [[RS-232\|RS-232]] | Single-ended | 15 m | Legacy, debug consoles |
| [[OPC-UA\|OPC-UA]] | Ethernet / IP | Scalable | Industry 4.0, M2M |

## Network Layer

| Protocol | Role | Key Concepts |
|----------|------|--------------|
| [[Ethernet\|Ethernet]] | Wired Data Link | MAC, PHY (MII/RMII), RJ45 |
| [[PoE\|PoE]] | Power + Data | 802.3af/at/bt, PD/PSE |
| [[Network Fundamentals\|IP Networking]] | Routing/Naming | IPv4/v6, DHCP, DNS, NAT, ICMP |

## Wireless

| Protocol                        | Range           | Data Rate      | Use Case             |
| ------------------------------- | --------------- | -------------- | -------------------- |
| [[BLE\|BLE]]     | 10–100 m        | 1–2 Mbps       | Wearables, beacons   |
| [[Wi-Fi\|Wi-Fi]]   | 50–100 m        | Up to 600 Mbps | High-bandwidth IoT   |
| [[Zigbee\|Zigbee]]  | 10–100 m (mesh) | 250 kbps       | Home automation      |
| [[LoRaWAN\|LoRaWAN]] | 2–20 km         | 0.3–50 kbps    | Remote sensors, agri |
| [[ESP-NOW\|ESP-NOW]] | ~200 m          | 1 Mbps         | P2P sensor clusters  |

## Application Layer (IoT)

- [[MQTT\|MQTT]] — Pub/sub over TCP, QoS 0/1/2
- [[CoAP\|CoAP]] — REST over UDP for constrained devices
- [[HTTP-HTTPS\|HTTP/HTTPS]] — Standard REST APIs with TLS
- [[Zigbee2MQTT\|Zigbee2MQTT]] — Open-source Zigbee-to-MQTT bridge (2000+ devices)
- [[Security Fundamentals\|Security Fundamentals]] — TLS, mTLS, Root of Trust, Secure Boot

## Conceptual Overview

- [[Hardware vs Network Communications]] — OSI mapping, latency/energy/overhead comparison, gateway pattern

---

**Parent**: [[Home]]
