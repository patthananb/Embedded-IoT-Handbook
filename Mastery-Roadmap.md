# 🏆 The ESP32 Mastery Challenge: 100 Projects from Zero to Hero

Welcome to the **Embedded & IoT Mastery Roadmap**. This isn't just a list of ideas—it is a progressive curriculum designed to take you from blinking your first LED to architecting industrial-grade IoT systems.

## 🛠 How to Use This Roadmap
1.  **Don't skip levels**: Each tier builds the "muscle memory" needed for the next.
2.  **Understand the Math**: If a project lists a formula, ensure you can derive it before moving on.
3.  **Check the Vault**: Most of the theory required for these challenges is documented in the **[[Home|MOCs]]** of this vault.

---

## 🟢 Level 1: The Foundation (Beginner)
*Focus: GPIO, Basic I/O, and Built-in Peripherals.*
**Goal**: Master the hardware/software interface.

- [ ] 01. **Blink Onboard LED**: The "Hello World" of hardware.
- [ ] 02. **External LED & Ohm's Law**: Calculate $R = (V_{cc} - V_f) / I_f$.
- [ ] 03. **Button-Controlled LED**: Digital input with internal pull-ups.
- [ ] 04. **Software Debouncing**: Implement a ~20ms lockout for physical switches.
- [ ] 05. **PWM LED Fade**: Theory: $V_{avg} = D \times V_{cc}$.
- [ ] 06. **RGB Color Mixing**: Using 3-channel PWM (LEDC).
- [ ] 07. **12-bit ADC Reading**: Map 0–4095 to voltage.
- [ ] 08. **Internal Temp Logger**: Monitor the ESP32's silicon temperature.
- [ ] 09. **Light Meter**: Use a Photoresistor (LDR) and ADC.
- [ ] 10. **Tone Generator**: Calculate frequency $f = 1 / T$ for a passive buzzer.
- [ ] 11. **Servo Sweep**: Master 50Hz PWM with 1–2ms pulse widths.
- [ ] 12. **Ultrasonic Distance**: Calculate $d = (t \times v_{sound}) / 2$.
- [ ] 13. **PIR Motion Alarm**: Interrupt-driven movement detection.
- [ ] 14. **DHT22 Climate Sensor**: Digital protocol reading.
- [ ] 15. **I2C LCD 16x2**: First steps in the [[I2C Protocol]].
- [ ] 16. **OLED Graphics**: Drawing primitives on an SSD1306.
- [ ] 17. **Rotary Encoder**: Implement quadrature decoding.
- [ ] 18. **Matrix Keypad**: Scanning rows and columns.
- [ ] 19. **Relay Control**: Switching high-voltage loads safely with opto-isolation.
- [ ] 20. **Capacitive Touch**: Use the ESP32’s built-in touch-sensitive pins.

---

## 🟡 Level 2: The Communicator (Intermediate)
*Focus: Communication Protocols, Advanced Sensors, and Data Streams.*
**Goal**: Learn how devices talk to each other and the world.

- [ ] 21. **Analog Joystick**: 2-axis ADC control.
- [ ] 22. **MPU6050 Accelerometer**: Tilt detection via I2C.
- [ ] 23. **Gesture Recognition**: Using APDS9960.
- [ ] 24. **Color Detection**: TCS34725 sensor integration.
- [ ] 25. **Barometric Altimeter**: Use $h = 44330 \times (1 - (P/P_0)^{0.1903})$.
- [ ] 26. **Air Quality Monitor**: MQ-135 analog gas sensing.
- [ ] 27. **Smart Watering**: Soil moisture ADC + Relay pump.
- [ ] 28. **Weather Station**: BME280 Environment monitoring.
- [ ] 29. **GPS Tracker**: UART NMEA parsing with NEO-6M.
- [ ] 30. **RFID Door Lock**: SPI-based access control with RC522.
- [ ] 31. **Biometric Access**: R307 Fingerprint scanning.
- [ ] 32. **DS3231 RTC**: Keeping time during power loss.
- [ ] 33. **NeoPixel Animations**: WS2812B bit-banging/RMT control.
- [ ] 34. **8x8 LED Matrix**: SPI-based MAX7219 scrolling text.
- [ ] 35. **TFT Graphics**: Full-color ST7735 display menus.
- [ ] 36. **SD Card Logging**: SPI/FAT32 data persistence.
- [ ] 37. **IR Remote Decoder**: NEC Protocol transmitter/receiver.
- [ ] 38. **Bluetooth Serial**: Legacy SPP communication to mobile.
- [ ] 39. **BLE Heart Rate**: Advertising GATT services.
- [ ] 40. **BLE Beacon Scanner**: RSSI-based distance estimation.
- [ ] 41. **Wi-Fi Station**: Connect to infrastructure.
- [ ] 42. **Wi-Fi Access Point**: Create a local captive portal.
- [ ] 43. **Async Web Server**: Control hardware via browser.
- [ ] 44. **OTA Updates**: Wireless firmware flashing.
- [ ] 45. **HTTP POST**: Sending data to cloud APIs (ThingSpeak/REST).

---

## 🟠 Level 3: The Architect (Advanced-Intermediate)
*Focus: IoT Architecture, Industrial Protocols, and Motion Control.*
**Goal**: Design systems that are resilient, scalable, and powerful.

