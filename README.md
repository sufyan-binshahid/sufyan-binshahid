<p align="center">
  <img src="assets/profile_banner.svg" alt="Sufyan Bin Shahid - Embedded Systems and Wireless Engineer" width="100%" />
</p>

<p align="center">
  <a href="mailto:sufyanbinshahid@gmail.com">
    <img src="https://img.shields.io/badge/Email-sufyanbinshahid%40gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=38bdf8" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/sufyanbin-shahid-79a405280">
    <img src="https://img.shields.io/badge/LinkedIn-Sufyan%20Bin%20Shahid-0f172a?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iIzM4YmRmOCI%2BPHBhdGggZD0iTTE5IDNhMiAyIDAgMCAxIDIgMnYxNGEyIDIgMCAwIDEtMiAySDVhMiAyIDAgMCAxLTItMlY1YTIgMiAwIDAgMSAyLTJoMTRtLS41IDE1LjV2LTUuM2EzLjI2IDMuMjYgMCAwIDAtMy4yNi0zLjI2Yy0uODUgMC0xLjg0LjUyLTIuMjggMS4zdi0xLjExaC0yLjc5djguMzdoMi43OXYtNC45M2MwLS43Ny42Mi0xLjQgMS4zOS0xLjRhMS40IDEuNCAwIDAgMSAxLjQgMS40djQuOTNoMi43NU02Ljg4IDguNTZhMS42OCAxLjY4IDAgMCAwIDEuNjgtMS42OGMwLS45My0uNzUtMS42OS0xLjY4LTEuNjlhMS42OSAxLjY5IDAgMCAwLTEuNjkgMS42OWMwIC45My43NiAxLjY4IDEuNjkgMS42OG0xLjM5IDkuOTR2LTguMzdINS41djguMzdoMi43N3oiLz48L3N2Zz4%3D" alt="LinkedIn" />
  </a>
</p>

---

Embedded Systems Engineer based in Islamabad with a B.Sc. in Electrical Engineering from PIEAS. My day-to-day focus is embedded software and firmware: microcontroller code (ESP32, STM32, CubeCell), Embedded Linux systems on Jetson Orin NX (C/C++, Python, PySide6), low-power wireless links (LTE-M, NB-IoT, LoRa), and serial or network protocols (UART, SPI, CRC-16/XMODEM, NMEA-0183, MQTT, WebSockets).

When a project needs custom hardware, I also handle board bring-up, Altium PCB layout, and SolidWorks enclosures alongside the firmware.

---

### What I Focus On

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Embedded Linux &amp; MCU Firmware</h4>
      C/C++ and Python software on Jetson Orin NX, ESP32, and STM32, real-time threads, serial drivers, and PySide6 operator interfaces.
    </td>
    <td width="50%" valign="top">
      <h4>Wireless Links &amp; Protocols</h4>
      LTE-M, NB-IoT, Sub-GHz LoRa packet telemetry, MQTT, WebSockets, CRC-16/XMODEM framing, and NMEA-0183 parsing.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Signal Processing &amp; State Estimation</h4>
      Kalman tracking filters, MATLAB FFT/IFFT spectral filtering, sensor fusion, and lightweight edge vision tests.
    </td>
    <td width="50%" valign="top">
      <h4>Hardware Bring-Up &amp; Prototyping</h4>
      Board bring-up, sensor interfacing, and supporting Altium PCB layout or SolidWorks enclosures when a prototype needs custom hardware.
    </td>
  </tr>
</table>

---

### Selected Embedded &amp; Wireless Projects

#### 1. Solar-Powered Cellular IoT Smart Trap Prototype
`ESP32 Firmware` · `MQTT & Fallback Logic` · `SIM7000G (LTE-M / NB-IoT)` · `InfluxDB` · `Grafana` · `Flutter`

Embedded firmware and telemetry pipeline built for my B.Sc. Electrical Engineering final-year project at PIEAS. The ESP32 firmware reads VL6180X optical counts, stores network settings in a 360-byte EEPROM block, and falls back across Wi-Fi, SIM7000G cellular data, and a local captive AP before publishing MQTT payloads to Node-RED, InfluxDB, Grafana, and a Flutter app. Short-term outdoor tests were run at NARC Islamabad inside a custom solar-powered 3D-printed enclosure, alongside separate ESP32-CAM TFLite Micro frame tests.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/hanging_trap_solar.jpg" alt="Solar-powered cellular IoT smart trap with side solar panel" width="100%" /><br />
      <sub>Supporting testbed enclosure with side-mounted solar panel</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/smart_trap_1080p_live.gif" alt="Live telemetry demo on Flutter app and Grafana dashboard" width="100%" /><br />
      <sub>Live telemetry pipeline on Flutter app and Grafana dashboard</sub>
    </td>
  </tr>
</table>

#### 2. Two-Way LoRa AB02S &amp; GPS Telemetry Link
`Embedded C/C++` · `SX1262 LoRa` · `ASR6502` · `Onboard GNSS / NMEA` · `MATLAB GUI`

