---
title: "BLE"
aliases:
  - "Bluetooth Low Energy"
tags:
  - protocol
  - wireless
  - ble
created: 2026-04-17
---

# BLE (Bluetooth Low Energy)

Low-power short-range with GAP (link layer) and GATT (data layer).

**GAP States:**

The advertiser broadcasts CON (connectable undirected) packets periodically (20–10240 ms interval). An initiator or scanner receives these packets and may initiate a connection request. Upon successful connection handshake, the two devices transition to Connected State, establishing a link with negotiated connection parameters.

**Connection Parameters:**

Connection interval: $T_{conn} \in [7.5, 4000] \text{ ms}$

Effective data rate: $f_{data} = \frac{\text{payload bytes}}{T_{conn}(1 + N_{latency})}$

**GATT Hierarchy:**

A Service (identified by 16-bit or 128-bit UUID) contains one or more Characteristics. Each Characteristic has a value, properties (read, write, notify, indicate), and optional descriptors including the Client Characteristic Configuration Descriptor (CCCD) for enabling notifications or indications.

**MTU Negotiation:**

Default: 23 bytes (3 ATT header + 20 payload)

Max ATT PDU: 255 bytes

$$MTU_{effective} = \min(MTU_{client}, MTU_{server})$$

Payload: $MTU_{effective} - 3$ bytes

**Power Consumption:**

$$E = P_{tx} \times t_{tx} + P_{rx} \times t_{rx} + P_{idle} \times t_{idle}$$

Example (1s interval):
- Tx: 10 µs × 1 mW = 10 nJ
- Rx: 1 ms × 8 mW = 8 µJ
- Idle: 999 ms × 20 µW = 20 µJ
- **Average: ~28 µW**

**Frequency Hopping:**

37 data channels, 3 advertising channels (2402, 2426, 2480 MHz)

Hop period: 625 µs

**PHY Modes:**
- **1M**: 1 Mbps, 2 µs/symbol
- **2M**: 2 Mbps, 1 µs/symbol
- **Coded (125/500 kbps)**: Extended range

**Advertising Packet Structure (31 bytes max):**

Each BLE advertising packet contains: Preamble (1 byte) | Access Code (4 bytes) | PDU Header (2 bytes) | Payload (0–31 bytes). The payload is structured as AD (Advertising Data) structures: [Length (1 byte)] [Type (1 byte)] [Data (variable)]. Common AD Types include: 0x01 = Flags; 0x02/0x03 = Incomplete/Complete 16-bit Service UUIDs; 0x06/0x07 = Incomplete/Complete 128-bit Service UUIDs; 0x08/0x09 = Shortened/Complete Local Name; 0x0A = TX Power; 0xFF = Manufacturer Specific Data.

Example beacon (iBeacon): 02 01 06 (Flags: LE General Discoverable, BR/EDR not supported) | 03 03 AA FE (UUID 0xFEAA Eddystone) | 1A FF 4C 00 02 15 (Manufacturer Apple iBeacon: 128-bit UUID + Major + Minor + RSSI).

**Connection Parameter Negotiation Formula:**

Target latency and power trade-off:

$$\text{Latency} = $N_{peripheral\_latency} \times T_{connection\_interval}$$

Power consumption:
$$P_{avg} = f_{connect} \times (P_{tx} \times t_{tx} + P_{rx} \times t_{rx}) + P_{idle} \times (1 - f_{connect})$$

Where:
- $f_{connect} = \frac{1}{T_{connection\_interval}}$
- Typical: 50 ms interval, 500 µA TX, 5000 µA RX

Example: 50 ms interval, 8 mA RX for 1 ms:
$$P_{avg} = \frac{1}{0.05} \times (1 \text{ mA} \times 100 \text{ µs} + 8 \text{ mA} \times 1 \text{ ms}) + 10 \text{ µA} \times (1 - 0.02)$$
$$P_{avg} \approx 160 \text{ µA average}$$

**ArduinoCore Example - ESP32 BLE Server with Custom Service:**

