---
title: "Cloud Integration and Visualization"
aliases:
  - "Node-RED"
  - "Grafana"
  - "Mosquitto"
tags:
  - iot
  - cloud
  - mosquitto
  - node-red
  - grafana
created: 2026-04-14
---

## 6.3 Cloud Integration & Visualization

### MQTT Brokers (Mosquitto)

**mosquitto.conf Configuration**

Key performance parameters:

```
max_connections = -1                    # Unlimited connections
max_queued_messages = 1000              # Per-client queue depth
message_size_limit = 20971520           # 20 MB max payload
allow_anonymous = false                 # Require authentication
autosave_interval = 1800                # Persistence interval (seconds)
```

Connection overhead per client:

$$M_{per\_client} = M_{fixed} + N_{subscriptions} \times 128 \text{ bytes}$$

Typical $M_{fixed} \approx 2$ KB per connection.

**Bridge Configuration for Multi-Site**

Remote site bridges data to central broker:

```
connection site1_bridge
address central.broker:1883
topic sensors/site1/# both 2 "site1/"
```

Bridge synchronization introduces latency:

$$L_{bridge} = L_{local} + L_{WAN} + L_{central}$$

With WAN RTT of 50 ms and local processing of 10 ms: $L_{bridge} \approx 110$ ms.

**ACL Authentication**

Access Control Lists restrict topic publishing/subscription:

```
user device_A
topic write sensors/temperature/#
topic read commands/device_A/#
```

Authentication overhead: $T_{auth} = 1-5$ ms for token validation.

**QoS Handling**

Three Quality of Service levels for MQTT:

- **QoS 0 (At Most Once)**: Fire-and-forget. Loss rate $P_{loss} = P_{network\_loss}$

- **QoS 1 (At Least Once)**: Acknowledged delivery. Retry interval $T_{retry}$:
$$N_{retries} = \log\left(\frac{t_{timeout}}{T_{retry}}\right)$$

- **QoS 2 (Exactly Once)**: Four-way handshake (PUBLISH → PUBREC → PUBREL → PUBCOMP):
$$L_{QoS2} = 4 \times L_{network} + 3 \times T_{broker\_processing}$$

For 100 ms RTT: $L_{QoS2} \approx 430$ ms per message.

**Persistence**

Broker persistence maintains messages across restart. Database write latency:

$$T_{persist} = T_{disk\_write} + T_{fsync}$$

Typically 1-10 ms. For 1000 msg/s: $T_{disk} = 1000 \times 5 \text{ ms} = 5$ seconds of disk I/O per second.

---

### Node-RED Flow Programming

**Flow-Based Programming Paradigm**

Node-RED implements visual dataflow programming where messages flow through interconnected nodes:

$$Output_{downstream} = f(Input_{upstream})$$

Each node executes asynchronously. Message queue depth per node:

$$Q_{depth} = \frac{f_{input} - f_{process}}{f_{input}} \times \Delta t$$

where $f_{input}$ is arrival rate and $f_{process}$ is processing rate.

**Function Nodes (JavaScript Execution)**

Custom JavaScript functions process messages:

```javascript
// Example: Temperature conversion and threshold detection
var celsius = msg.payload;
var fahrenheit = (celsius * 9/5) + 32;
msg.threshold_exceeded = (celsius > 30);
return msg;
```

Execution context maintains state:

$$\text{context} = \{global, flow, node\} \text{ scopes}$$

Processing time per invocation: $T_{function} = 0.5-5$ ms depending on complexity.

**MQTT In/Out Nodes**

Subscribes to topics and publishes messages. Topic subscription overhead:

$$N_{topics\_max} = \frac{M_{available}}{S_{per\_topic}}$$

where $S_{per\_topic} \approx 256$ bytes for subscription state. With 512 MB available: $N_{topics\_max} \approx 2M$ topics.

**Dashboard Widgets**

Real-time visualization elements: gauge, chart, text, button. Dashboard server overhead:

$$B_{dashboard} = \sum_{i=1}^{N} (\text{update\_rate}_i \times \text{payload\_size}_i)$$

For 100 widgets updating at 1 Hz with 100 bytes each: $B_{dashboard} = 10$ KB/s ≈ 80 Kbps.

**Custom Node Development**

Extend Node-RED with custom nodes (HTML + JavaScript):

```
node_module/
├── package.json
├── node.html          # UI and properties
└── node.js            # Runtime implementation
```

Node registration: $T_{register} = 10-50$ ms per node on startup.

---

### Grafana Time-Series Visualization

**InfluxDB Query Examples**

InfluxDB 1.8 line protocol for measurement storage:

$$measurement,tags... \ fields... \ timestamp$$

Standard query for temperature trend:

```
SELECT mean("temperature") FROM "sensors" 
WHERE time > now() - 1h AND "location" = 'warehouse' 
GROUP BY time(1m), "device_id"
```

This returns hourly data downsampled to 1-minute bins. Query execution latency:

$$L_{query} = T_{parse} + T_{index\_lookup} + T_{aggregation}$$

Typical values: 10 ms + 5 ms + 25 ms = 40 ms for 1M datapoints.

**Continuous Aggregates**

Pre-compute hourly/daily aggregates:

```
CREATE CONTINUOUS AGGREGATE hourly_avg AS
SELECT time_bucket('1 hour', time) AS hour,
       device_id,
       AVG(temperature) as avg_temp
FROM sensors
GROUP BY hour, device_id
```

Query speedup factor: $\frac{T_{raw\_query}}{T_{aggregate\_query}} = 50-100\times$ for year-long queries.

**Panel Types**

- **Timeseries Panel**: $N_{points} = (T_{end} - T_{start}) / \Delta T$ points rendered. GPU rendering threshold: $N_{points} > 100K$ requires downsampling.

- **Stat Panel**: Single value with threshold coloring:
$$\text{color} = \begin{cases} \text{red} & \text{if } v > T_{critical} \\ \text{yellow} & \text{if } v > T_{warning} \\ \text{green} & \text{otherwise} \end{cases}$$

- **Heatmap Panel**: 2D histogram of value frequency over time.

**Alerting Rules**

Alert threshold conditions:

$$Alert = \begin{cases} 
\text{FIRING} & \text{if } f(v_1, ..., v_n) > T_{threshold} \text{ for } T_{duration} \\
\text{OK} & \text{otherwise}
\end{cases}$$

Hysteresis prevents alert flapping:

$$\text{FIRING if } v > T_{upper}, \quad \text{OK if } v < T_{lower}$$

**Dashboard Variables**

Template variables enable parameterized queries. Variable substitution:

```
SELECT mean("${metric}") FROM "${measurement}" 
WHERE "location" = '${location}'
```

Reduces dashboard count from $N_{metrics} \times N_{locations}$ to single parameterized dashboard.

---

## See Also

- [[Communication Protocols MOC]]
- [[Gateway Design and Edge Computing]]
- [[Industrial IoT (IIoT)]]

