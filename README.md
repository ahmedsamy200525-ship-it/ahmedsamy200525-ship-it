# Ahmed Samy

**Mechatronics Engineering Student (Level 300) · Mansoura National University, Egypt**  
Building **Embedded Systems, IoT Hardware, Robotics & Kinetic Energy Prototypes** from schematic to firmware.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ahmed--samy-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-samy-606036333)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ahmedsamy200525@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedsamy200525-ship-it)

> **At a Glance:** Embedded/IoT Builder (`ESP32` / `Arduino` / `C++` / `Python`) · **2nd Place** IEEE.MNU Competition (2026) · Vice Head of Logistics, Microsoft Campus Club - MansNU · Programming & Robotics Instructor · **Available for Remote / Freelance**

---

## Featured Projects

### 1. [FootPulse — Smart Kinetic Energy Harvester & IoT Monitor V1.0](https://github.com/ahmedsamy200525-ship-it/FootPulse-Smart-Kinetic-Energy-Harvester-IoT-Monitor-V1.0)
`C++` `ESP32` `Mechatronics` `Energy Harvesting` `IoT`

Converts mechanical vibrations and footsteps into electrical energy using a **magnetic gearbox** with an underdamped dynamic response, paired with **ESP32-based real-time IoT monitoring**.
- Bridges structural dynamics and sustainable self-powered IoT nodes.

### 2. [DTMF Home Automation & Scalable IoT Controller (V1.0 → V2.0)](https://github.com/ahmedsamy200525-ship-it/Scalable-IoT-Controller-Upgrading-DTMF-Systems-to-ESP32-Based-Smart-Monitoring-V2.0)
`C++` `Arduino` `ESP32` `GSM/SIM` `DTMF` `Smart Home`

Iterative hardware-software progression from an offline GSM-DTMF controller to a modern ESP32 IoT node:
- **V1.0 — [Arduino-DTMF-Home-Automation-V1.0](https://github.com/ahmedsamy200525-ship-it/Arduino-DTMF-Home-Automation-V1.0):** Internet-free remote appliance control via mobile calls, authorized-access security, GSM/SIM integration, and manual button override.
- **V2.0 — [Scalable-IoT-Controller-V2.0](https://github.com/ahmedsamy200525-ship-it/Scalable-IoT-Controller-Upgrading-DTMF-Systems-to-ESP32-Based-Smart-Monitoring-V2.0):** Hybrid upgrade scaling the legacy architecture to ESP32 with real-time LCD and buzzer status feedback.

### 3. RuView Wi-Fi CSI — RF Transducer System *(University R&D Prototype)*
`ESP32-S3` `Wi-Fi CSI` `Docker` `Rust Gateway` `UDP / WebSocket`

Non-contact human presence and motion sensing prototype for IoT, Sensors, and DSP coursework at Mansoura National University.
- **Hardware & Protocol:** `2× ESP32-S3-N16R8` receivers on Channel 11 with TDM slot sharing (`--tdm-total 2`), validated against a lab camera ground-truth pipeline (`YOLOv8n-Pose`).
- **Edge Stack:** Dockerized Rust server streaming raw CSI over UDP `:5005` (~30–60 fps), HTTP `:3000` API/UI, and WebSocket `:3001` live telemetry.
- **Measured Result:** Reliable two-node presence/motion detection (`AUC = 0.90` per frame, `0.97` per 100-frame window).

### 4. [ESP32-PS4-Controller-Configuration](https://github.com/ahmedsamy200525-ship-it/ESP32-PS4-Controller-Configuration)
`C++` `ESP32` `Bluetooth` `Robotics` `Failsafe`

Technical pairing guide and production-hardened firmware for connecting a DualShock 4 controller to an ESP32 (`SixaxisPairTool`).
- **Award:** Built for the **Ball Collector Robot** — **2nd Place**, IEEE.MNU Competition (April 2026).
- **Engineering Rigor:** Verified on `arduino-esp32` v2.0.17 & `PS4_Controller_Host`, `470μF` power-rail decoupling against brownouts, `nullptr` guards, non-blocking `millis()` telemetry, and `500 ms` disconnect failsafe (`stopOutputs()`).
- **Related Firmware:** [Soccer-Robot-PS4-Control-ESP32.](https://github.com/ahmedsamy200525-ship-it/Soccer-Robot-PS4-Control-ESP32.)

---

## Technical Stack

| Domain | Tools & Technologies |
| :--- | :--- |
| **Embedded & IoT** | ESP32 / ESP32-S3 / ESP8266, Arduino, Bluetooth, Wi-Fi CSI, GSM/DTMF, UDP / WebSocket / MQTT |
| **Electronics & PCB** | EasyEDA (primary), KiCad, Proteus, Schematic Capture, Soldering & Hardware Debugging |
| **Mechanical & CAD** | SolidWorks, Mechanical Design, Power Transmission, Kinetic Energy Harvesting |
| **Software & Workflow** | C++, Python, Git & GitHub, Docker (Edge Gateways) |

---

## More Public Repositories

- **[esp32-music-backend](https://github.com/ahmedsamy200525-ship-it/esp32-music-backend)** — C++ backend for ESP32 audio/music control.

---

## Experience & Leadership

- **Vice Head of Logistics — Microsoft Campus Club - MansNU** *(Aug 2026 – Present · Part-time)*  
  Leading logistics operations for club events, workshops, and technical sessions; coordinating venues, equipment, timelines, and cross-committee execution.
- **Programming & Robotics Instructor — Next Gen Academy** *(Jun 2026 – Present · Full-time · Hybrid · Mansoura, Egypt)*  
  Teaching programming, electronics, and hands-on robotics fundamentals to children and youth through practical projects (`ScratchJr`, `Scratch`, `HTML/CSS/JS`, `Python`, and `Arduino`).
- **Hardware Member — MansNU Robotics Team** *(Sep 2026 – Present · Part-time)*  
  Designing custom schematics and PCB layouts (`EasyEDA`, `KiCad`, `Proteus`); wiring, soldering, and integrating `Arduino`/`ESP32` microcontrollers, sensors, actuators, and power systems; hands-on circuit prototyping and hardware debugging.
- **Logistics Team Member — IEEE MNU SB** *(Nov 2025 – Present)*  
  Managing event planning, venue setup, resource procurement, and cross-committee coordination (`PR`, `HR`, `Technical`) for technical seminars and workshops.
- **Logistics Team Member — Enactus Mansoura National University** *(Oct 2024 – Present)*  
  Supporting project operations through field-visit logistics, prototype material sourcing, and competition-season execution.

---

## Contact & Remote Availability

Open to **remote / freelance projects and collaborations** in:
- **PCB Design & Schematic Capture** (`EasyEDA`, `KiCad`, `Proteus`)
- **Embedded Firmware Development** (`Arduino`, `ESP32` / `ESP32-S3`, `C++`)
- **IoT & Robotics Prototyping** (sensors, actuators, wireless control, and hardware debugging)

- **LinkedIn:** [linkedin.com/in/ahmed-samy-606036333](https://www.linkedin.com/in/ahmed-samy-606036333)
- **Email:** [ahmedsamy200525@gmail.com](mailto:ahmedsamy200525@gmail.com)
