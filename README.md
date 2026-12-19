# Ahmed Samy

**Mechatronics Engineering Student (Level 300) · Mansoura National University, Egypt**  
Passionate about Embedded Systems, Robotics, IoT, RF Sensing, and Mechanical Design.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmed--samy-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/ahmed-samy-606036333)
[![GitHub](https://img.shields.io/badge/GitHub-ahmedsamy200525--ship--it-181717?style=flat-square&logo=github)](https://github.com/ahmedsamy200525-ship-it)
[![Email](https://img.shields.io/badge/Email-ahmedsamy200525%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ahmedsamy200525@gmail.com)

---

## Featured Projects

### 1. [FootPulse — Smart Kinetic Energy Harvester & IoT Monitor V1.0](https://github.com/ahmedsamy200525-ship-it/FootPulse-Smart-Kinetic-Energy-Harvester-IoT-Monitor-V1.0)
A mechatronics energy-harvesting prototype converting mechanical vibrations/footsteps into electrical energy through a magnetic gearbox with an underdamped dynamic response and real-time ESP32-based IoT monitoring.
- **Focus:** Bridging structural dynamics and sustainable self-powered IoT nodes.

### 2. [DTMF Home Automation & Scalable IoT Controller (V1.0 → V2.0)](https://github.com/ahmedsamy200525-ship-it/Arduino-DTMF-Home-Automation-V1.0)
- **V1.0 — [Arduino-DTMF-Home-Automation-V1.0](https://github.com/ahmedsamy200525-ship-it/Arduino-DTMF-Home-Automation-V1.0):** Secure, internet-free home automation using Arduino, DTMF decoding, GSM/SIM integration, authorized-access control, and manual button override.
- **V2.0 — [Scalable-IoT-Controller-V2.0](https://github.com/ahmedsamy200525-ship-it/Scalable-IoT-Controller-Upgrading-DTMF-Systems-to-ESP32-Based-Smart-Monitoring-V2.0):** Hybrid upgrade scaling the legacy GSM-DTMF setup into an ESP32 IoT controller with real-time LCD/buzzer feedback.

### 3. RuView Wi-Fi CSI (RF Transducer System)
Non-contact Wi-Fi Channel State Information (CSI) presence and motion sensing prototype developed for IoT, Sensors, and DSP coursework at Mansoura National University.
- **Hardware:** `2× ESP32-S3-N16R8` CSI receivers operating on fixed Channel 11 with TDM slot sharing (`--tdm-total 2`), plus a lab ground-truth camera pipeline (`YOLOv8n-Pose`).
- **Edge Architecture:** Rust-based RuView server running in Docker on a local Edge Gateway — UDP `:5005` for raw CSI streams (~30–60 fps), HTTP `:3000` for API/UI control, and WebSocket `:3001` for live dashboard telemetry.
- **Validation:** Achieved reliable presence and motion detection across two receivers (RSSI separability `AUC = 0.90` per frame, `0.97` per 100-frame window).

### 4. [ESP32-PS4-Controller-Configuration](https://github.com/ahmedsamy200525-ship-it/ESP32-PS4-Controller-Configuration)
Complete technical guide and source code for pairing a Sony PS4 DualShock 4 controller with an ESP32 over Bluetooth via MAC address configuration (`SixaxisPairTool`).
- **Context:** Built for the **Ball Collector Robot** (2nd Place — IEEE.MNU Competition, April 2026).
- **Engineering Highlights:** Verified with `arduino-esp32` v2.0.17 & `PS4_Controller_Host`, hardware brownout mitigation with a `470μF` electrolytic decoupling capacitor on the ESP32 power rail, non-blocking connection tracking, `nullptr` guards, and failsafe disconnect/timeout handling.
- **Related Repo:** [Soccer-Robot-PS4-Control-ESP32.](https://github.com/ahmedsamy200525-ship-it/Soccer-Robot-PS4-Control-ESP32.)

---

## Technical Skills

| Category | Tools & Technologies |
| :--- | :--- |
| **Embedded & IoT** | Arduino, ESP32 / ESP32-S3 / ESP8266, Bluetooth, Wi-Fi CSI, UDP / WebSocket / MQTT |
| **Electronics & PCB** | EasyEDA (primary), KiCad, Proteus, Schematic Design, Soldering & Hardware Debugging |
| **Mechanical & CAD** | SolidWorks, Mechanical Design, Power Transmission, Kinetic Energy Harvesting |
| **Software & Languages** | C++, Python, Git & GitHub, Docker (Edge Gateways) |

---

## More Public Repositories

- **[esp32-music-backend](https://github.com/ahmedsamy200525-ship-it/esp32-music-backend)** — C++ backend for ESP32 audio/music control.

---

## Roles & Leadership

- **Programming & Robotics Instructor** — Next Gen Academy
- **Vice Head of Logistics** — Microsoft Campus Club, Mansoura National University
- **Microsoft Student Ambassador**
- **Former Powertrain / Driveline Technician** — RAYO Formula Team
- **Former Logistics Member** — IEEE MNU & Enactus

---

## Connect

- **LinkedIn:** [linkedin.com/in/ahmed-samy-606036333](https://www.linkedin.com/in/ahmed-samy-606036333)
- **Email:** [ahmedsamy200525@gmail.com](mailto:ahmedsamy200525@gmail.com)
