<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a0000,35:7f1d1d,70:b91c1c,100:ef4444&height=170&section=header&text=Hasan%20Tuna%20Yayla&fontSize=42&fontColor=ffffff&fontAlignY=38&animation=twinkling&desc=Embedded%20%C2%B7%20Avionics%20%C2%B7%20Ground%20Control%20Software&descAlignY=62&descSize=18" alt="header banner">
</p>

<p align="center">
  <b>Open to internship & candidate engineer roles — embedded / avionics / ground control software</b>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&pause=1800&color=EF4444&center=true&vCenter=true&width=580&lines=Open+to+Internship+%26+Candidate+Engineer+Roles;Embedded+Systems+%26+Real-Time+Control;Computer+Engineering+%40+Konya+Technical+University;Heading+Toward+Defense+%26+Aerospace" alt="Typing SVG">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/tunishi1/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:hasantunayayla11@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### What I've been doing

- **Software Engineer @ Optistamp Engineering (Dec 2025 – Oct 2026)** — built PyQt6 material characterization software for FEA workflows: anisotropic yield surfaces, hardening models, forming limit curves
- Completed a summer internship at **ASELSAN** (Avionics & Guidance Systems), Jul–Aug 2026
- Final-year Computer Engineering @ Konya Technical University
- Interested in avionics, guidance systems and ground control software

---

### Featured projects

| Project | What it is | Stack |
|---|---|---|
| **[HIL Flight-Control Testbed](https://github.com/tunishi/hil-flight-testbed)** (graduation project, in progress) | Hardware-in-the-loop rig for testing flight-control software on a real MCU. FlightGear/JSBSim flies the aircraft; a Python bridge turns its state into realistic sensor data with error models and injected faults (GPS loss, IMU freeze, packet loss…); an autopilot in C (complementary filter + cascaded PID) closes the loop at 100 Hz on an STM32F411. The same C code runs in SIL on the PC, and YAML scenario campaigns grade both against pass/fail criteria. MAVLink telemetry to QGroundControl and a PyQt6 ground station. | `C` `STM32` `Python` `FlightGear` `MAVLink` `PyQt6` |
| **Laser Target-Tracking Turret** — [PC / camera](https://github.com/tunishi/esp32-lazer-takip-kamera) · [standalone ESP32](https://github.com/tunishi/esp32-lazer-takip) | Two-axis turret built two ways. **PC / camera:** the PC does all the deciding — OpenCV finds the target (HSV color or CSRT tracker), a PID / direct-mapping loop computes pan/tilt, and the microcontroller only drives the servos and laser over serial. **Standalone ESP32:** no camera, no PC — an HC-SR04 sweeps with the laser and a scan/lock state machine with hysteresis locks on when something comes inside a tunable range; tested on hardware. The ESP32 also serves a live WiFi radar dashboard, wrapped in a small Android app. | `Python` `OpenCV` `ESP32` `C++` `PlatformIO` `Android` |
| **Sirius UAV Ground Control Station** | Team project: desktop application handling the real-time data link between a combat UAV and the ground station — target lock-on, speed and altitude telemetry. I wrote the PyQt5 interface and co-developed the communication layer. Placed **11th in Turkey** at TEKNOFEST 2025. | `Python` `PyQt5` |
| **[MPU6050 Flight Control for FlightGear](https://github.com/tunishi/mpu_plane_control)** | Tilting an STM32 board flies an aircraft in FlightGear. The firmware fuses MPU6050 data with a complementary filter; a PC bridge reads the attitude either over USB serial or directly from the MCU's RAM through ST-Link/OpenOCD, and writes aileron/elevator/rudder into FlightGear over UDP. | `C++` `STM32` `Python` `OpenOCD` `FlightGear` |
| **Material Strength Analyzer** | Fits nonlinear hardening models (Hollomon, Ludwik, Voce, Swift) to experimental tensile data and derives engineering parameters. | `Python` `SciPy` `NumPy` `Matplotlib` |
| **FEA Material Characterization Suite** (Optistamp, closed source) | Desktop suite that produces material cards for FEA software: anisotropic yield surface models, hardening model fitting, forming limit curves, AutoForm-compatible export. | `Python` `PyQt6` |
| **Other work** | [Bluetooth UGV controller](https://github.com/tunishi/ugv-controller) (Flutter app; STM32F103 + L298N vehicle) · Arduino ultrasonic radar with a Flutter phone UI · Flask internship management system (SQL Server, three-role authorization) · Steam dataset analysis (descriptive analysis, visualization, gradient descent model) | `Dart` `Flutter` `STM32` `Arduino` `Flask` `SQL Server` |

---

### Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Qt](https://img.shields.io/badge/Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tunishi/tunishi/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tunishi/tunishi/output/github-contribution-grid-snake.svg">
    <img alt="Contribution snake animation" src="https://raw.githubusercontent.com/tunishi/tunishi/output/github-contribution-grid-snake.svg">
  </picture>
</p>
