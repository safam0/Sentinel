# SENTINEL

### Industrial Monitoring, Data Acquisition & Control Platform

\<p align="center">
&#x20; \<img src="Media/Images/sentinel-hero.jpg" width="95%" alt="Sentinel Industrial Monitoring Platform"/>
\</p>

\<p align="center">
&#x20; \<strong>Monitor · Connect · Analyze · Control\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/MCU-STM32H743-blue](https://img.shields.io/badge/MCU-STM32H743-blue)" alt="STM32H743"/>
&#x20; \<img src="[https://img.shields.io/badge/Hardware-Custom%20Designed-orange](https://img.shields.io/badge/Hardware-Custom%20Designed-orange)" alt="Custom Hardware"/>
&#x20; \<img src="[https://img.shields.io/badge/Development-Under%20Development-yellow](https://img.shields.io/badge/Development-Under%20Development-yellow)" alt="Under Development"/>
\</p>

---

## 01. SYSTEM OVERVIEW

Sentinel is a modular industrial monitoring and data acquisition platform designed to collect, process, visualize and manage data from distributed sensors and industrial equipment.

The system combines a high-performance central controller with custom-designed sensor nodes, providing a scalable architecture for environmental monitoring, industrial measurement, data logging and PLC integration.

\<p align="center">
&#x20; \<img src="Documentation/Architecture/system-architecture.png" width="95%" alt="Sentinel System Architecture"/>
\</p>

## 02. MODULAR SENSOR NETWORK

### Main Controller

The central unit acts as the processing and communication gateway of the Sentinel platform. It is responsible for collecting measurements from sensor nodes, managing system data, local visualization and communication with external industrial systems.

### Custom Sensor Nodes

Sentinel is designed around a distributed sensor architecture. Dedicated custom-designed electronic boards act as sensor nodes, interfacing with different measurement devices, acquiring their data and transmitting measurements to the central controller.

Each node can be developed for a specific application, sensor type or measurement requirement. This approach makes it possible to expand the system without redesigning the main controller.

\<p align="center">
&#x20; \<img src="Documentation/Architecture/sensor-node-architecture.png" width="90%" alt="Sentinel Custom Sensor Nodes"/>
\</p>

## 03. MAIN CONTROLLER HARDWARE

\<p align="center">
&#x20; \<img src="Hardware/Images/board-top.jpg" width="90%" alt="Sentinel Main Controller PCB"/>
\</p>

### Processing Unit

- **Microcontroller:** STM32H743IIT6
- **Architecture:** Arm Cortex-M7
- **Maximum CPU Frequency:** 480 MHz

### External Memory

- **SDRAM:** IS42S32400F-6BL
- **SDRAM Capacity:** 16 MB
- **SDRAM Interface:** 32-bit FMC
- **QSPI Flash:** W25Q128JVSIQ
- **QSPI Flash Capacity:** 128 Mbit (16 MB)

### Display & User Interface

- 7-inch RGB TFT display
- LTDC display interface
- Touch panel interface
- LCD power and backlight control

### Data Storage

- External SDRAM for runtime memory and graphical operations
- QSPI Flash for non-volatile storage
- MicroSD card interface for data logging

### PCB Design

\<p align="center">   \<img src="Hardware/Images/pcb-3d-top.png" width="85%" alt="Sentinel PCB 3D View"/> \</p>

\<p align="center">   \<img src="Hardware/Images/pcb-top.png" width="48%" alt="PCB Top View"/>   \<img src="Hardware/Images/pcb-bottom.png" width="48%" alt="PCB Bottom View"/> \</p>

## 04. SENSOR COMPATIBILITY

Sentinel is designed to accommodate a wide range of industrial and environmental measurement applications through its modular sensor-node architecture.

The intended sensor coverage includes temperature sensors such as PT100, PT1000, RTDs and thermocouples; humidity and environmental sensors; absolute and differential pressure sensors; flow meters and flow transmitters; liquid and material level sensors; gas detection sensors; vibration and acceleration sensors; proximity and position sensors; light intensity sensors; and electrical measurement devices for voltage and current.

The sensor-node architecture is also intended to support industrial signal types such as 4–20 mA and 0–10 V, along with digital sensor interfaces and communication-based measurement devices.

Additional sensor types can be accommodated through application-specific sensor nodes and suitable analog front-end and signal-conditioning circuits.

\<p align="center">
&#x20; \<img src="Media/Images/sensor-types.png" width="90%" alt="Industrial Sensor Categories"/>
\</p>

## 05. COMMUNICATION & CONNECTIVITY

The main controller incorporates multiple wired and wireless communication interfaces for connectivity with sensor nodes, industrial equipment and external systems.

