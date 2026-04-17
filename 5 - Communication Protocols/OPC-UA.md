---
title: "OPC-UA"
aliases:
  - "Open Platform Communications Unified Architecture"
tags:
  - protocol
  - industrial
  - opcua
created: 2026-04-17
---

# OPC-UA (Open Platform Communications Unified Architecture)

A platform-independent, service-oriented architecture for industrial automation.

## Key Features

- **Platform Independent**: Runs on Windows, Linux, RTOS, and even microcontrollers.
- **Secure**: Built-in encryption, authentication, and auditing.
- **Information Modeling**: Allows defining complex data structures and relationships, not just raw registers.
- **Scalability**: From small sensors to enterprise-level SCADA systems.

## Architecture

- **Client-Server**: Standard request-response interaction.
- **Pub-Sub**: Modern addition for high-speed, many-to-many communication.

## Embedded Implementation

Open-source stacks like **open62541** (C) allow implementing OPC-UA servers on embedded Linux or even high-end microcontrollers (ESP32, STM32).

---
## See Also
- [[Communication Protocols MOC]]
- [[Modbus]]
- [[Industrial IoT (IIoT)]]
