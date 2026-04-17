---
title: "Industrial IoT (IIoT)"
aliases:
  - "IIoT"
  - "Industry 4.0"
tags:
  - iot
  - iiot
  - industry-4-0
  - smart-factory
  - opc-ua
created: 2026-04-14
---

## 6.1 Industrial IoT (IIoT)

### Factory Systems & Smart Factory

**OPC-UA Architecture**

OPC Unified Architecture (OPC-UA) provides a platform-independent service-oriented architecture for real-time industrial communication. The protocol operates in two primary modes:

- **Client-Server Model**: Synchronous request-response where clients initiate read/write operations. Latency is bounded by network round-trip time: $L_{req-res} = 2 \times L_{network} + T_{server\_process}$

- **Publisher-Subscriber Model**: Asynchronous publish pattern where servers push value changes to subscribed clients. This reduces polling overhead and is modeled as: $Bandwidth_{saved} = f_{poll} \times P_{msg} - f_{pub} \times P_{msg}$, where $f_{poll}$ is polling frequency, $f_{pub}$ is publication frequency (triggered only on change), and $P_{msg}$ is message payload size.

OPC-UA security employs a three-layer model: transport layer (TLS/SSL), message layer (digital signatures), and application layer (authentication tokens). The security overhead factor is: $O_{security} = \frac{P_{encrypted}}{P_{original}} = 1 + \frac{IV + tag + padding}{P_{original}}$

**ISA-95 Hierarchical Levels**

The ISA-95 standard defines five automation levels:

- **Level 0 (Field)**: Sensors and actuators. Physical measurement equation: $x(t) = A\sin(\omega t + \phi) + \epsilon(t)$, where $\epsilon(t)$ is measurement noise

- **Level 1 (Control)**: PLCs and controllers implementing closed-loop control: $u(t) = K_p e(t) + K_i \int e(\tau)d\tau + K_d \frac{de(t)}{dt}$ (PID control)

- **Level 2 (Supervision)**: SCADA systems monitoring aggregated device state

- **Level 3 (Planning)**: Manufacturing Execution Systems (MES) optimizing production schedules

- **Level 4 (Enterprise)**: ERP systems managing business logic and resource allocation

**MES Integration & Data Historian**

Manufacturing Execution Systems aggregate real-time data across all ISA-95 levels. Data historians store time-series data at configurable intervals. The compression ratio for streaming data with redundancy elimination is:

$$C_r = \frac{S_{original}}{S_{compressed}} = \frac{1}{1 - r}$$

where $r$ is the redundancy ratio. For industrial applications with 70% value repetition, $C_r = 3.33$.

Historian query performance for large datasets employs downsampling:

$$f_{sampled} = \frac{f_{original}}{n}$$

where $n$ is the downsampling factor. A 1-hour trend at 100 Hz (360,000 samples) downsampled to 1 Hz requires only 3,600 samples for display while preserving critical features.

---

### Industry 4.0

**Cyber-Physical Systems Architecture**

Industry 4.0 integrates cyber (software/computing) and physical (mechanical/industrial) processes. A CPS closed-loop architecture has five stages:

1. **Sensing**: $y(t) = G(s) \times u(t) + n(t)$, where $G(s)$ is the physical system transfer function, $u(t)$ is control input, and $n(t)$ is environmental noise

2. **Computing**: Edge/cloud processing executing algorithms in latency $L_{compute}$

3. **Decision**: Feedback control law: $u(t) = K(s) \times e(t)$ where $K(s)$ is the controller

4. **Communication**: Network introduces variable delay $\tau(t) \in [L_{min}, L_{max}]$

5. **Actuation**: Physical system responds with time constant $\tau_p$

The overall closed-loop response including communication delay becomes: $\frac{Y(s)}{R(s)} = \frac{G(s)K(s)e^{-\tau s}}{1 + G(s)K(s)e^{-\tau s}}$

**Predictive Maintenance Theory**

Predictive maintenance (PdM) uses condition monitoring to forecast equipment failure, avoiding unexpected downtime. The cost optimization equation is:

$$TCO = C_{preventive} \times n_{preventive} + C_{corrective} \times n_{failures} + C_{downtime} \times T_{downtime}$$

Early detection of bearing degradation uses **Fast Fourier Transform (FFT) analysis** of vibration signals. Critical bearing fault frequencies are calculated as:

- **Ball Pass Frequency Outer race (BPFO)**: 
$$BPFO = \frac{n}{2}\left(1 - \frac{B_d}{P_d}\cos\alpha\right) \times \frac{RPM}{60}$$

