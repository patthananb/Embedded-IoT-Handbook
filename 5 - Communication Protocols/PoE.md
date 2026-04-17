---
title: "PoE"
aliases:
  - "Power over Ethernet"
tags:
  - hardware
  - network
  - poe
created: 2026-04-17
---

# PoE (Power over Ethernet)

PoE allows delivering both data and power over a single Ethernet cable (CAT5e/CAT6).

## Standards

- **PoE (802.3af)**: Up to 15.4W per port.
- **PoE+ (802.3at)**: Up to 30W.
- **PoE++ (802.3bt)**: Up to 60W or 100W.

## Components

- **PSE (Power Sourcing Equipment)**: Network switch or injector that provides power.
- **PD (Powered Device)**: The embedded device (camera, gateway, sensor) that consumes power.

## Implementation in Embedded Systems

Requires a PoE controller (e.g., Si829x) and an Ethernet magnetics module (transformer) designed for PoE to extract the DC voltage from the signal pairs or spare pairs.

---
## See Also
- [[Ethernet]]
- [[Power Electronics MOC]]
