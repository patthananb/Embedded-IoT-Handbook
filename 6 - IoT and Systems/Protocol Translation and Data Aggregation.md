---
title: "Protocol Translation and Data Aggregation"
aliases:
  - "Protocol Translation"
tags:
  - iot
  - protocol-translation
  - data-aggregation
  - ntp
created: 2026-04-14
---

## 6.4 Protocol Translation & Data Aggregation

### Modbus Polling to MQTT Publishing

**Polling Schedule Optimization**

Gateway polls Modbus devices on fixed interval $I_{poll}$. Request-response cycle:

$$T_{cycle} = T_{TX} + \tau_{network} + T_{RX} + T_{processing}$$

For serial Modbus RTU at 9600 baud with 10-byte request/response:

$$T_{cycle} = \frac{10 \times 11}{9600} + 50 + \frac{10 \times 11}{9600} + 5 = 65 \text{ ms}$$

For M devices: Total polling time = $M \times T_{cycle}$.

**MQTT Publish Pattern**

After reading Modbus register, publish to MQTT:

$$topic = \text{``devices/}modbus_{slave\_id}/registers/}register\_address``$$

Payload: JSON with timestamp and value:

```json
{
  "timestamp": 1713010200000,
  "value": 23.5,
  "quality": "good"
}
```

Total latency from sensor to cloud:

$$L_{total} = T_{sense} + T_{poll} + T_{MQTT\_pub} + L_{broker} = t_s + 65 + 5 + 20 = 90 \text{ ms}$$

### Data Normalization and Unit Conversion

**Engineering Unit Conversion**

Modbus typically returns raw integer values. Linear scaling:

$$x_{eng} = \frac{x_{raw} - offset}{scale}$$

Example: 4-20 mA current loop (Modbus register 0-4095) to temperature in Celsius:

$$T_C = -20 + \frac{x_{raw}}{4095} \times 140$$

Conversion error propagation:

$$\sigma_T = \sqrt{\left(\frac{\partial T}{\partial x}\right)^2 \sigma_x^2 + \left(\frac{\partial T}{\partial offset}\right)^2 \sigma_{offset}^2 + ...}$$

**Timestamp Alignment**

Synchronize timestamps across distributed sensors:

$$t_{corrected} = t_{local} + \delta_t$$

where $\delta_t$ is clock offset estimated via NTP. Synchronization accuracy: $\sigma_t < 100$ μs typical.

### Store-and-Forward for Intermittent Connectivity

**Circular Buffer Implementation**

On network disconnection, buffer data locally:

$$B[i] = \{timestamp, device\_id, values[], crc\}$$

Write pointer: $i_{write} = (i_{write} + 1) \mod M$

When reconnected, flush buffer:

$$Data_{flush} = \sum_{k=0}^{M} B[k] \text{ where } B[k] \text{ is valid}$$

Flush time: $T_{flush} = N_{buffered} \times T_{MQTT\_msg}$ where $T_{MQTT\_msg} \approx 10$ ms.

**Circular Buffer Overflow Handling**

When buffer fills, apply priority scheme:

$$Priority = \begin{cases}
1 & \text{if } |v - v_{last\_sent}| > threshold \\
2 & \text{if } \Delta t > retention\_period \\
0 & \text{otherwise (discard)}
\end{cases}$$

Deleting lowest-priority messages ensures critical data survives overflow.

### Time Synchronization (NTP/PTP)

**Network Time Protocol (NTP)**

NTP synchronizes system clock to reference servers. Round-trip delay:

$$\delta = \frac{(t_3 - t_0) - (t_2 - t_1)}{2}$$

where $t_0, t_3$ are client send/receive times and $t_1, t_2$ are server receive/send times.

Clock offset:

$$\theta = \frac{(t_1 - t_0) + (t_2 - t_3)}{2}$$

Typical accuracy: $\sigma_{NTP} \pm 100$ ms over internet, $\pm 1$ ms on LAN.

NTP synchronization overhead: 48-byte UDP packet every 64-1024 seconds depending on stratum.

**Precision Time Protocol (PTP)**

For sub-microsecond accuracy in critical systems. Master-slave synchronization:

$$offset = \frac{[(t_2 - t_1) - (t_4 - t_3)]}{2}$$

where $t_1, t_2$ are sync message timestamps and $t_3, t_4$ are delay-response timestamps.

PTP accuracy: $\sigma_{PTP} < 1$ μs on local network. Requires dedicated hardware timestamping in NIC.

**Distributed Sensor Time Alignment**

For accurate correlation across sensors with clock drift $\rho$ (ppm):

$$t_{corrected}(s) = t_{local}(s) + \rho_s \times t + \theta_s$$

Clock drift estimation via least-squares regression across multiple NTP samples ensures $\sigma_{clock} < 10$ ppm for quartz oscillators.

For safety-critical systems (e.g., motor synchronization across 3-phase drives):

$$\Delta t_{max\_allowed} = \frac{T_{period}}{360°} \times \Delta\theta_{tolerance}$$

10-degree phase tolerance on 60 Hz AC: $\Delta t_{max} = 0.46$ ms, requiring $\sigma_t < 100$ μs.

---

## See Also

- [[Gateway Design and Edge Computing]]
- [[Communication Protocols MOC]]
- [[Communication Protocols MOC]]

