---
title: "Ethernet"
aliases:
  - "IEEE 802.3"
tags:
  - protocol
  - network
  - ethernet
created: 2026-04-17
---

# Ethernet (IEEE 802.3)

The backbone of industrial and wired IoT networking.

## Physical Layer (PHY)

- **10BASE-T**: 10 Mbps over twisted pair.
- **100BASE-TX (Fast Ethernet)**: 100 Mbps. Standard for most microcontrollers.
- **1000BASE-T (Gigabit)**: 1 Gbps. Requires specialized hardware (MPUs).

## Media Access Control (MAC)

- **MAC Address**: 48-bit unique hardware identifier (e.g., `00:0a:95:9d:68:16`).
- **OUI (Organizationally Unique Identifier)**: First 24 bits indicate the manufacturer.

## PHY and MAC in Embedded Systems

Microcontrollers typically have a built-in **MAC** and interface with an external **PHY** chip (e.g., LAN8720, DP83848) via:
- **MII (Media Independent Interface)**: 18 pins.
- **RMII (Reduced MII)**: 9 pins, easier for PCB layout.

## Frame Structure

```
[Preamble][SFD][Dest MAC][Src MAC][Type/Len][Payload][FCS]
   7b       1b    6b       6b       2b       46-1500b  4b
```

---
## See Also
- [[PoE]]
- [[Network Fundamentals]]
- [[Gateway Design and Edge Computing]]
