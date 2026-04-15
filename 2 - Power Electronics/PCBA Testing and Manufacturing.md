---
title: "PCBA Testing and Manufacturing"
aliases:
  - "PCBA Testing"
tags:
  - hardware
  - pcba
  - testing
  - aoi
  - ict
created: 2026-04-14
---

## 2.6 PCBA Testing and Manufacturing

### 2.6.1 Automated Optical Inspection (AOI)

AOI uses high-resolution cameras and image processing to detect manufacturing defects before and after reflow soldering.

**AOI System Capabilities:**

1. **Pre-Reflow Inspection:**
   - Solder paste coverage: volume, area, and placement accuracy
   - Component placement accuracy: within ±0.1 mm tolerance
   - Missing components detection
   - Polarity verification for polarized components

2. **Post-Reflow Inspection:**
   - Solder joint quality: sufficient fillet, no cold joints
   - Coplanarity: component pad level variation detection
   - Short circuits between adjacent pads
   - Lifted or missing components

**AOI Detection Threshold:**

The minimum defect size detectable depends on camera resolution:

$$d_{min} = \frac{f}{M}$$

where $f$ is the pixel size and $M$ is the magnification. For typical AOI systems with 50 µm pixels:

$$d_{min} = 50 \text{ µm at } 1× \text{ magnification}$$

This allows detection of bridged solder between 0.2 mm pitch pads.

**Defect Classification:**

AOI systems classify defects as:
- **Pass (P):** Meets all specifications
- **Fail (F):** Exceeds defect limits
- **Minor (M):** Marginal but acceptable with specification limits
- **Review (R):** Requires human verification

The detection probability follows:

$$P_{det} = 1 - e^{-k \times (d/d_{threshold})^2}$$

where $k$ is a process constant and $d_{threshold}$ is the minimum defect detection size.

### 2.6.2 Flying Probe and In-Circuit Testing

**Flying Probe Test (FPT):**

Flying probe testers use multiple probes that move independently to test nodes on the PCB without a dedicated test fixture.

**Probe Mechanics:**

- Number of probes: typically 4-8 independent probes
- Probe travel speed: up to 100 mm/s
- Probe pressure: 0.5-2 N to avoid pad damage
- Positioning accuracy: ±0.1 mm

The test time per node is:

$$t_{node} = t_{probe\_move} + t_{contact} + t_{measurement}$$

Typical values:
- Probe move time: 50-500 ms depending on distance
- Contact time: 10-50 ms
- Measurement time: 10-100 ms per type

For a 500-node test list on a board 200×100 mm:

Average probe movement distance ≈ 50 mm
$$t_{total} \approx 500 \times (0.2 + 0.05 + 0.05) = 150 \text{ seconds}$$

**Measurement Accuracy:**

Flying probe systems measure:
- Resistance: 0.1 Ω to 10 MΩ range, ±1% accuracy
- Capacitance: 1 pF to 100 µF range, ±5% accuracy
- Inductance: 1 nH to 100 mH range, ±10% accuracy
- Voltage/current: ±0.1% accuracy

### 2.6.3 Functional Testing

Functional testing verifies that the assembled board meets electrical specifications under operating conditions.

**Test Parameters:**

A typical functional test for a power supply board includes:

| Parameter | Min | Typ | Max | Unit |
|-----------|-----|-----|-----|------|
| Input Voltage | 10.8 | 12 | 13.2 | V |
| No-Load Output Voltage | 4.95 | 5.0 | 5.05 | V |
| Output Current @ 5V | - | 10 | - | A |
| Efficiency | 85 | 90 | - | % |
| Output Ripple | - | - | 50 | mV |
| Transient Response (load step) | - | - | 200 | mV |
| Soft Start Time | - | 200 | 300 | ms |

**Test Vector Generation:**

For digital circuits, functional testing uses test vectors (stimulus-response pairs). The number of test vectors required is:

$$N_{vectors} = 2^{I} - 1$$

for exhaustive testing of a circuit with $I$ inputs. For large circuits, this becomes impractical; instead, pseudo-random testing with a specific fault coverage target is used:

$$FC = 1 - \frac{N_{undetected}}{N_{faults}}$$

A typical target functional test coverage is 85-95% of all possible faults.

**Test Time and Throughput:**

Total test time per unit includes:

$$t_{total} = t_{setup} + t_{program} + N_{vectors} \times t_{vector} + t_{measurement}$$

For a typical test program with 10,000 test vectors at 10 MHz test frequency:

$$t_{total} = 5 + 10 + (10000 \times 100 \text{ ns}) + 20 = 1,035 \text{ ms} \approx 1 \text{ second}$$

The throughput (units per hour) at multiple testers is:

$$\text{Throughput} = \frac{3600}{t_{total} + t_{handling}}$$

For 1 second test time and 0.5 second handling time:

$$\text{Throughput} = \frac{3600}{1.5} = 2,400 \text{ units/hour per tester}$$

---

## See Also

- [[Design for Manufacturing and Test]]
- [[Signal Integrity and EMI-EMC Fundamentals]]
- [[Hardware Tools]]
