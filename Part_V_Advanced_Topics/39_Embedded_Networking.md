# Chapter 39: Embedded Networking and IoT

---

## 39.1 Networking on Microcontrollers

### TCP/IP Stack Options for MCUs

| Stack | License | RAM | Features |
|-------|---------|-----|----------|
| **lwIP** | BSD | ~20 KB | Full TCP/IP, used by many RTOS |
| **Zephyr Net** | Apache 2.0 | ~30 KB | Integrated with Zephyr RTOS |
| **FreeRTOS+TCP** | MIT | ~15 KB | FreeRTOS native TCP/IP |
| **uIP** | BSD | ~2 KB | Minimal, single connection |
| **MQTT-SN** | EPL | ~5 KB | Lightweight pub/sub for sensors |

## 39.2 MQTT — The IoT Protocol

```
MQTT Architecture:
┌──────────┐     PUBLISH          ┌──────────────┐     SUBSCRIBE     ┌──────────┐
│ Sensor   │───────────────────→  │   MQTT       │ ──────────────→  │ Dashboard│
│ (Client) │  "sensors/temp"      │   Broker     │  "sensors/temp"  │ (Client) │
│          │  payload: "25.3"     │ (Mosquitto)  │                  │          │
└──────────┘                      └──────────────┘                  └──────────┘

Topics are hierarchical: home/living-room/temperature
Wildcards: home/+/temperature (single level), home/# (all below)
QoS levels: 0 (at most once), 1 (at least once), 2 (exactly once)
```

```c
// MQTT publish on ESP32 (Arduino framework, simplified)
#include <WiFi.h>
#include <PubSubClient.h>

WiFiClient espClient;
PubSubClient mqtt(espClient);

void setup() {
    WiFi.begin("MySSID", "MyPassword");
    while (WiFi.status() != WL_CONNECTED) delay(500);
    
    mqtt.setServer("broker.hivemq.com", 1883);
    mqtt.setCallback(on_message);
}

void loop() {
    if (!mqtt.connected()) {
        mqtt.connect("ESP32_Sensor_01");
        mqtt.subscribe("commands/#");
    }
    mqtt.loop();
    
    // Publish temperature every 10 seconds
    static unsigned long last = 0;
    if (millis() - last > 10000) {
        float temp = read_temperature();
        char payload[32];
        snprintf(payload, sizeof(payload), "{\"temp\":%.1f}", temp);
        mqtt.publish("sensors/living-room/temperature", payload);
        last = millis();
    }
}

void on_message(char *topic, byte *payload, unsigned int length) {
    // Handle incoming commands
    payload[length] = '\0';
    if (strcmp(topic, "commands/led") == 0) {
        if (strcmp((char *)payload, "on") == 0) digitalWrite(LED, HIGH);
        else digitalWrite(LED, LOW);
    }
}
```

## 39.3 CoAP — REST for Constrained Devices

```
CoAP vs HTTP:
HTTP:                              CoAP:
  TCP (connection-oriented)          UDP (connectionless)
  Text-based headers                 Binary, compact headers
  ~1KB minimum overhead             ~10 bytes overhead
  TLS for security                  DTLS for security
  Runs on: Linux, servers           Runs on: MCUs with 10KB RAM

CoAP methods mirror HTTP:
  GET    → Read sensor value
  PUT    → Update configuration
  POST   → Create resource
  DELETE → Remove resource
```

## 39.4 BLE (Bluetooth Low Energy)

```
BLE Architecture:
┌──────────────────────────────────────┐
│              GATT Profile            │
│  ┌──────────────────────────────┐    │
│  │  Service: Heart Rate (0x180D)│    │
│  │  ┌──────────────────────┐   │    │
│  │  │ Characteristic:      │   │    │
│  │  │ Heart Rate (0x2A37)  │   │    │
│  │  │ Properties: Notify   │   │    │
│  │  │ Value: 72 bpm        │   │    │
│  │  └──────────────────────┘   │    │
│  └──────────────────────────────┘    │
│  ┌──────────────────────────────┐    │
│  │  Service: Battery (0x180F)  │    │
│  │  ┌──────────────────────┐   │    │
│  │  │ Characteristic:      │   │    │
│  │  │ Battery Level (0x2A19)│   │    │
│  │  │ Properties: Read     │   │    │
│  │  │ Value: 85%           │   │    │
│  │  └──────────────────────┘   │    │
│  └──────────────────────────────┘    │
└──────────────────────────────────────┘
```

## 39.5 LoRa / LoRaWAN

Long-range, low-power wireless for IoT sensors:

```
Range: 2-15 km (rural), 1-5 km (urban)
Data rate: 0.3 - 50 kbps
Power: µW sleep, mW transmit
Battery life: 5-10 years on coin cell

Architecture:
                    LoRaWAN
Sensor ))))))) Gateway ──── Network Server ──── Application
  End             Concentrates    Routes and      Your
  Device          packets         manages         Backend
                  (8 channels)    devices
```

## 39.6 IoT Security Essentials

| Threat | Mitigation |
|--------|-----------|
| Data interception | TLS/DTLS encryption, MQTT over TLS |
| Device impersonation | X.509 certificates, pre-shared keys |
| Firmware tampering | Secure boot, code signing |
| Over-the-air update hijacking | Signed OTA updates |
| Physical access | Secure element (ATECC608), TrustZone |
| Default credentials | Unique per-device provisioning |

## 39.7 Exercises

1. Set up an MQTT broker (Mosquitto) and publish sensor data from a simulated device.
2. Compare MQTT, CoAP, and HTTP for sending 100 bytes of sensor data. Which uses the least bandwidth?
3. Design an IoT system for monitoring 50 temperature sensors across a factory. Choose protocols, gateways, and cloud backend.

---

**Next**: [Chapter 40: System Design →](./40_System_Design.md)
