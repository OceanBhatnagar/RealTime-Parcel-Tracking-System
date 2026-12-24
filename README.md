<div align="center">

# IoT-Based Real-Time Parcel Tracking & Analytics System

**Smart India Hackathon 2024 Hardware Edition (Grand Finale) — Ministry of Posts, Government of India**

[![MCU](https://img.shields.io/badge/MCU-ESP32%20(ESP--WROOM--32)-00979D?style=for-the-badge&logo=espressif&logoColor=white)](#at-a-glance-specifications)
[![Cloud](https://img.shields.io/badge/Database-Firebase%20RTDB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](#firebase-realtime-database-schema)
[![Sensors](https://img.shields.io/badge/Sensors-RFID%20%7C%20GPS%20%7C%20MPU6050%20%7C%20DHT11%20%7C%20MQ135-1F6FEB?style=for-the-badge)](#hardware--pinout-summary)
[![License](https://img.shields.io/badge/License-MIT-2EA44F?style=for-the-badge)](LICENSE)

[Overview](#overview) • [Hardware Gallery](#hardware--prototype-gallery) • [Architecture](#system-architecture) • [Pinout](#hardware--pinout-summary) • [Setup](#build--flash-setup) • [Roadmap](#planned-enhancements)

</div>

---

## Overview

This repository contains the embedded firmware, circuit schematics, enclosure prototype photos, and Firebase Realtime Database integration for an **IoT-Based Analytics System for Mail Movement**, developed for the **Smart India Hackathon 2024 Hardware Edition Grand Finale** under the **Ministry of Posts, Government of India**.

The system instruments postal delivery boxes and vehicles using a **dual-ESP32 architecture** to combine parcel-level **RFID check-in/customer lookup** with continuous **environmental, air-quality, motion, and GPS monitoring**, streaming telemetry to **Firebase Realtime Database** for live oversight and delivery analytics.

---

## At-a-Glance Specifications

| Parameter | Specification |
| :--- | :--- |
| **Microcontrollers** | 2 × `ESP-WROOM-32` DevKit (Node 1: RFID, Node 2: Telemetry Sensors) |
| **Parcel Identification** | `MFRC522` (`13.56 MHz` SPI RFID Reader) with UID-to-Customer/Pincode lookup |
| **Location Tracking** | `NEO-6M` (`GY-GPS6MV2`) GPS receiver over `UART2` (`9600` baud) |
| **Motion & Stability** | `MPU6050` 6-axis IMU over `I2C` (`±8g` range, `5 Hz` low-pass filter) |
| **Climate & Air Quality** | `DHT11` Temperature & Humidity + `MQ-135` Air Quality / Smoke sensor |
| **Cloud Backend** | Firebase Realtime Database (`Firebase_ESP_Client`, Anonymous Auth, `>15 s` telemetry cadence) |
| **Mechanical Housing** | Custom 3D-printed enclosure with top-panel sensor/RFID cutouts and USB access |

---

## Hardware & Prototype Gallery

<div align="center">

| Bench Prototype & Dual-ESP32 Circuitry | Firebase Realtime Database Live Tree |
| :---: | :---: |
| <img src="Project%20Photograph/Circuitry.jpg" alt="Dual-ESP32 bench prototype circuitry inside 3D-printed enclosure" width="430"> | <img src="Project%20Photograph/Firebase%20Interface.png" alt="Firebase Realtime Database console showing RFID and sensor keys" width="430"> |
| **3D-Printed Enclosure (Top Cutouts)** | **3D-Printed Enclosure (Side USB Port)** |
| <img src="Project%20Photograph/3D%20Printed%20Enclosure1.jpg" alt="3D-printed enclosure top view with RFID, DHT11, and MQ-135 cutouts" width="430"> | <img src="Project%20Photograph/3D%20Printed%20Enclosure2.jpg" alt="3D-printed enclosure side view showing micro-USB port" width="430"> |

</div>

---

## System Architecture

The firmware separates parcel scanning and vehicle telemetry across two dedicated ESP32 boards so high-frequency RFID polling and multi-sensor sampling remain decoupled.

<p align="center">
  <img src="docs/images/architecture_roadmap.png" alt="System Architecture & Engineering Stack" width="100%" />
</p>


For a detailed sequence walkthrough and Firebase payload breakdown, see [docs/ARCHITECTURE.md](#reference-architecture).

---

## Schematics

| RFID Reader Node Schematic | Vehicle Sensor Suite Schematic |
| :---: | :---: |
| ![RFID Node Schematic](Schematics/RFID%20SCHEMATIC.png) | ![Sensor Node Schematic](Schematics/SENSOR%20SCHEMATIC.png) |

---

## Hardware & Pinout Summary

### Node 1 — RFID Scanner (`CODE/RFID INTERFACING/RFID INTERFACING.ino`)

| MFRC522 Pin | ESP32 Pin | Bus / Function |
| :--- | :--- | :--- |
| `VCC` / `GND` | `3V3` / `GND` | `3.3 V` Power & Ground |
| `NSS` (SDA) | `GPIO 5` | SPI Chip Select (`MFRC522DriverPinSimple ss_pin(5)`) |
| `SCK` / `MISO` / `MOSI` | `GPIO 18` / `GPIO 19` / `GPIO 23` | ESP32 Default VSPI Bus |
| `RST` | `GPIO 21` | Reset (per [RFID SCHEMATIC.png](Schematics/RFID%20SCHEMATIC.png)) |

### Node 2 — Telemetry Sensors (`CODE/SENSOR INTERFACING/SENSOR INTERFACING.ino`)

| Sensor / Module | ESP32 Pin(s) | Interface & Configuration |
| :--- | :--- | :--- |
| **DHT11** | `GPIO 4` | Single-wire digital (`DHTTYPE = DHT11`) |
| **MPU6050** | `GPIO 21` (`SDA`), `GPIO 22` (`SCL`) | I²C (`MPU6050_RANGE_8_G`, `MPU6050_BAND_5_HZ`) |
| **NEO-6M GPS** | `GPIO 16` (`RXD2`), `GPIO 17` (`TXD2`) | `HardwareSerial(2)` @ `9600` baud (`SERIAL_8N1`) |
| **MQ-135** | `GPIO 19` *(see hardware notes)* | `analogRead(19)` (comment notes Pin 15; see [docs/HARDWARE.md](#reference-hardware)) |

---

## Firebase Realtime Database Schema

```json
{
  "RFID": {
    "CustomerName": "Mohan Singh",
    "Pincode": "110001",
    "last_UID": "94:A5:89:3F"
  },
  "sensor": {
    "acceleration_x": 9.74919,
    "acceleration_y": -0.7039,
    "acceleration_z": 1.64242,
    "humidity": 32,
    "smoke": 0,
    "temperature": 29.8
  }
}
```

---

## Repository Structure

```text
RealTime-Parcel-Tracking-System/
├── CODE/
│   ├── RFID INTERFACING/
│   │   └── RFID INTERFACING.ino          # ESP32 Node 1: MFRC522 SPI reader + Firebase RTDB sync
│   └── SENSOR INTERFACING/
│       └── SENSOR INTERFACING.ino        # ESP32 Node 2: DHT11, MPU6050, MQ-135, NEO-6M + Firebase
├── Project Photograph/
│   ├── 3D Printed Enclosure1.jpg         # Top enclosure view with RFID, DHT11 & MQ-135 cutouts
│   ├── 3D Printed Enclosure2.jpg         # Side enclosure view with micro-USB access
│   ├── Circuitry.jpg                     # Bench wiring & dual-ESP32 assembly
│   └── Firebase Interface.png            # Live Firebase Realtime Database console view
├── Schematics/
│   ├── RFID SCHEMATIC.png                # Wiring schematic for ESP32 + RC522 + Li-Po cell
│   └── SENSOR SCHEMATIC.png              # Wiring schematic for ESP32 + DHT11 + MPU6050 + MQ135 + NEO-6M
├── docs/
│   ├── ARCHITECTURE.md                   # Firmware flow, RTDB schema & data pipeline
│   └── HARDWARE.md                       # BOM, full pinout tables & hardware notes
├── .gitignore                            # Arduino/ESP32 build, secret & OS ignores
├── LICENSE                               # MIT License (2026 Ocean Bhatnagar)
└── README.md
```

---

## Build & Flash Setup

### 1. Prerequisites (Arduino IDE)

1. Install **Arduino IDE** (v2.x recommended) and add the **ESP32 Board Package** via Boards Manager (`esp32` by Espressif Systems).
2. Install the required libraries via **Library Manager**:
   - `Firebase ESP Client` by Mobizt (provides `Firebase_ESP_Client.h`, `addons/TokenHelper.h`, `addons/RTDBHelper.h`)
   - `MFRC522v2` (`MFRC522v2.h`, `MFRC522DriverSPI.h`, `MFRC522DriverPinSimple.h`, `MFRC522Debug.h`) — *Node 1*
   - `DHT sensor library` by Adafruit (`DHT.h`) — *Node 2*
   - `Adafruit MPU6050` & `Adafruit Unified Sensor` — *Node 2*

### 2. Configure Credentials

Before flashing, replace the placeholder credentials in both `.ino` sketches with your own network and Firebase project settings (and keep secrets out of version control):

```cpp
#define WIFI_SSID     "<YOUR_WIFI_SSID>"
#define WIFI_PASSWORD "<YOUR_WIFI_PASSWORD>"
#define API_KEY       "<YOUR_FIREBASE_WEB_API_KEY>"
#define DATABASE_URL  "<YOUR_FIREBASE_RTDB_URL>"
```

Ensure **Anonymous Authentication** is enabled in your Firebase project under *Authentication → Sign-in method*.

### 3. Flash & Monitor

1. Select **ESP32 Dev Module** and the corresponding COM port.
2. Flash [CODE/RFID INTERFACING/RFID INTERFACING.ino](CODE/RFID%20INTERFACING/RFID%20INTERFACING.ino) onto ESP32 #1.
3. Flash [CODE/SENSOR INTERFACING/SENSOR INTERFACING.ino](CODE/SENSOR%20INTERFACING/SENSOR%20INTERFACING.ino) onto ESP32 #2.
4. Open **Serial Monitor** at `115200` baud to verify Wi-Fi connection, Firebase anonymous sign-up, RFID scans, and sensor/GPS output.

---

## Engineering Highlights & Planned Enhancements

### Highlights
- **Decoupled Dual-MCU Design:** Isolates time-sensitive SPI RFID card reads from blocking sensor/UART polling loops.
- **Shock & Stability Monitoring:** Configures the MPU6050 at `±8g` with a `5 Hz` hardware low-pass filter to capture vehicle vibration and parcel impact events cleanly.
- **Field-Ready Packaging:** Custom 3D-printed enclosure exposes the RFID antenna, climate/gas sensors, and USB interface while protecting internal wiring.

### Planned Enhancements
- [ ] **NMEA GPS Parsing & Cloud Sync:** Integrate `TinyGPS++` to parse `NEO-6M` latitude, longitude, and speed into `sensor/gps_lat` and `sensor/gps_lon` in Firebase RTDB.
- [ ] **Gyroscope RTDB Logging:** Publish `gyro.gyro.x/y/z` (`rotation_x/y/z`) alongside accelerometer readings in `SENSOR INTERFACING.ino`.
- [ ] **ADC1 Pin Reassignment for MQ-135:** Move the MQ-135 analog read from `GPIO 19` to an ADC1 pin (`GPIO 32–39`) for conflict-free sampling while Wi-Fi is active.
- [ ] **Dynamic Parcel Registry:** Replace the hardcoded `rfidDatabase[]` lookup array with cloud-fetched parcel records from Firebase.

---

<div align="center">

Built by **Ocean Bhatnagar** • Smart India Hackathon 2024 Hardware Edition Grand Finale  
Licensed under the [MIT License](LICENSE)

</div>


<a id="reference-architecture"></a>
<details>
<summary>Engineering reference — Architecture</summary>

# System Architecture & Cloud Data Flow

This document details the dual-node ESP32 firmware architecture, Firebase Realtime Database schema, and execution flow implemented across [RFID INTERFACING.ino](CODE/RFID%20INTERFACING/RFID%20INTERFACING.ino) and [SENSOR INTERFACING.ino](CODE/SENSOR%20INTERFACING/SENSOR%20INTERFACING.ino).

---

## 1. Dual-Node System Topology

The prototype splits parcel identification and vehicle telemetry across two independent **ESP32 (`ESP-WROOM-32`)** microcontrollers, allowing the RFID scanner and the environmental/motion sensor suite to operate without SPI/I2C/UART bus contention.


- MFRC522 13.56 MHz Reader<br/>(SPI: SS=GPIO5) → ESP32 #1<br/>RFID INTERFACING.ino
- ESP32 #1<br/>RFID INTERFACING.ino <→ In-Memory UID Table<br/>(4 Registered Parcels)
- DHT11<br/>(GPIO 4) → ESP32 #2<br/>SENSOR INTERFACING.ino
- MPU6050 IMU<br/>(I2C: +/-8g, 5 Hz LPF) → ESP32 #2<br/>SENSOR INTERFACING.ino
- MQ-135 Air Quality<br/>(Analog: GPIO 19) → ESP32 #2<br/>SENSOR INTERFACING.ino
- NEO-6M GPS<br/>(UART2: RX=16, TX=17 @ 9600) → ESP32 #2<br/>SENSOR INTERFACING.ino
- ESP32 #1<br/>RFID INTERFACING.ino -- "Wi-Fi + Anonymous Auth<br/>On New Tag Scan" → /RFID/*
- ESP32 #2<br/>SENSOR INTERFACING.ino -- "Wi-Fi + Anonymous Auth<br/>Every >15 s" → /sensor/*



---

## 2. Firmware Execution Flow

### Node 1: RFID Parcel Scanner (`RFID INTERFACING.ino`)

1. **Initialization (`setup`)**:
   - Starts USB Serial at `115200` baud.
   - Connects to Wi-Fi (`WiFi.begin`) polling every `300 ms` until `WL_CONNECTED`.
   - Configures `Firebase_ESP_Client` with `API_KEY`, `DATABASE_URL`, and `tokenStatusCallback`, then performs anonymous sign-up via `Firebase.signUp(&config, &auth, "", "")` and enables `Firebase.reconnectWiFi(true)`.
   - Initializes the MFRC522 reader (`mfrc522.PCD_Init()`) and prints the reader firmware version (`MFRC522Debug::PCD_DumpVersionToSerial`).
2. **Polling Loop (`loop`)**:
   - Checks `mfrc522.PICC_IsNewCardPresent()`; clears `cardScanned` when no card is in the field.
   - When a new card is detected and `!cardScanned`, reads its UID bytes, formats them as uppercase colon-separated hex (`XX:XX:XX:XX`), and searches `rfidDatabase[]` (`4` entries).
   - On a match, writes `RFID/last_UID`, `RFID/CustomerName`, and `RFID/Pincode` to Firebase RTDB, then calls `mfrc522.PICC_HaltA()`.
   - Waits `2000 ms` between iterations.

### Node 2: Sensor & Telemetry Node (`SENSOR INTERFACING.ino`)

1. **Initialization (`setup`)**:
   - Starts USB Serial (`115200` baud) and `HardwareSerial gpsSerial(2)` (`9600` baud, `SERIAL_8N1`, `RXD2=16`, `TXD2=17`).
   - Initializes `DHT11` (`dht.begin()`) and `MPU6050` (`mpu.begin()`); halts in `while (1)` if the IMU is not detected.
   - Configures IMU sensitivity and filtering: `MPU6050_RANGE_8_G` and `MPU6050_BAND_5_HZ`.
   - Connects to Wi-Fi and initializes Firebase RTDB with anonymous authentication (`Firebase.signUp(&config, &auth, "", "")`) and `Firebase.reconnectWiFi(true)`.
2. **Sampling & Upload Loop (`loop`)**:
   - Reads `mpu.getEvent(&accel, &gyro, &temp)` and prints `X`, `Y`, `Z` acceleration (`m/s²`).
   - Reads raw air-quality ADC value via `analogRead(19)`.
   - Reads `dht.readHumidity()` and `dht.readTemperature()`; returns early from `loop()` if either value is `NaN`.
   - Drains available bytes from `gpsSerial` and forwards raw NMEA sentences to `Serial`.
   - Every `> 15000 ms` (or immediately on first ready pass when `sendDataPrevMillis == 0`), pushes telemetry to Firebase RTDB under `/sensor/`.

---

## 3. Firebase Realtime Database Schema

Observed in the firmware write calls and confirmed in [Firebase Interface.png](Project%20Photograph/Firebase%20Interface.png):

| RTDB Path | Data Type | Source Node | Update Trigger | Description |
| :--- | :--- | :--- | :--- | :--- |
| `RFID/last_UID` | `string` | Node 1 (`RFID`) | On recognized tag scan | Uppercase colon-delimited UID (e.g., `94:A5:89:3F`) |
| `RFID/CustomerName` | `string` | Node 1 (`RFID`) | On recognized tag scan | Recipient name matched from `rfidDatabase[]` |
| `RFID/Pincode` | `string` | Node 1 (`RFID`) | On recognized tag scan | Destination postal PIN code matched from `rfidDatabase[]` |
| `sensor/smoke` | `int` | Node 2 (`Sensor`) | Every `> 15 s` | Raw ADC reading from MQ-135 gas/smoke sensor |
| `sensor/temperature` | `float` | Node 2 (`Sensor`) | Every `> 15 s` | Ambient temperature in °C from DHT11 |
| `sensor/humidity` | `float` | Node 2 (`Sensor`) | Every `> 15 s` | Relative humidity in `%` from DHT11 |
| `sensor/acceleration_x` | `float` | Node 2 (`Sensor`) | Every `> 15 s` | X-axis acceleration from MPU6050 (`±8g` range) |
| `sensor/acceleration_y` | `float` | Node 2 (`Sensor`) | Every `> 15 s` | Y-axis acceleration from MPU6050 (`±8g` range) |
| `sensor/acceleration_z` | `float` | Node 2 (`Sensor`) | Every `> 15 s` | Z-axis acceleration from MPU6050 (`±8g` range) |

> **Note from Live Screenshot & Firmware Inspection:**
> - [Firebase Interface.png](Project%20Photograph/Firebase%20Interface.png) also shows `sensor/rotation_x`, `sensor/rotation_y`, and `sensor/rotation_z` fields present in the database from an earlier test run; the committed `SENSOR INTERFACING.ino` calls `mpu.getEvent(&accel, &gyro, &temp)` but currently writes only `acceleration_x/y/z` to RTDB.
> - Raw NMEA data from the NEO-6M GPS is currently streamed to `Serial` (`115200` baud) rather than parsed into latitude/longitude RTDB keys.


</details>


<a id="reference-hardware"></a>
<details>
<summary>Engineering reference — Hardware</summary>

# Hardware & Pinout Reference

This document maps every module, GPIO connection, power source, and physical enclosure detail directly from the firmware sketches and schematic diagrams in [Schematics/](Schematics).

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

Derived from [RFID INTERFACING.ino](CODE/RFID%20INTERFACING/RFID%20INTERFACING.ino) and [RFID SCHEMATIC.png](Schematics/RFID%20SCHEMATIC.png):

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

Derived from [SENSOR INTERFACING.ino](CODE/SENSOR%20INTERFACING/SENSOR%20INTERFACING.ino) and [SENSOR SCHEMATIC.png](Schematics/SENSOR%20SCHEMATIC.png):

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
- **Battery Voltage Margin:** Both schematics feed `3.7 V` Li-Po cells into the ESP32 `V5` (`VIN`) pin through a slide switch. Since the onboard AMS1117-3.3 LDO has ~1.1 V dropout, USB `5 V` (as shown in [3D Printed Enclosure2.jpg](Project%20Photograph/3D%20Printed%20Enclosure2.jpg)) or a boost/TP4056 regulation stage is recommended for sustained Wi-Fi transmission.
- **Enclosure Integration:** The 3D-printed housing provides dedicated top-panel cutouts for the MFRC522 antenna, DHT11 grille, and MQ-135 sensor element, plus a side cutout for the micro-USB port.


</details>
