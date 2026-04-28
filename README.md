# ESP32 Remote Image Monitoring IoT System

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Hardware](https://img.shields.io/badge/Hardware-ESP32%20|%20OV7670-blue)
![Backend](https://img.shields.io/badge/Backend-Python%20Flask%20|%20MQTT-green)

## 📌 Project Overview
A complete end-to-end IoT system featuring an **Edge-Server-Client** architecture for remote image monitoring. This project was developed as part of "Đồ án 1" to demonstrate real-time data acquisition, cloud synchronization, and multi-node communication.

### 🚀 Key Components
- **Camera Node (Edge)**: ESP32 + OV7670 camera module for real-time image capture and transmission.
- **Web Server (Backend)**: Python Flask-based REST API with SQLite for metadata management and MQTT for device orchestration.
- **Display Node (Client)**: ESP32 + TFT Display for remote monitoring and system interaction.

## 📂 Repository Structure
- `/Camera_Node`: Firmware for the edge device (C++/Arduino).
- `/Web_Server_Node`: Backend logic, database schemas, and web dashboard.
- `/Display_Node`: Firmware for the monitoring client device.
- `/Docs`: Schematics, flowcharts, and technical documentation.

## 🛠 Setup & Installation
### 1. Web Server
- Ensure Python 3.x is installed.
- Install dependencies: `pip install -r Web_Server_Node/requirements.txt`
- Start server: `python Web_Server_Node/app.py`

### 2. Arduino/ESP32 Nodes
- Add ESP32 support to Arduino IDE Boards Manager.
- Open `.ino` files in `/Camera_Node` or `/Display_Node`.
- Configure Wi-Fi/MQTT credentials and upload to your devices.

---
© 2026 Pham Van Minh.