- **Ball Pass Frequency Inner race (BPFI)**: 
$$BPFI = \frac{n}{2}\left(1 + \frac{B_d}{P_d}\cos\alpha\right) \times \frac{RPM}{60}$$

- **Ball Spin Frequency (BSF)**: 
$$BSF = \frac{P_d}{2B_d}\left(1 - \left(\frac{B_d}{P_d}\cos\alpha\right)^2\right) \times \frac{RPM}{60}$$

where:
- $n$ = number of rolling elements
- $B_d$ = rolling element diameter (mm)
- $P_d$ = bearing pitch diameter (mm)
- $\alpha$ = contact angle (radians)
- $RPM$ = shaft rotational speed

Fault detection uses energy analysis in sidebands around fault frequencies:

$$E_{fault} = \int_{f_0 - \Delta f}^{f_0 + \Delta f} S(f) df$$

where $S(f)$ is the power spectral density and $f_0$ is the fault frequency. Threshold: $E_{fault} > T_{threshold}$ indicates incipient fault.

**Digital Twin Concept**

A digital twin creates a virtual replica of a physical asset, synchronized through bidirectional data flow:

$$State_{physical}(t) \leftrightarrow State_{digital}(t)$$

with synchronization error bounded by:

$$\epsilon(t) = |State_{physical}(t) - State_{digital}(t)| < \epsilon_{max}$$

The digital twin enables offline simulation and optimization:

$$J = \sum_{k=1}^{N} (y_k - y_{target})^2 + \lambda \sum_{k=1}^{N} \Delta u_k^2$$

where the first term is tracking error and the second is control effort, regularized by $\lambda$.

**Building Automation**

### Building Automation

**BACnet Protocol Stack**

BACnet (Building Automation and Control Networks) uses multiple data link layers:

- **MS/TP (Master-Slave/Token Passing)**: Half-duplex serial at 9.6-76.8 kbps. Token holding time: $T_{hold} = 20$ ms minimum. Maximum frame size: 1500 octets. For 32 devices: $T_{cycle} = 32 \times (T_{TX} + T_{RX} + T_{gap})$

- **BACnet/IP**: Encapsulation over standard Ethernet. Maximum bandwidth utilization: $U = \frac{\sum P_{app}}{B_{link}} \leq 80\%$ for deterministic behavior

BACnet's APDU (Application Protocol Data Unit) structure includes:

$$APDU_{length} = 4 + L_{tag} + L_{service\_data}$$

**KNX Protocol**

KNX is a European standard for building control using twisted-pair cabling (TP), RF, or IP. The KNX addressing scheme: Group Address = $H/M/L$ (5/3/8 bits), allowing $32 \times 8 \times 256 = 65,536$ addressable group objects.

Data transmission rate: 9.6 kbps on TP medium. Propagation delay: $\tau \approx 5$ μs/meter for twisted pair.

**HVAC PID Control Loops**

Heating, Ventilation, and Air Conditioning systems employ cascaded PID controllers. The primary control loop regulates space temperature:

$$u(t) = K_p e(t) + K_i \int_0^t e(\tau) d\tau + K_d \frac{de(t)}{dt}$$

where $e(t) = T_{setpoint} - T_{measured}$.

In discrete form (for embedded controllers):

$$u[n] = K_p e[n] + K_i \sum_{j=0}^{n} e[j] + K_d(e[n] - e[n-1])$$

Tuning parameters using Ziegler-Nichols method:
- Ultimate gain: $K_u$ (gain at oscillation threshold)
- Oscillation period: $T_u$
- Recommended tuning: $K_p = 0.6 K_u$, $K_i = \frac{1.2K_u}{T_u}$, $K_d = \frac{3K_u T_u}{40}$

**Occupancy-Based Optimization**

Comfort and energy efficiency are balanced by occupancy detection:

$$Energy_{saved} = \sum_{i=1}^{N} P_i \times (1 - O_i(t)) \times \Delta t$$

where $O_i(t) \in [0,1]$ is occupancy confidence for zone $i$.

Thermal mass consideration: $C_p \frac{dT}{dt} = U_A(T_{outside} - T_{inside}) + Q_{HVAC} + Q_{solar} + Q_{occupant}$

with time constant $\tau = \frac{C_p}{U_A}$ (typically 1-4 hours for buildings).

---

## See Also

- [[Communication Protocols MOC]]
- [[Gateway Design and Edge Computing]]
- [[Cloud Integration and Visualization]]
- [[Communication Protocols MOC]]

