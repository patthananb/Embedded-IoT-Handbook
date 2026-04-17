---
title: "Zigbee"
aliases:
  - "IEEE 802.15.4"
tags:
  - protocol
  - wireless
  - zigbee
created: 2026-04-17
---

# Zigbee (IEEE 802.15.4)

Mesh IoT with self-healing, multiple topologies.

**PHY Layer:**

Bands:
- 2.4 GHz: 16 channels (15-26), 5 MHz spacing, 250 kbps
- 915 MHz: 10 channels, 40 kbps
- 868 MHz: 1 channel, 20 kbps

Modulation: DSSS + OQPSK

**MAC:**

CSMA-CA, backoff: 320 µs/slot

Min CCA: 128 µs

**Network Topologies:**

**Star**: All devices connect to a central coordinator. Centralized but range-limited.

**Tree**: A coordinator is the root; routers form a spanning tree hierarchy with end devices (ED) attached at leaf nodes. Supports multi-hop with depth up to 15 levels.

**Mesh**: All nodes (N) can relay for each other, forming a fully connected peer-to-peer network. Provides maximum resilience and self-healing but higher overhead.

**Addressing:**

- PAN ID: 16-bit
- IEEE addr: 64-bit
- Network addr: 16-bit (assigned by parent)
- Depth: max 15 levels

**AODV Routing:**

Ad Hoc On-Demand Distance Vector (AODV) operates in two phases: (1) RREQ phase: Source broadcasts a Route Request; intermediate nodes relay it until it reaches the destination. (2) RREP phase: Destination unicasts a Route Reply back along the reverse path, recording the next-hop. Data frames then use the recorded route to reach the destination.

**Channel Selection (2.4 GHz):**

16-channel bitmask (channels 15-26):
- Channel N: bit (N-15) set
- All: 0x7FFF

---
## See Also
- [[Communication Protocols MOC]]
- [[Zigbee2MQTT]]