\<p align="center">
&#x20; \<img src="Hardware/Images/communication-blocks.png" width="90%" alt="Sentinel Communication Interfaces"/>
\</p>

### Ethernet

- LAN8742AI-CZ Ethernet PHY
- RMII interface to STM32H743
- Ethernet network connectivity

### Isolated RS485

- ISO1410BDWR isolated transceiver
- Differential serial communication
- Intended for industrial networks and wired sensor-node connectivity

### LoRa

- RA-01SC-I wireless module
- SPI interface
- Designed for long-range communication with distributed sensor nodes

### ESP32-C6

- ESP32-C6-WROOM-1
- Wi-Fi connectivity
- Bluetooth Low Energy
- IEEE 802.15.4 wireless communication
- Zigbee support

### USB Type-C

- USB 2.0 Full-Speed interface
- USB device connectivity
- Development and service connectivity

### Display Interface

- RGB LCD interface
- LTDC synchronization signals
- I2C touch interface

## 06. INDUSTRIAL PLC INTEGRATION

### Modbus TCP over Ethernet

\<p align="center">
&#x20; \<img src="Documentation/Architecture/plc-integration.png" width="95%" alt="Sentinel PLC Integration Architecture"/>
\</p>

**Planned integration**

Sentinel is intended to communicate with industrial PLC systems through Modbus TCP over Ethernet.

The planned functionality includes exchanging measurement values, exposing sensor data through Modbus registers, monitoring PLC and device status, and transmitting predefined control requests.

This architecture is intended to connect distributed sensor measurements with industrial automation systems.

## 07. CENTRALIZED DATA MANAGEMENT

### Microsoft SQL Server

\<p align="center">
&#x20; \<img src="Documentation/Architecture/data-management.png" width="95%" alt="Sentinel Data Management Architecture"/>
\</p>

**Planned integration**

Sentinel is intended to support centralized measurement storage using Microsoft SQL Server.

Planned capabilities include automatic measurement uploads, timestamped records, historical data storage, centralized data management and access to measurement information from external applications.

The final network and database communication architecture is yet to be implemented.

## 08. WINDOWS MONITORING APPLICATION

**Development Status: Pending**

\<p align="center">
&#x20; \<img src="Media/Images/windows-application-preview\.png" width="95%" alt="Sentinel Windows Application Concept"/>
\</p>

A dedicated Windows desktop application is planned to provide a graphical interface for monitoring, configuring and managing Sentinel devices.

Planned features:

- Real-time sensor monitoring
- Live measurement charts
- Historical data visualization
- Sensor-node management
- Device configuration
- SQL Server integration
- Alarm and event monitoring
- Measurement reporting

## 09. AUTOMATION & EVENT-DRIVEN CONTROL

**Development Status: Pending**

\<p align="center">
&#x20; \<img src="Documentation/Architecture/automation-workflow\.png" width="95%" alt="Sentinel Automation Workflow"/>
\</p>

Sentinel is intended to support configurable monitoring rules and event-driven communication with industrial PLCs.

**Example: Temperature-Based Automation**

When a measured temperature exceeds a predefined threshold, Sentinel can generate an event and send a corresponding control request to the connected PLC through Modbus TCP.

The PLC can then execute a predefined operation, such as activating a cooling system or triggering an alarm.

Safety-critical control decisions will remain under the authority of the PLC.

## 10. MECHANICAL DESIGN

**Development Status: Pending — After Hardware Validation**

The mechanical enclosure will be designed after hardware validation and system testing.

The enclosure design will consider PCB mounting, display integration, external connectors, thermal management and industrial installation requirements.

## 11. DEVELOPMENT ROADMAP

| Development Area                | Status      |
| ------------------------------- | ----------- |
| Main Controller Hardware Design | Completed   |
| PCB Manufacturing               | Completed   |
| PCB Assembly                    | Completed   |
| SDRAM Integration               | In Progress |
| Display Integration             | In Progress |
| Main Controller Firmware        | In Progress |
| Custom Sensor Node Design       | Planned     |
| Sensor Node Firmware            | Planned     |
| Wireless Node Communication     | Planned     |
| Ethernet Firmware Integration   | Planned     |
| Modbus TCP / PLC Integration    | Planned     |
| SQL Server Integration          | Planned     |
| Windows Monitoring Application  | Pending     |
| Automation & Control Functions  | Pending     |
| Hardware Validation             | Pending     |
| Mechanical Enclosure Design     | Pending     |

---

\<p align="center">
&#x20; \<strong>SENTINEL\</strong>
&#x20; \<br/>
&#x20; Industrial Connectivity · Distributed Data Acquisition · Embedded Control
\</p>
