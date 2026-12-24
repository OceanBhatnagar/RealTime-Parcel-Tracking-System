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

```mermaid
flowchart TB
    subgraph Node1["Node 1: Parcel RFID Unit (RFID INTERFACING.ino)"]
        RC522["MFRC522 RFID Reader<br/>(SPI: SS=GPIO5)"] --> ESP1["ESP32 #1<br/>UID Lookup Table"]
    end

    subgraph Node2["Node 2: Vehicle Sensor Unit (SENSOR INTERFACING.ino)"]
        DHT["DHT11<br/>(GPIO 4)"] --> ESP2["ESP32 #2"]
        MPU["MPU6050 IMU<br/>(I2C: SDA=21, SCL=22)"] --> ESP2
        MQ["MQ-135 Gas/Smoke<br/>(analogRead Pin 19)"] --> ESP2
        GPS["NEO-6M GPS<br/>(UART2: RX=16, TX=17)"] --> ESP2
    end

    ESP1 -- "Wi-Fi + Firebase Auth<br/>On Card Scan" --> RTDB[("Firebase Realtime Database")]
    ESP2 -- "Wi-Fi + Firebase Auth<br/>Every > 15 s" --> RTDB
    ESP2 -. "Raw NMEA @ 115200" .-> USB["USB Serial Monitor"]
```

For a detailed sequence walkthrough and Firebase payload breakdown, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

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
| **MQ-135** | `GPIO 19` *(see hardware notes)* | `analogRead(19)` (comment notes Pin 15; see [docs/HARDWARE.md](docs/HARDWARE.md)) |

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
