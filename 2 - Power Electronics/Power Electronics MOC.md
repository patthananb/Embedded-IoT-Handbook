---
title: "Power Electronics MOC"
aliases:
  - "Hardware Design"
tags:
  - moc
  - power-electronics
  - hardware
created: 2026-04-14
---

# Power Electronics & Hardware Design

> From MOSFET switching to DC-DC conversion to manufacturing — everything about the power stage and PCB.

## Notes

### Power Devices & Drives
- [[MOSFET and Gate Drivers]] — Operating regions, gate charge, switching losses, bootstrap drivers
- [[H-Bridge Design]] — Full-bridge topology, PWM schemes, regenerative braking
- [[Buck-Boost Converters and DC-DC Conversion]] — Duty cycle, inductor sizing, CCM/DCM
- [[Snubber Circuits and Voltage Spike Suppression]] — RC/RCD snubbers, transient protection

### Manufacturing & Testing
- [[Design for Manufacturing and Test]] — DFM/DFT, JTAG, boundary scan
- [[PCBA Testing and Manufacturing]] — ICT, flying probe, AOI, functional test
- [[Signal Integrity and EMI-EMC Fundamentals]] — Transmission lines, impedance matching, crosstalk

## Key Formulas

- **MOSFET Saturation**: $I_D = \frac{1}{2}\mu_n C_{ox}\frac{W}{L}(V_{GS} - V_{th})^2$
- **Switching Loss**: $P_{sw} = \frac{1}{2} V_{DS} \cdot I_D \cdot (t_r + t_f) \cdot f_{sw}$
- **Buck Duty Cycle**: $D = V_{out} / V_{in}$
- **Characteristic Impedance**: $Z_0 = \sqrt{L/C}$

---

**Parent**: [[Home]]
