---
title: "USB"
aliases:
  - "Universal Serial Bus"
tags:
  - protocol
  - hardware
  - usb
created: 2026-04-17
---

# USB (Universal Serial Bus)

High-speed serial interface for peripherals and host communication.

## USB Versions

| Version | Speed Name | Speed |
|---------|------------|-------|
| USB 1.1 | Full Speed | 12 Mbps |
| USB 2.0 | High Speed | 480 Mbps |
| USB 3.0 | SuperSpeed | 5 Gbps |

## USB Device Classes

- **HID (Human Interface Device)**: Keyboards, mice, generic data (no drivers needed).
- **CDC (Communication Device Class)**: Virtual COM ports (UART bridge).
- **MSC (Mass Storage Class)**: SD card readers, USB drives.
- **DFU (Device Firmware Upgrade)**: Updating firmware over USB.

## Physical Layer

- **VCC (5V)**
- **D+ / D-**: Differential pair for data.
- **GND**
- **Shield**

## USB Enumeration

The process by which a host detects and configures a device:
1. Reset bus.
2. Get Device Descriptor.
3. Assign Address.
4. Get Configuration Descriptor.
5. Select Configuration.

---
## See Also
- [[UART Protocol]]
- [[Development Tools MOC]]
