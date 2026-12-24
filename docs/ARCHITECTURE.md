# System Architecture & Cloud Data Flow

This document details the dual-node ESP32 firmware architecture, Firebase Realtime Database schema, and execution flow implemented across [RFID INTERFACING.ino](../CODE/RFID%20INTERFACING/RFID%20INTERFACING.ino) and [SENSOR INTERFACING.ino](../CODE/SENSOR%20INTERFACING/SENSOR%20INTERFACING.ino).

---

## 1. Dual-Node System Topology

The prototype splits parcel identification and vehicle telemetry across two independent **ESP32 (`ESP-WROOM-32`)** microcontrollers, allowing the RFID scanner and the environmental/motion sensor suite to operate without SPI/I2C/UART bus contention.

```mermaid
flowchart LR
    subgraph Node1["Node 1: Parcel RFID Scanner"]
        RC522["MFRC522 13.56 MHz Reader<br/>(SPI: SS=GPIO5)"]
        ESP_RFID["ESP32 #1<br/>RFID INTERFACING.ino"]
        LUT["In-Memory UID Table<br/>(4 Registered Parcels)"]
        RC522 --> ESP_RFID
        ESP_RFID <--> LUT
    end

    subgraph Node2["Node 2: Vehicle Telemetry Unit"]
        DHT["DHT11<br/>(GPIO 4)"]
        MPU["MPU6050 IMU<br/>(I2C: +/-8g, 5 Hz LPF)"]
        MQ["MQ-135 Air Quality<br/>(Analog: GPIO 19)"]
        GPS["NEO-6M GPS<br/>(UART2: RX=16, TX=17 @ 9600)"]
        ESP_SENS["ESP32 #2<br/>SENSOR INTERFACING.ino"]
        DHT --> ESP_SENS
        MPU --> ESP_SENS
        MQ --> ESP_SENS
        GPS --> ESP_SENS
    end

    subgraph Cloud["Firebase Realtime Database"]
        RTDB_RFID["/RFID/*"]
        RTDB_SENS["/sensor/*"]
    end

    ESP_RFID -- "Wi-Fi + Anonymous Auth<br/>On New Tag Scan" --> RTDB_RFID
    ESP_SENS -- "Wi-Fi + Anonymous Auth<br/>Every >15 s" --> RTDB_SENS
    ESP_SENS -. "Raw NMEA Stream" .-> SerialMon["Serial Monitor (115200 baud)"]
```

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

Observed in the firmware write calls and confirmed in [Firebase Interface.png](../Project%20Photograph/Firebase%20Interface.png):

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
> - [Firebase Interface.png](../Project%20Photograph/Firebase%20Interface.png) also shows `sensor/rotation_x`, `sensor/rotation_y`, and `sensor/rotation_z` fields present in the database from an earlier test run; the committed `SENSOR INTERFACING.ino` calls `mpu.getEvent(&accel, &gyro, &temp)` but currently writes only `acceleration_x/y/z` to RTDB.
> - Raw NMEA data from the NEO-6M GPS is currently streamed to `Serial` (`115200` baud) rather than parsed into latitude/longitude RTDB keys.
