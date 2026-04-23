# 🐝 BeeHiveMonitor

> **⚠️ Work in Progress** — actively under development. Many features may be incomplete, unstable, or missing.

A beehive monitoring system built on the **nRF52840DK** microcontroller running **Zephyr RTOS**. The project collects real-time environmental data from inside the hive — temperature, humidity, CO₂ levels, and vibrations — with the goal of enabling remote colony health monitoring.

---

## 📦 Project Structure

```
BeeHiveMonitor/
├── GatherData/        # Sensor data acquisition and processing
└── Skaner_I2C/        # I2C bus scanner (diagnostic utility)
```

---

## 🔧 Hardware

| Component | Description |
|-----------|-------------|
| **nRF52840DK** | Main platform (Nordic Semiconductor) |
| **AHT20** | Temperature & relative humidity (I2C) |
| **ADXL345** | 3-axis accelerometer, vibration detection (I2C) |
| **SCD30** | CO₂, temperature & humidity sensor (I2C) |

### I2C Pin Mapping (default)

| Signal | nRF52840DK Pin |
|--------|---------------|
| SDA | P0.26 |
| SCL | P0.27 |

> **Note:** The SCD30 requires external pull-up resistors (4.7 kΩ) on the SDA and SCL lines and needs clock stretching support enabled.

---

## 🛠️ Requirements

- [Zephyr RTOS](https://zephyrproject.org/) (west build)
- Nordic nRF Connect SDK
- `west` + CMake + ninja

---

## 🚀 Build & Flash

```bash
west build -b nrf52840dk/nrf52840 -- -DCONF_FILE=prj.conf
west flash
```

---

## 📡 Modules

### `GatherData`
The main module responsible for sensor initialization and periodic I2C data acquisition. Handles AHT20 (temperature/humidity), ADXL345 (acceleration/vibration), and SCD30 (CO₂).

### `Skaner_I2C`
A diagnostic utility that scans the I2C bus for connected devices. Useful for verifying sensor wiring and I2C addresses.

---

## 🗺️ Roadmap

- [x] I2C scanner
- [x] AHT20 readout (temperature, humidity)
- [x] ADXL345 readout (vibration)
- [ ] SCD30 readout (CO₂) — in progress
- [ ] Data logging
- [ ] Wireless communication (BLE)
- [ ] Data visualization

---

## 📄 License

Apache 2.0 — compatible with the Zephyr RTOS license.

---

*Developed as part of Electronics & Telecommunications studies at AGH University of Science and Technology, Kraków.*
