---
title: "Network Fundamentals"
aliases:
  - "Networking 101"
  - "TCP/IP Stack"
tags:
  - network
  - fundamentals
  - dhcp
  - dns
  - nat
  - icmp
created: 2026-04-17
---

# Network Fundamentals

Core networking concepts for embedded systems, primarily focusing on layers 3 (Network) and 4 (Transport) of the OSI model.

## OSI vs. TCP/IP Model

Embedded IoT devices typically implement the TCP/IP stack (LwIP, FreeRTOS+TCP):

![[osi-model.png|520]]

| Layer | Protocol Examples | Embedded Use |
|-------|-------------------|--------------|
| **7. Application** | MQTT, HTTP, CoAP | Data exchange |
| **4. Transport** | TCP, UDP | Reliability, ports |
| **3. Network** | IP, ICMP | Addressing, routing |
| **2. Data Link** | Ethernet, Wi-Fi | MAC addressing |
| **1. Physical** | RJ45, Radio | Electrical/RF |

## IP Addressing

- **IPv4**: 32-bit (e.g., 192.168.1.50)
- **IPv6**: 128-bit (e.g., fe80::... for link-local)

## DHCP (Dynamic Host Configuration Protocol)

Allows a device to automatically obtain an IP address.

**DORA Process:**
1. **Discover**: Client broadcasts to find a server.
2. **Offer**: Server offers an IP address.
3. **Request**: Client requests the offered address.
4. **Acknowledge**: Server confirms the lease.

## DNS (Domain Name System)

Translates hostnames (e.g., `broker.hivemq.com`) to IP addresses.
Critical for embedded devices to connect to cloud services without hardcoded IPs.

## NAT (Network Address Translation)

Allows multiple devices on a private network (e.g., 192.168.x.x) to share a single public IP. IoT gateways often perform NAT.

## ICMP (Internet Control Message Protocol)

Used for diagnostics (`ping`).
- **Echo Request**: Sent by pinging device.
- **Echo Reply**: Response from target.
- Useful for "Keep-alive" or connectivity checks in firmware.

---
## See Also
- [[Ethernet]]
- [[Wi-Fi]]
- [[TCP-IP Stack]]
