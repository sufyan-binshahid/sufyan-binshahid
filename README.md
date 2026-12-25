<p align="center">
  <img src="assets/profile_banner.svg" alt="Sufyan Bin Shahid - Electrical and Embedded Systems Engineer" width="100%" />
</p>

<p align="center">
  <a href="mailto:sufyanbinshahid@gmail.com">
    <img src="https://img.shields.io/badge/Email-sufyanbinshahid%40gmail.com-0f172a?style=flat-square&logo=gmail&logoColor=38bdf8" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/sufyanbin-shahid-79a405280">
    <img src="https://img.shields.io/badge/LinkedIn-Sufyan%20Bin%20Shahid-0f172a?style=flat-square&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" />
  </a>
</p>

---

Electrical Engineer based in Islamabad. I graduated in Electrical Engineering from PIEAS and spend my time working on embedded systems, low-power wireless telemetry, and signal processing.

Most of my work sits close to hardware: writing microcontroller and embedded Linux code (ESP32, STM32, Jetson Orin NX), bringing up LTE-M/NB-IoT and LoRa links, debugging serial protocols, and building Python or MATLAB scripts to inspect sensor and waveform data.

---

### What I Build

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Wireless &amp; Cellular IoT</h4>
      Off-grid sensor nodes using LTE-Cat-M/NB-IoT (SIM7000G) and sub-GHz LoRa (SX1262), paired with MQTT brokers, multi-path fallback logic, and low-power sleep duty cycles.
    </td>
    <td width="50%" valign="top">
      <h4>Embedded Linux &amp; Firmware</h4>
      Real-time C/C++ and Python software on ESP32, bare-metal STM32, and NVIDIA Jetson Orin NX, including PySide6 interfaces, Ethernet/WebSocket telemetry, and CRC-16/XMODEM serial links.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>RF &amp; Signal Processing</h4>
      MATLAB DFT/FFT spectral analysis, frequency-domain filtering, distortion checks, 6-state Kalman tracking, and lightweight edge vision tests.
    </td>
    <td width="50%" valign="top">
      <h4>PCB &amp; Mechanical Prototyping</h4>
      Multi-layer schematic capture and PCB layout in Altium Designer, enclosure assemblies in SolidWorks, and hands-on bench verification.
    </td>
  </tr>
</table>

---

### Selected Hardware &amp; Wireless Prototypes

#### 1. Solar-Powered Cellular IoT Smart Trap Prototype
`ESP32` · `SIM7000G (LTE-M / NB-IoT)` · `VL6180X ToF` · `MQTT` · `Node-RED` · `InfluxDB` · `Grafana` · `Flutter`

Off-grid solar monitoring prototype built for my B.Sc. Electrical Engineering final-year project at PIEAS and tested through bench trials and short-term outdoor tests at NARC Islamabad. It counts insect activity with a VL6180X optical sensor, falls back from Wi-Fi to SIM7000G cellular data or a local captive portal when needed, logs telemetry to InfluxDB and Grafana, and includes ESP32-CAM vision tests.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/hanging_trap_solar.jpg" alt="Solar-powered cellular IoT smart trap with side solar panel" width="100%" /><br />
      <sub>Hanging smart trap prototype with side-mounted solar panel</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/smart_trap_1080p_live.gif" alt="Live telemetry demo on Flutter app and Grafana dashboard" width="100%" /><br />
      <sub>Live telemetry demo on Flutter app and Grafana dashboard</sub>
    </td>
  </tr>
</table>

#### 2. Two-Way LoRa AB02S &amp; GPS Telemetry Link
`Heltec CubeCell AB02S` · `SX1262 LoRa` · `ASR6502` · `Embedded C/C++` · `GNSS` · `MATLAB`

Point-to-point bidirectional sub-GHz LoRa packet link and GPS coordinate tracker built during my Summer 2024 Embedded Systems internship. Two CubeCell AB02S nodes exchange packets with OLED and UART checks, paired with a MATLAB serial trigger and 21 uA deep-sleep duty cycling.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/lora_ab02s_demo.gif" alt="Two-way LoRa AB02S and GPS bench demo" width="100%" /><br />
      <sub>Two-way LoRa packet exchange and GPS telemetry bench test</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/lora_rx_node_oled.jpg" alt="Heltec CubeCell AB02S receiver OLED" width="100%" /><br />
      <sub>CubeCell AB02S receiver node OLED packet readout</sub>
    </td>
  </tr>
</table>

#### 3. Coaxial Serial Link &amp; MATLAB Spectral Signal Analysis
`Arduino / ESP32` · `STM32 (UART / HC-05)` · `MATLAB FFT / IFFT` · `Digital Filtering`