- [ ] 46. **MQTT Pub/Sub**: The backbone of IoT ([[MQTT]]).
- [ ] 47. **Node-RED Dashboard**: Visualizing real-time telemetry.
- [ ] 48. **InfluxDB & Grafana**: Time-series data persistence.
- [ ] 49. **Home Assistant**: MQTT Discovery for smart home integration.
- [ ] 50. **Telegram Bot**: Remote command and control via API.
- [ ] 51. **ESP-NOW Mesh**: P2P low-latency communication.
- [ ] 52. **ESP-MESH**: Self-healing large-scale topologies.
- [ ] 53. **WebSocket Joystick**: Real-time browser-to-ESP control.
- [ ] 54. **Modbus RTU Master**: Reading industrial sensors ([[Modbus]]).
- [ ] 55. **Modbus TCP Server**: Exposing data to PLC networks.
- [ ] 56. **Protocol Gateway**: Bridging Modbus RTU to TCP.
- [ ] 57. **CAN Bus Node**: Automotive networking ([[CAN Bus]]).
- [ ] 58. **LoRa Telemetry**: Long-range, low-power RF ([[LoRaWAN]]).
- [ ] 59. **LoRaWAN Node**: Connecting to The Things Network (TTN).
- [ ] 60. **DC Motor PID**: Implement $u(t) = K_p e + K_i \int e dt + K_d \frac{de}{dt}$.
- [ ] 61. **Stepper Microstepping**: Precise motion with A4988.
- [ ] 62. **Six-Step BLDC**: Hall-effect commutation (60° phases).
- [ ] 63. **Sensorless BLDC**: Back-EMF zero-crossing detection.
- [ ] 64. **SimpleFOC Skeleton**: Initial [[Field-Oriented Control (FOC)]] implementation.
- [ ] 65. **H-Bridge Design**: MOSFET driving with dead-time.
- [ ] 66. **Solar MPPT**: Implement Perturb & Observe algorithms.
- [ ] 67. **Energy Metering**: PZEM-004T UART integration.
- [ ] 68. **Current Sensing**: ACS712 Hall-effect calibration.
- [ ] 69. **Offline Voice**: ESP-Skainet wake-word detection.
- [ ] 70. **Audio FFT**: Real-time spectrum analysis.

---

## 🔴 Level 4: The Senior Engineer (Advanced)
*Focus: Real-Time OS, DSP, Security, and Multicore Optimization.*
**Goal**: Optimize performance and lock down security.

- [ ] 71. **FreeRTOS Scheduling**: Mutexes, Semaphores, and Queues.
- [ ] 72. **Multicore Pinning**: Separate Comms (Core 0) from Control (Core 1).
- [ ] 73. **Interrupt Frequency Counter**: Input capture with µs precision.
- [ ] 74. **High-Speed ADC with DMA**: 2 Msps data acquisition.
- [ ] 75. **DAC Waveform Gen**: Sine wave generation via LUT.
- [ ] 76. **Digital Filters**: Implement FIR/IIR in C.
- [ ] 77. **USB HID**: ESP32-S3 as a custom keyboard/mouse.
- [ ] 78. **USB MSC**: Drive emulation for file transfer.
- [ ] 79. **Secure MQTT (mTLS)**: X.509 client certificate auth.
- [ ] 80. **HTTPS Server**: Secure local web dashboards.
- [ ] 81. **Flash Encryption**: Secure boot and eFuse programming.
- [ ] 82. **VPN Telemetry**: WireGuard tunnel implementation.
- [ ] 83. **Promiscuous Mode**: Wi-Fi packet sniffing and analysis.
- [ ] 84. **Deauth Detector**: Monitoring for network attacks.
- [ ] 85. **Protocol Bridge**: BLE to Wi-Fi/MQTT bridge.
- [ ] 86. **Matter/Thread**: Next-gen smart home device.
- [ ] 87. **Zigbee Coordinator**: Managing a [[Zigbee]] mesh.
- [ ] 88. **ESP32-CAM Stream**: MJPEG over DMA.
- [ ] 89. **Edge ML**: Person detection with TensorFlow Lite.
- [ ] 90. **Keyword Spotting**: Custom on-device voice models.

---

## ⚫ Level 5: The Specialist (Expert)
*Focus: Industrial Systems, Production Hardware, and Full-Stack Integration.*
**Goal**: Build products that are ready for the factory or the market.

- [ ] 91. **Industrial IIoT Gateway**: PLC ↔ Cloud bridge.
- [ ] 92. **Redundant Failover**: Dual-ESP32 heartbeat system.
- [ ] 93. **SCADA-Lite**: Multiple nodes + Historian database.
- [ ] 94. **Custom PCB Design**: RF impedance matching & ESD protection.
- [ ] 95. **Ultra-Low Power**: Micro-amp regime deep sleep sensors.
- [ ] 96. **ULP Coprocessor**: RISC-V programming for sleep-monitoring.
- [ ] 97. **Power Controller**: Closed-loop bidirectional Buck-Boost.
- [ ] 98. **Grid-Tie Inverter**: PLL sync and anti-islanding theory.
- [ ] 99. **Autonomous Robotics**: micro-ROS agent over Wi-Fi.
- [ ] 100. **The Grand Unified Project**: Full industrial stack (PLC + ESP32 Nodes + RPi Master + Cloud Dashboard + TLS + OTA).

---
*Ready to begin? Start at #01 and document your progress in this vault!*