```cpp
#include <BLEDevice.h>
#include <BLEServer.h>
#include <BLEUtils.h>
#include <BLE2902.h>

// BLE UUIDs
#define SERVICE_UUID        "180A"  // Device Information Service
#define CHAR_UUID_TEMP      "2A6E"  // Temperature characteristic
#define CHAR_UUID_HUMIDITY  "2A6F"  // Humidity characteristic
#define CHAR_UUID_WRITE     "00000001-0000-1000-8000-00805f9b34fb"  // Custom write

BLEServer* pServer = NULL;
BLECharacteristic* pCharTemp = NULL;
BLECharacteristic* pCharHumidity = NULL;
BLECharacteristic* pCharWrite = NULL;
bool deviceConnected = false;
bool oldDeviceConnected = false;

class MyServerCallbacks: public BLEServerCallbacks {
    void onConnect(BLEServer* pServer) {
      deviceConnected = true;
      Serial.println("[BLE] Device connected");
      
      // Adjust connection parameters for fast communication
      esp_ble_conn_update_params_t conn_params = {};
      memcpy(conn_params.bda, pServer->getRemoteDeviceAddress(), 6);
      conn_params.min_int = 0x06;      // 7.5 ms (minimum)
      conn_params.max_int = 0x06;      // 7.5 ms (for low latency)
      conn_params.latency = 0;
      conn_params.timeout = 400;       // 4000 ms supervision timeout
      esp_ble_gap_update_conn_params(&conn_params);
    };
    
    void onDisconnect(BLEServer* pServer) {
      deviceConnected = false;
      Serial.println("[BLE] Device disconnected");
    }
};

class MyCharCallbacks: public BLECharacteristicCallbacks {
    void onWrite(BLECharacteristic *pCharacteristic) {
      std::string rxValue = pCharacteristic->getValue();
      
      if (rxValue.length() > 0) {
        Serial.print("[BLE Write] Received: ");
        for (int i = 0; i < rxValue.length(); i++) {
          Serial.print((char)rxValue[i]);
        }
        Serial.println();
        
        // Echo back
        pCharWrite->setValue(rxValue);
      }
    }
    
    void onRead(BLECharacteristic *pCharacteristic) {
      Serial.println("[BLE Read] Characteristic read");
    }
};

void setup() {
  Serial.begin(115200);
  delay(1000);
  Serial.println("BLE Server Starting...");
  
  // Initialize BLE device
  BLEDevice::init("ESP32_BLE_Server");
  
  // Create BLE Server
  pServer = BLEDevice::createServer();
  pServer->setCallbacks(new MyServerCallbacks());
  
  // Create BLE Service
  BLEService *pService = pServer->createService(SERVICE_UUID);
  
  // Create Temperature Characteristic (Read + Notify)
  pCharTemp = pService->createCharacteristic(
    CHAR_UUID_TEMP,
    BLECharacteristic::PROPERTY_READ | 
    BLECharacteristic::PROPERTY_NOTIFY |
    BLECharacteristic::PROPERTY_INDICATE
  );
  
  // Add Client Characteristic Configuration Descriptor for notifications
  pCharTemp->addDescriptor(new BLE2902());
  pCharTemp->setCallbacks(new MyCharCallbacks());
  
  // Create Humidity Characteristic (Read only)
  pCharHumidity = pService->createCharacteristic(
    CHAR_UUID_HUMIDITY,
    BLECharacteristic::PROPERTY_READ
  );
  
  // Create Write Characteristic (Write + Read)
  pCharWrite = pService->createCharacteristic(
    CHAR_UUID_WRITE,
    BLECharacteristic::PROPERTY_READ |
    BLECharacteristic::PROPERTY_WRITE
  );
  pCharWrite->setCallbacks(new MyCharCallbacks());
  pCharWrite->setValue("Initial Value");
  
  // Start service
  pService->start();
  
  // Setup advertising
  BLEAdvertising *pAdvertising = BLEDevice::getAdvertising();
  
  // Add service UUID to advertisement
  pAdvertising->addServiceUUID(SERVICE_UUID);
  pAdvertising->setMinPreferred(0x00);  // Set value to 0x00 to not advertise this parameter
  
  // Advertising flags
  pAdvertising->setFlags(
    ESP_BLE_ADV_FLAG_GEN_DISC |         // General Discoverable Mode
    ESP_BLE_ADV_FLAG_BREDR_NOT_SPT      // BR/EDR Not Supported
  );
  
  pAdvertising->start();
  
  Serial.println("BLE Server advertising started");
  Serial.println("Device Name: ESP32_BLE_Server");
}

void loop() {
  // Simulate temperature sensor reading (in real scenario, read from sensor)
  static unsigned long lastUpdate = 0;
  static float temperature = 20.0;
  static float humidity = 50.0;
  
  if (millis() - lastUpdate > 1000) {  // Update every 1 second
    lastUpdate = millis();
    
    // Simulate temperature change
    temperature += (random(-10, 10) / 100.0);  // ±0.1°C variation
    humidity += (random(-5, 5) / 100.0);
    
    // Update characteristics (notify if connected)
    if (deviceConnected) {
      // Convert float to bytes for BLE transmission
      uint8_t tempBytes[4];
      memcpy(tempBytes, &temperature, sizeof(float));
      pCharTemp->setValue(tempBytes, 4);
      
      // Notify clients
      pCharTemp->notify();
      
      uint8_t humidityBytes[4];
      memcpy(humidityBytes, &humidity, sizeof(float));
      pCharHumidity->setValue(humidityBytes, 4);
      
      Serial.print("Temp: ");
      Serial.print(temperature);
      Serial.print("°C, Humidity: ");
      Serial.print(humidity);
      Serial.println("%");
    }
  }
  
  // Handle connection state changes
  if (!deviceConnected && oldDeviceConnected) {
    delay(500);  // Give device time to clean up
    pServer->startAdvertising();  // Restart advertising
    Serial.println("Restarting advertising...");
    oldDeviceConnected = deviceConnected;
  }
  
  if (deviceConnected && !oldDeviceConnected) {
    oldDeviceConnected = deviceConnected;
  }
  
  delay(10);
}

// Helper function to get current MTU size
void printMTUSize() {
  uint16_t mtu = BLEDevice::getMTU();
  Serial.print("Current MTU: ");
  Serial.println(mtu);
}

// Helper to update connection parameters
void updateConnectionParams(uint16_t minInt, uint16_t maxInt) {
  // Note: Connection parameter update is initiated by client typically
  // Server can suggest via L2CAP
  Serial.print("Requesting conn params: min=");
  Serial.print(minInt);
  Serial.print(", max=");
  Serial.println(maxInt);
}
```

---
## See Also
- [[Communication Protocols MOC]]
- [[ESP-NOW]]
