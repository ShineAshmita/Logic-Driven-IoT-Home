# Logic-Driven-IoT-Home
An IoT home automation system utilizing digital logic pre-processing and VLSI blocks for power-efficient hardware control.
# IoT-Based Home Automation using Digital Logic & VLSI Blocks

## 📌 Project Overview
This project demonstrates a hybrid approach to Home Automation. Unlike traditional software-only solutions, this system utilizes **Digital Logic Circuits** and **VLSI-inspired blocks** for edge-level decision making, paired with an **ESP32** for IoT connectivity.

## 🛠 Features
- **Hardware Logic Layer:** Pre-processes sensor data using AND/OR gates and Multiplexers to reduce MCU overhead.
- **IoT Connectivity:** Remote control via Wi-Fi (MQTT) and Bluetooth Low Energy (BLE).
- **Power Optimized:** Utilizes external hardware interrupts and Deep Sleep modes to extend battery life.
- **Fail-Safe Design:** Basic automation (e.g., lights turning off when empty) works even if the Wi-Fi or MCU is disconnected.

## 🧱 System Architecture
1. **Sensors:** PIR (Motion), DHT11 (Temp), LDR (Light).
2. **Logic Block:** 74xx Series ICs (Logic Gates) & 74HC153 (MUX).
3. **Controller:** ESP32 (Microcontroller).
4. **Output:** Relay Module for AC Loads.

## ⚡ Power Optimization
- **Sleep Mode:** ESP32 Deep Sleep (woken by Hardware Logic).
- **Clock Gating:** Disabling unused logic blocks.

## 🚀 Getting Started
1. Flash the `/src` code to your ESP32.
2. Connect hardware as per the `/schematics`.
3. Configure your MQTT credentials in `config.h`.
