# Hardware & Pinout Reference

This document maps every module, GPIO connection, power source, and physical enclosure detail directly from the firmware sketches and schematic diagrams in [Schematics/](../Schematics/).

---

## 1. Bill of Materials (BOM)

| Component | Model / Part | Node | Interface | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| Microcontroller (×2) | `ESP-WROOM-32` DevKit | Node 1 & Node 2 | Wi-Fi 802.11 b/g/n | Processing, sensor acquisition, Firebase HTTPS sync |
| RFID Reader | `MFRC522` (`RFID RC522`) | Node 1 | SPI (`13.56 MHz`) | Scans parcel RFID tags/cards |
| Temp & Humidity Sensor | `DHT11` | Node 2 | Single-wire digital | Monitors parcel compartment climate |
| 6-Axis IMU | `MPU6050` | Node 2 | I²C | Tracks vehicle acceleration (`±8g`, `5 Hz` LPF) & orientation |
| Air Quality / Gas Sensor | `MQ-135` (Flying-fish breakout) | Node 2 | Analog (`ADC`) | Detects smoke / air-quality anomalies |
| GPS Receiver | `NEO-6M` (`GY-GPS6MV2`) + Patch Antenna | Node 2 | UART2 (`9600` baud) | Streams NMEA positioning sentences |
| Power (Node 1) | `3.7 V 1100 mAh` Li-Po (`E603450 7B20`) + Slide Switch | Node 1 | `V5` / `GND` | Portable battery power |
| Power (Node 2) | `3.7 V 110 mAh` Li-Po (`6SP 061225`) + Slide Switch | Node 2 | `V5` / `GND` | Compact battery power |
| Enclosure | Custom 3D-printed ABS/PLA housing | Both | Surface cutouts | Houses PCB/breadboard, USB port, RFID, DHT11, MQ-135 |

---

## 2. Node 1 Pinout — RFID Reader (`ESP32` + `MFRC522`)

Derived from [RFID INTERFACING.ino](../CODE/RFID%20INTERFACING/RFID%20INTERFACING.ino) and [RFID SCHEMATIC.png](../Schematics/RFID%20SCHEMATIC.png):

| MFRC522 Pin | ESP32 Pin | Signal / Bus | Notes |
| :--- | :--- | :--- | :--- |
| `VCC` | `3V3` | `3.3 V` Power | Regulated 3.3 V rail from ESP32 |
| `GND` | `GND` | Ground | Common ground |
| `NSS` (SDA) | `GPIO 5` (`G5`) | SPI CS | Explicitly configured via `MFRC522DriverPinSimple ss_pin(5)` |
| `SCK` | `GPIO 18` (`G18`) | SPI Clock | Default ESP32 VSPI SCK |
| `MISO` | `GPIO 19` (`G19`) | SPI MISO | Default ESP32 VSPI MISO |
| `MOSI` | `GPIO 23` (`G23`) | SPI MOSI | Default ESP32 VSPI MOSI |
| `RST` | `GPIO 21` (`G21`) | Reset | Wired per `RFID SCHEMATIC.png` |
| `IRQ` | Unconnected | Interrupt | Polling mode used in firmware |

---

## 3. Node 2 Pinout — Telemetry Sensors (`ESP32` + Sensor Suite)

Derived from [SENSOR INTERFACING.ino](../CODE/SENSOR%20INTERFACING/SENSOR%20INTERFACING.ino) and [SENSOR SCHEMATIC.png](../Schematics/SENSOR%20SCHEMATIC.png):

| Module | Module Pin | ESP32 Pin | Protocol / Signal | Firmware Configuration |
| :--- | :--- | :--- | :--- | :--- |
| **DHT11** | `VCC` | `3V3` | Power | `3.3 V` |
| **DHT11** | `DATA` | `GPIO 4` (`G4`) | Digital | `#define DHTPIN 4`, `#define DHTTYPE DHT11` |
| **DHT11** | `GND` | `GND` | Ground | Common ground |
| **MPU6050** | `VCC` | `3V3` | Power | `3.3 V` |
| **MPU6050** | `GND` | `GND` | Ground | Common ground |
| **MPU6050** | `SCL` | `GPIO 22` (`G22`) | I²C Clock | Default ESP32 `Wire` SCL |
| **MPU6050** | `SDA` | `GPIO 21` (`G21`) | I²C Data | Default ESP32 `Wire` SDA |
| **NEO-6M GPS** | `VCC` | `3V3` | Power | `3.3 V` |
| **NEO-6M GPS** | `GND` | `GND` | Ground | Common ground |
| **NEO-6M GPS** | `TX` / `RX` | `GPIO 16` (`RXD2`) / `GPIO 17` (`TXD2`) | UART2 (`9600` baud) | `gpsSerial.begin(9600, SERIAL_8N1, 16, 17)` |
| **MQ-135** | `VCC` | `3V3` | Power | `3.3 V` |
| **MQ-135** | `GND` | `GND` | Ground | Common ground |
| **MQ-135** | `A0` (Analog Out) | `GPIO 19` *(code)* | Analog Read | `analogRead(19)` *(see hardware note below)* |

---

## 4. Hardware & Firmware Notes

- **MQ-135 Analog Pin & Wi-Fi ADC Note:** In `SENSOR INTERFACING.ino` (lines 95–96), the comment states `Analog Pin 15` while the code calls `analogRead(19)`. On ESP32, `GPIO 19` is digital-only (not routed to ADC1 or ADC2), and `GPIO 15` belongs to ADC2 (which conflicts with active Wi-Fi). For production revisions, route the MQ-135 analog output to an **ADC1** pin (`GPIO 32`–`GPIO 39`) so readings remain reliable while Wi-Fi is active.
- **Battery Voltage Margin:** Both schematics feed `3.7 V` Li-Po cells into the ESP32 `V5` (`VIN`) pin through a slide switch. Since the onboard AMS1117-3.3 LDO has ~1.1 V dropout, USB `5 V` (as shown in [3D Printed Enclosure2.jpg](../Project%20Photograph/3D%20Printed%20Enclosure2.jpg)) or a boost/TP4056 regulation stage is recommended for sustained Wi-Fi transmission.
- **Enclosure Integration:** The 3D-printed housing provides dedicated top-panel cutouts for the MFRC522 antenna, DHT11 grille, and MQ-135 sensor element, plus a side cutout for the micro-USB port.