Two-part hardware and signal processing project combining wired serial communication between Arduino and ESP boards over shielded coaxial cable, MATLAB FFT/IFFT filtering and reconstruction tests on audio signals, and bare-metal STM32 Bluetooth UART telemetry.

<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/coaxial_serial_bench.jpg" alt="Arduino and ESP coaxial serial communication bench" width="100%" /><br />
      <sub>Coaxial cable serial communication bench setup</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/comm_fft_demo.gif" alt="MATLAB FFT spectral filtering demo" width="100%" /><br />
      <sub>Coaxial link and MATLAB FFT/IFFT spectral analysis</sub>
    </td>
  </tr>
</table>

---

### Technical Toolkit

**Languages**  
![C](https://img.shields.io/badge/C-0f172a?style=flat-square&logo=c&logoColor=38bdf8)
![C++](https://img.shields.io/badge/C%2B%2B-0f172a?style=flat-square&logo=cplusplus&logoColor=38bdf8)
![Python](https://img.shields.io/badge/Python-0f172a?style=flat-square&logo=python&logoColor=38bdf8)
![MATLAB](https://img.shields.io/badge/MATLAB-0f172a?style=flat-square&logo=mathworks&logoColor=f59e0b)
![Dart](https://img.shields.io/badge/Dart%20%2F%20Flutter-0f172a?style=flat-square&logo=flutter&logoColor=38bdf8)

**Embedded &amp; RF Hardware**  
![ESP32](https://img.shields.io/badge/ESP32-111827?style=flat-square&logo=espressif&logoColor=14b8a6)
![STM32](https://img.shields.io/badge/STM32-111827?style=flat-square&logo=stmicroelectronics&logoColor=14b8a6)
![NVIDIA Jetson](https://img.shields.io/badge/NVIDIA%20Jetson-111827?style=flat-square&logo=nvidia&logoColor=14b8a6)
![SIM7000G LTE-M](https://img.shields.io/badge/SIM7000G%20LTE--M%20%2F%20NB--IoT-111827?style=flat-square&logo=cellular&logoColor=14b8a6)
![SX1262 LoRa](https://img.shields.io/badge/SX1262%20LoRa-111827?style=flat-square&logo=lorawan&logoColor=14b8a6)

**Tools &amp; CAD**  
![Linux](https://img.shields.io/badge/Linux-1e293b?style=flat-square&logo=linux&logoColor=e2e8f0)
![Altium Designer](https://img.shields.io/badge/Altium%20Designer-1e293b?style=flat-square&logo=altiumdesigner&logoColor=f59e0b)
![SolidWorks](https://img.shields.io/badge/SolidWorks-1e293b?style=flat-square&logo=dassaultsystemes&logoColor=e2e8f0)
![PlatformIO](https://img.shields.io/badge/PlatformIO-1e293b?style=flat-square&logo=platformio&logoColor=f59e0b)
![Qt / PySide6](https://img.shields.io/badge/Qt%20%2F%20PySide6-1e293b?style=flat-square&logo=qt&logoColor=14b8a6)
![Grafana](https://img.shields.io/badge/Grafana-1e293b?style=flat-square&logo=grafana&logoColor=f59e0b)
![InfluxDB](https://img.shields.io/badge/InfluxDB-1e293b?style=flat-square&logo=influxdb&logoColor=38bdf8)
![MQTT](https://img.shields.io/badge/MQTT-1e293b?style=flat-square&logo=eclipsemosquitto&logoColor=38bdf8)
![Git](https://img.shields.io/badge/Git-1e293b?style=flat-square&logo=git&logoColor=f59e0b)

---

### Experience &amp; Education

- Electrical Engineer (Jul 2025 - Present): Multi-layer PCB design in Altium Designer, real-time sensor integration on NVIDIA Jetson Orin NX (PySide6, Ethernet MJPEG/WebSocket telemetry, CRC-16/XMODEM serial links, and 6-state Kalman tracking).
- Embedded Systems Intern (Summer 2024): Two-way LoRa (AB02S) packet telemetry and GPS coordinate tracking.
- Lab Assistant, PIEAS (2023 - 2025): Undergraduate circuit analysis and analog filter design labs (Multisim, Proteus).
- B.Sc. Electrical Engineering, PIEAS, Islamabad (2021 - 2025).

---

The firmware and hardware design files for these projects are kept in private repositories. If you need access to the code or want to discuss any technical details, please email me at [sufyanbinshahid@gmail.com](mailto:sufyanbinshahid@gmail.com).
