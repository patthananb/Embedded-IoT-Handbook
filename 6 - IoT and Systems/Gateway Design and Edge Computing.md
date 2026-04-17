---
title: "Gateway Design and Edge Computing"
aliases:
  - "Edge Computing"
tags:
  - iot
  - gateway
  - edge-computing
  - data-aggregation
created: 2026-04-14
---

## 6.2 Gateway Design & Edge Computing

### Protocol Translation Architecture

**Modbus RTU to MQTT Flow**

A typical gateway translates legacy Modbus RTU devices to modern MQTT brokers:

```
[Modbus Slave 1] \
[Modbus Slave 2]  --> [Gateway] --> [MQTT Broker] --> [Cloud/Applications]
[Modbus Slave 3] /
```

Gateway polling interval determination:

$$I_{poll} = \max\left(\frac{P_{max}}{B_{modbus}}, T_{min\_interval}\right)$$

where $P_{max}$ is maximum request payload and $B_{modbus}$ is serial link bandwidth.

For serial Modbus at 19.2 kbps with 11 bits per character:

$$T_{TX} = \frac{(6 + overhead) \times 11}{19200} \approx 4 \text{ ms per request}$$

**Latency Comparison: Edge vs Cloud**

Edge Computing latency budget:

$$L_{edge} = t_{sense} + t_{process\_local} + t_{transmit\_to\_cloud}$$

Cloud Computing latency budget:

$$L_{cloud} = t_{sense} + t_{transmit\_to\_cloud} + t_{process\_cloud} + t_{return}$$

For real-time control requiring $L < 100$ ms, edge processing is mandatory when $t_{process\_cloud} > 50$ ms.

Example: Temperature sensor with 1 Hz sampling
- Edge: $L_{edge} = 1 + 5 + 20 = 26$ ms
- Cloud: $L_{cloud} = 1 + 20 + 100 + 20 = 141$ ms

Edge computing reduces latency by factor: $\frac{L_{cloud}}{L_{edge}} = 5.4\times$

### Data Aggregation Strategies

**Downsampling**

Reducing sampling rate by factor $n$ decreases data volume:

$$V_{reduced} = \frac{V_{original}}{n}$$

Must apply anti-aliasing filter with cutoff $f_c = \frac{f_s}{2n}$ to prevent aliasing per Nyquist criterion.

**Change-of-Value (COV) Reporting**

Transmit only when value changes beyond deadband $\Delta_{band}$:

$$transmit = |x_n - x_{n-1}| > \Delta_{band}$$

Effective bandwidth reduction:

$$B_{saved} = B_{original} \times \left(1 - P_{change}\right)$$

For stable sensor with 5% value fluctuation, $P_{change} \approx 0.15$, saving 85% of transmissions.

**Deadband Filtering**

Hysteresis-based approach:

$$\begin{cases}
y = 1 & \text{if } x > x_0 + \frac{\Delta}{2} \\
y = 0 & \text{if } x < x_0 - \frac{\Delta}{2} \\
y = y_{prev} & \text{otherwise}
\end{cases}$$

Prevents chattering and reduces state transitions by 60-90% in noisy environments.

**Averaging (Moving Average)**

Exponential moving average for real-time filtering:

$$y_n = \alpha x_n + (1-\alpha) y_{n-1}$$

where $\alpha = \frac{2}{N+1}$ for $N$-period smoothing. Time constant: $\tau = \frac{N}{2f_s}$

### Gateway Hardware Sizing

**CPU Selection for Real-Time Processing**

Processing capacity required:

$$F_{required} = \sum_{i=1}^{M} f_i$$

where $f_i$ is processing frequency for device $i$.

For 100 Modbus devices polled at 1 Hz with 5 ms processing per device:

$$F_{required} = 100 \times 1 \times 5 = 500 \text{ ms/s} = 50\% \text{ CPU load}$$

Thermal design power (TDP) consideration: $P_{thermal} = P_{static} + P_{dynamic} = P_{static} + CV^2 f$

**Memory Sizing for Circular Buffering**

For store-and-forward when network unavailable:

$$M_{buffer} = \sum_{i=1}^{N} R_i \times T_{max\_outage} + M_{overhead}$$

where $R_i$ is data rate (bytes/s) for sensor $i$ and $T_{max\_outage}$ is maximum acceptable outage.

Example: 50 sensors at 100 bytes/min with 1-hour outage tolerance:

$$M_{buffer} = 50 \times \frac{100}{60} \times 3600 + 1MB \approx 302 MB$$

**Watchdog Timer Implementation**

Watchdog resets system if software hangs. Pet interval:

$$T_{pet} < T_{watchdog} < 10 \times T_{loop\_max}$$

For 100 ms main loop cycle with 1 s watchdog: $T_{pet} = 500$ ms ensures safety margin.

---

## See Also

- [[Protocol Translation and Data Aggregation]]
- [[Industrial IoT (IIoT)]]
- [[Communication Protocols MOC]]
- [[Communication Protocols MOC]]
- [[Cloud Integration and Visualization]]

