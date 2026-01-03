# 🏫 Smart Campus IoT Dashboard

## 🔹 Project Overview

**Smart Campus** is a real-time IoT-based monitoring system designed for educational institutions to monitor environmental and safety parameters across the campus.  
The system collects data from multiple sensors and displays it on a **responsive web dashboard**.  

It helps administrators, students, and staff to make **data-driven decisions** for safety, comfort, and energy efficiency.

---

## 🔹 Features

- **Real-time Monitoring**:
  - 🌡 Temperature (DHT11)
  - 💧 Humidity (DHT11)
  - 🔥 Gas levels (MQ sensors)
  - 🔊 Sound detection
  - 💡 Light intensity (LDR)
  - 📏 Distance / Motion (Ultrasonic sensor)

- **HTTP-based Communication**  
  Fetches sensor data via HTTP every second to ensure **latest values** on the dashboard.

- **Responsive Web Dashboard**  
  - Mobile-friendly and desktop-friendly
  - Clean card-based UI
  - Color-coded alerts for critical sensors (e.g., gas, noise, low light)

- **Extensible**  
  Easily add actuators (LEDs, fans, alarms) or new sensors.

- **Data Persistence & Alerts (Optional)**  
  - Threshold-based alerts for gas or sound
  - Can integrate with SMS/email notifications

---

## 🔹 Technology Stack

| Layer          | Technology                         |
|----------------|-----------------------------------|
| Sensors        | DHT11, Gas sensor, Sound sensor, LDR, Ultrasonic |
| Microcontroller| Arduino UNO / ESP32 / Raspberry Pi |
| Backend        | Node.js / Python Flask (HTTP Server) |
| Frontend       | HTML, CSS, JavaScript (Fetch API) |
| Communication  | HTTP GET / POST, Serial Bridge    |

---

## 🔹 How It Works

1. Sensors collect data (temperature, humidity, gas, sound, light, distance).  
2. Arduino or ESP32 sends sensor data over **Serial** to a bridge (Raspberry Pi / Node.js server).  
3. The bridge converts the data to **JSON** and exposes an **HTTP endpoint** (`/data`).  
4. The web dashboard fetches this endpoint every second and **updates sensor values dynamically**.  
5. Alerts or indicators show when thresholds are exceeded.

---

