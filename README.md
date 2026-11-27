
# 🏠 ESP32 Smart Home Automation & IoT Control Board

*Designing an ESP32-based smart home automation and IoT control board featuring four-channel relay switching, USB-C programming, sensor interfaces, power management, and a custom PCB designed using KiCad.*

---

## 📌 Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [System Architecture](#system-architecture)
- [Tools & Technologies](#tools--technologies)
- [Hardware Components](#hardware-components)
- [Project Structure](#project-structure)
- [Circuit Design](#circuit-design)
- [PCB Design Using KiCad](#pcb-design-using-kicad)
- [Project Gallery](#project-gallery)
- [Working Principle](#working-principle)
- [Expected Features](#expected-features)
- [Applications](#applications)
- [Project Status](#project-status)
- [Future Scope](#future-scope)
- [Author & Contact](#author--contact)

---

<a id="overview"></a>
## 📌 Overview

This project focuses on designing an **ESP32-Based Smart Home Automation and IoT Control Board** using the ESP32-WROOM-32E microcontroller.

The system integrates four-channel relay switching, USB-C power input, USB-to-UART programming, voltage regulation, sensor interfaces, and GPIO expansion into a single custom-designed PCB.

The board is designed to provide centralized control of electrical appliances while supporting environmental monitoring through temperature, humidity, light, and motion sensor interfaces.

The complete schematic and PCB layout are developed using **KiCad**, with component footprint assignment, PCB routing, 3D model integration, and design rule verification.

**Note:** The project is currently at the PCB design stage. Physical fabrication, hardware assembly, firmware integration, and functional testing are pending.

---

<a id="problem-statement"></a>
## 📌 Problem Statement

Traditional home automation systems often require multiple individual modules, separate relay boards, additional wiring, and external programming interfaces.

This project aims to address these challenges by developing an integrated ESP32-based control board that:

- Combines the microcontroller and relay driver circuits on a single PCB.
- Provides four independent relay-control channels.
- Integrates USB-C power and programming interfaces.
- Supports multiple environmental and motion sensor interfaces.
- Reduces external wiring through dedicated connectors.
- Provides GPIO expansion for future hardware integration.
- Creates a foundation for future IoT-based home automation.

---

<a id="project-objectives"></a>
## 🎯 Project Objectives

- Design an ESP32-based smart home automation controller.
- Develop four-channel relay driver circuits using NPN transistors.
- Implement USB-C-based power input and programming interfaces.
- Integrate CH340C USB-to-UART communication.
- Develop regulated 3.3V power supply circuitry.
- Interface DHT22, LDR, and external PIR sensors.
- Implement buzzer and LED-based status indication.
- Design the complete schematic and PCB layout using KiCad.
- Perform electrical and PCB design rule verification.
- Prepare the PCB design for future fabrication and testing.

---

<a id="system-architecture"></a>
## ⚙️ System Architecture

The proposed system consists of the following functional blocks:

1. **USB-C Power Input:** Provides the 5V input supply to the control board.
2. **Power Regulation:** AMS1117-3.3 regulator generates the 3.3V supply.
3. **Main Controller:** ESP32-WROOM-32E processes sensor inputs and generates control signals.
4. **USB Programming Interface:** CH340C provides USB-to-UART communication.
5. **Relay Driver:** Four NPN transistor-based driver channels control the 5V relay coils.
6. **Sensor Interface:** Supports DHT22, LDR, and external PIR sensor connections.
7. **Alert and Indication:** Buzzer, power LED, and status LED provide output indications.
8. **GPIO Expansion:** Dedicated connectors provide additional GPIO access.

---

<a id="tools--technologies"></a>
## 🛠️ Tools & Technologies

- KiCad – Schematic Capture and PCB Layout
- ESP32-WROOM-32E – Microcontroller
- CH340C – USB-to-UART Communication
- Arduino IDE – Planned ESP32 Firmware Development
- Embedded C / C++ – Planned Firmware Programming
- PCB Routing and Custom Footprint Assignment
- Electrical Rules Check (ERC)
- Design Rules Check (DRC)
- KiCad 3D Viewer – PCB Visualization
- Git and GitHub – Version Control and Documentation

---

<a id="hardware-components"></a>
## 🔩 Hardware Components

| Component | Purpose |
|---|---|
| ESP32-WROOM-32E | Main microcontroller |
| AMS1117-3.3 | 3.3V voltage regulation |
| CH340C | USB-to-UART converter |
| USB-C Connectors × 2 | Power input and programming |
| PR13-5V-450-1C × 4 | 5V SPDT relay switching |
| NPN Transistors | Relay and buzzer drivers |
| 1N4007 Diodes | Relay coil flyback protection |
| DHT22 / AM2302 | Temperature and humidity sensing |
| LDR | Light intensity detection |
| PIR Module | Motion detection interface |
| Buzzer | Audio alert |
| LEDs | Power and status indication |
| Resistors | Current limiting and pull-up circuits |
| Capacitors | Power supply filtering |
| Push Buttons × 2 | Reset and boot control |
| Screw Terminals × 4 | Relay output connections |
| GPIO Headers | External module connections |

---

<a id="project-structure"></a>
## 📁 Project Structure

```text
ESP32-Smart-Home-Automation-PCB/
│
├── .history/
│
├── Footprints/
│   └── Custom footprints and 3D models
│
├── Images/
│   └── Project images (if stored in this folder)
│
├── kicad file/
│   ├── ESP32 Smart Home Automation PCB.kicad_pro
│   ├── ESP32 Smart Home Automation PCB.kicad_sch
│   └── ESP32 Smart Home Automation PCB.kicad_pcb
│
├── block diagram.png
├── Schematic Diagram-1.png
├── PCB EDITOR-1.png
├── Top view.png
├── Bottom view.png
├── side view.png
│
├── README.md
└── .gitignore
```

---

<a id="circuit-design"></a>
## 🔌 Circuit Design

The complete schematic is divided into the following functional sections:

- USB-C Power Input
- 5V to 3.3V Power Regulation
- ESP32 Microcontroller Interface
- USB-C Programming Interface
- CH340C USB-to-UART Circuit
- Four-Channel Relay Driver Circuit
- DHT22 Temperature and Humidity Sensor
- LDR Light Sensor Interface
- External PIR Sensor Interface
- Buzzer Driver Circuit
- Power and Status LED Indicators
- GPIO Expansion Connectors
- Reset and Boot Control Circuit

---

<a id="pcb-design-using-kicad"></a>
## 🖥️ PCB Design Using KiCad

The PCB development process includes:

- Complete schematic capture.
- Component selection and footprint assignment.
- Custom 3D model integration.
- PCB board outline creation.
- Component placement and arrangement.
- Track routing and copper zone configuration.
- USB-C connector placement.
- Relay driver and power distribution routing.
- ESP32 antenna keep-out consideration.
- 3D PCB visualization.
- Electrical Rules Check (ERC).
- Design Rules Check (DRC).

**PCB Design Verification:**

The latest reported KiCad DRC results:

- DRC Violations: **0**
- Unconnected Pads: **0**
- Footprint Errors: **0**
- DRC Warnings: **0**

The PCB has passed the reported KiCad design rule checks. Physical manufacturing and hardware validation are still pending.

---

<a id="project-gallery"></a>
## 📸 Project Gallery

### 1. System Block Diagram

![System Block Diagram](block%20diagram.png)

### 2. Complete Circuit Schematic

![Circuit Schematic](Schematic%20Diagram-1.png)

### 3. PCB Layout

![PCB Layout](PCB%20EDITOR-1.png)

### 4. PCB 3D Top View

![PCB Top View](Top%20view.png)

### 5. PCB 3D Bottom View

![PCB Bottom View](Bottom%20view.png)

### 6. PCB Side View

![PCB Side View](side%20view.png)

---

<a id="working-principle"></a>
## ⚡ Working Principle

1. The USB-C power input supplies 5V to the PCB.
2. The AMS1117-3.3 regulator generates the required 3.3V supply.
3. The ESP32 acts as the central processing and control unit.
4. Sensor interfaces provide temperature, humidity, light, and motion inputs.
5. The ESP32 processes the inputs according to the programmed logic.
6. GPIO control signals activate the NPN transistor relay drivers.
7. The transistor drivers energize the corresponding 5V relay coils.
8. The relay contacts switch the connected external loads.
9. The buzzer and LEDs provide audio and visual status indications.

---

<a id="expected-features"></a>
## ✨ Expected Features

- Four-channel relay-based appliance control.
- ESP32-based centralized control.
- USB-C programming and debugging.
- Temperature and humidity monitoring.
- Light intensity detection.
- Motion detection interface.
- Buzzer-based alert indication.
- LED-based power and system status.
- External GPIO expansion.
- Future Wi-Fi-based IoT integration.

---

<a id="applications"></a>
## 🏡 Applications

- Residential lighting automation.
- Electrical appliance control.
- Smart building automation.
- Environmental monitoring.
- IoT-based home automation systems.
- Embedded systems development.
- ESP32-based automation projects.

---

<a id="project-status"></a>
## 📊 Project Status

**Current Stage: Schematic and PCB Design Completed**

| Development Stage | Status |
|---|---|
| Schematic Design | Completed |
| Component Selection | Completed |
| Footprint Assignment | Completed |
| PCB Placement | Completed |
| PCB Routing | Completed |
| 3D Visualization | Completed |
| DRC Verification | Passed – 0 violations |
| Gerber Generation | Pending |
| PCB Fabrication | Pending |
| Hardware Assembly | Pending |
| Firmware Development | Pending |
| Functional Testing | Pending |

---

<a id="future-scope"></a>
## 🔮 Future Scope

- Develop ESP32 firmware for automated appliance control.
- Integrate Wi-Fi-based remote switching.
- Develop a mobile application or web dashboard.
- Implement MQTT-based IoT communication.
- Integrate real-time sensor monitoring.
- Add energy monitoring functionality.
- Implement scheduling and automation routines.
- Perform PCB fabrication and hardware testing.
- Validate relay switching, power distribution, and thermal performance.
- Improve enclosure design and system protection.

---

<a id="author--contact"></a>
## 👨‍💻 Author & Contact

**Soumya Ranjan Dash**

Electronics & Communication Engineering

Embedded Systems | VLSI | PCB Design | IoT

📧 **Email:** [dashsoumyaranjan58@gmail.com](mailto:dashsoumyaranjan58@gmail.com)

🔗 **LinkedIn:** [Soumya Ranjan Dash](https://www.linkedin.com/in/soumya-ranjan-dash-70077a349/)

---

⭐ If you find this project interesting, feel free to explore the repository!