Point-to-point bidirectional LoRa firmware and GPS telemetry protocol built during my Summer 2024 Embedded Systems internship. The MCU firmware handles packet framing, ACK verification, onboard GNSS NMEA coordinate parsing, and 21 uA deep-sleep duty cycling across two CubeCell AB02S nodes, paired with a MATLAB serial GUI trigger for repeatable bench runs.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lora_ab02s_demo.gif" alt="Two-way LoRa AB02S and GPS bench demo" width="100%" /><br />
      <sub>Bidirectional LoRa packet exchange and GPS telemetry bench test</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lora_rx_node_oled.jpg" alt="Heltec CubeCell AB02S receiver OLED" width="100%" /><br />
      <sub>CubeCell AB02S receiver OLED packet and RSSI readout</sub>
    </td>
  </tr>
</table>

#### 3. Coaxial Serial Link &amp; MATLAB Spectral Signal Analysis
`Arduino / ESP32` · `STM32 Bare-Metal UART` · `MATLAB FFT / IFFT` · `Digital Filtering`

Communications and DSP software project combining asynchronous UART framing over shielded coaxial cable between Arduino and ESP boards, MATLAB DFT/FFT and IFFT filtering scripts for magnitude/phase inspection and reconstruction checks, and bare-metal STM32 HC-05 Bluetooth UART telemetry tests.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/coaxial_serial_bench.jpg" alt="Arduino and ESP coaxial serial communication bench" width="100%" /><br />
      <sub>Coaxial cable serial communication bench setup</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/comm_fft_demo.gif" alt="MATLAB FFT spectral filtering demo" width="100%" /><br />
      <sub>Coaxial UART test and MATLAB FFT/IFFT spectral analysis</sub>
    </td>
  </tr>
</table>

---

### Technical Toolkit

**Embedded, Linux &amp; Software**  
![C](https://img.shields.io/badge/C-0f172a?style=flat-square&logo=c&logoColor=38bdf8)
![C++](https://img.shields.io/badge/C%2B%2B-0f172a?style=flat-square&logo=cplusplus&logoColor=38bdf8)
![Python](https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=38bdf8)
![MATLAB](https://img.shields.io/badge/MATLAB-0f172a?style=flat-square)
![Dart](https://img.shields.io/badge/Dart%20%2F%20Flutter-0f172a?style=flat-square&logo=flutter&logoColor=38bdf8)
![Linux](https://img.shields.io/badge/Linux-0f172a?style=flat-square&logo=linux&logoColor=e2e8f0)
![ESP32](https://img.shields.io/badge/ESP32-0f172a?style=flat-square&logo=espressif&logoColor=14b8a6)
![STM32](https://img.shields.io/badge/STM32-0f172a?style=flat-square&logo=stmicroelectronics&logoColor=14b8a6)
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA%20Jetson-0f172a?style=flat-square&logo=nvidia&logoColor=14b8a6)
![PlatformIO](https://img.shields.io/badge/PlatformIO-0f172a?style=flat-square&logo=platformio&logoColor=f59e0b)
![Qt / PySide6](https://img.shields.io/badge/Qt%20%2F%20PySide6-0f172a?style=flat-square&logo=qt&logoColor=14b8a6)
![Git](https://img.shields.io/badge/Git-0f172a?style=flat-square&logo=git&logoColor=f59e0b)

**Wireless &amp; Protocols**  
![SIM7000G LTE-M](https://img.shields.io/badge/SIM7000G%20LTE--M%20%2F%20NB--IoT-111827?style=flat-square)
![SX1262 LoRa](https://img.shields.io/badge/SX1262%20LoRa-111827?style=flat-square&logo=rss&logoColor=14b8a6)
![MQTT](https://img.shields.io/badge/MQTT-111827?style=flat-square&logo=eclipsemosquitto&logoColor=38bdf8)
![WebSockets](https://img.shields.io/badge/WebSockets%20%2F%20TCP-111827?style=flat-square&logo=socketdotio&logoColor=38bdf8)
![UART SPI I2C](https://img.shields.io/badge/UART%20%7C%20SPI%20%7C%20I2C-111827?style=flat-square&logo=arduino&logoColor=14b8a6)
![Grafana](https://img.shields.io/badge/Grafana-111827?style=flat-square&logo=grafana&logoColor=f59e0b)
![InfluxDB](https://img.shields.io/badge/InfluxDB-111827?style=flat-square&logo=influxdb&logoColor=38bdf8)

**Hardware &amp; CAD (Supporting)**  
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-1e293b?style=flat-square)
![SolidWorks](https://img.shields.io/badge/SolidWorks-1e293b?style=flat-square&logo=dassaultsystemes&logoColor=e2e8f0)

---

### Experience &amp; Education

- Embedded Systems Engineer (Jul 2025 - Present): Embedded Linux development on NVIDIA Jetson Orin NX (Python, C++, PySide6), real-time Ethernet video and 10 Hz WebSocket telemetry, CRC-16/XMODEM and NMEA-0183 serial links, and 6-state Kalman filter tracking, plus supporting Altium PCB bring-up.
- Embedded Systems Intern (Summer 2024): Two-way LoRa (AB02S) packet telemetry and GPS coordinate tracking firmware.
- Lab Assistant, PIEAS (2023 - 2025): Undergraduate circuit analysis and analog filter design labs (Multisim, Proteus).
- B.Sc. Electrical Engineering, PIEAS, Islamabad (2021 - 2025).

---

The firmware and source files for these projects are kept in private repositories. If you need access to the code or want to discuss any technical details, please email me at [sufyanbinshahid@gmail.com](mailto:sufyanbinshahid@gmail.com).
