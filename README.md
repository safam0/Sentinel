# SENTINEL

### Industrial Monitoring, Data Acquisition & Control Platform

\<p align="center">   \<img src="Media/Images/sentinel-hero.jpg" width="95%" alt="Sentinel Industrial Monitoring Platform"/> \</p>

\<p align="center">   \<strong>Monitor · Connect · Analyze · Control\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/MCU-STM32H743-blue](https://img.shields.io/badge/MCU-STM32H743-blue)"/>   \<img src="[https://img.shields.io/badge/Hardware-Custom%20Designed-orange](https://img.shields.io/badge/Hardware-Custom%20Designed-orange)"/>   \<img src="[https://img.shields.io/badge/Development-Under%20Development-yellow](https://img.shields.io/badge/Development-Under%20Development-yellow)"/> \</p>

---

## 01. SYSTEM OVERVIEW

Sentinel is a modular industrial monitoring and data acquisition platform designed to collect, process, visualize and manage data from a wide range of industrial and environmental sensors.

The platform consists of a central processing unit and a network of custom-designed sensor nodes. These nodes acquire measurement data and transmit it to the main unit through supported wired and wireless communication technologies.

Sentinel is designed to provide connectivity between field-level sensors, industrial PLCs, centralized databases and monitoring applications.

\<p align="center">   \<img src="Documentation/Architecture/system-architecture.png" width="95%" alt="Sentinel System Architecture"/> \</p>

## 02. SYSTEM ARCHITECTURE

### Main Controller

The central unit manages sensor data acquisition, communication, visualization, data processing and interaction with external industrial systems.

### Custom Sensor Nodes

Dedicated sensor interface boards are being developed as part of the Sentinel ecosystem.

Each node is designed to interface with different sensor types, acquire measurement data and transmit it to the central unit.

The modular node architecture allows different sensor configurations to be developed for specific industrial applications without redesigning the main controller.

\<p align="center">   \<img src="Documentation/Architecture/sensor-node-architecture.png" width="90%" alt="Custom Sensor Node Architecture"/> \</p>

### Centralized Data Processing

The main controller is intended to collect measurements from multiple nodes, organize the acquired data and make it available to local displays, industrial controllers and remote monitoring systems.

## 03. MAIN HARDWARE

\<p align="center">   \<img src="Hardware/Images/board-top.jpg" width="90%" alt="Sentinel Main Controller PCB"/> \</p>

### Processing & Memory

- **MCU:** STM32H743IIT6
- **Core:** Arm Cortex-M7
- **Maximum CPU Frequency:** 480 MHz
- **External SDRAM:** IS42S32400F-6BL (16 MB)
- **QSPI Flash:** W25Q128JVSIQ (128 Mbit)

### Display & User Interface

- 7-inch RGB TFT display
- LTDC display interface
- Touch panel interface
- LCD power and backlight control

### Storage

- External SDRAM for runtime memory
- QSPI Flash for non-volatile storage
- MicroSD card interface for data logging

## 04. SENSOR INTERFACES

Sentinel is designed to support a broad range of measurement applications through its custom sensor node architecture.

Supported sensor categories are intended to include temperature sensors such as RTD, PT100, PT1000 and thermocouples; humidity and environmental sensors; absolute and differential pressure sensors; flow meters and flow transmitters; liquid and material level sensors; gas detection sensors; vibration and acceleration sensors; proximity and position sensors; light intensity sensors; and industrial electrical measurement devices for voltage and current.

The platform is also intended to accommodate industrial signal types such as 4–20 mA and 0–10 V, as well as digital sensor interfaces and communication-based measurement devices.

Additional sensor types and application-specific interfaces can be supported through custom-designed sensor nodes and appropriate signal-conditioning circuits.

\<p align="center">   \<img src="Media/Images/sensor-types.png" width="90%" alt="Supported Sensor Categories"/> \</p>

## 05. COMMUNICATION & CONNECTIVITY

The main controller incorporates multiple communication interfaces for integration with sensor nodes, industrial equipment and external systems.

\<p align="center">   \<img src="Hardware/Images/communication-blocks.png" width="90%" alt="Communication Interfaces"/> \</p>

**Ethernet**

- LAN8742AI-CZ Ethernet PHY
- RMII interface to STM32H743
- Network connectivity for industrial communication and remote data exchange

**RS485**

- Galvanically isolated RS485 interface
- ISO1410BDWR transceiver
- Intended for industrial communication and wired sensor-node connectivity

**LoRa**

- RA-01SC-I wireless module
- SPI interface
- Long-range wireless communication for distributed sensor nodes

**ESP32-C6**

- ESP32-C6-WROOM-1
- Wi-Fi connectivity
- Bluetooth Low Energy
- IEEE 802.15.4-based wireless communication, including Zigbee support

**USB Type-C**

- USB 2.0 Full-Speed interface
- Device connectivity and development support

**Display Interface**

- RGB LCD interface
- Touch interface over I2C

## 06. INDUSTRIAL PLC INTEGRATION

### Modbus TCP

\<p align="center">   \<img src="Documentation/Architecture/plc-integration.png" width="95%" alt="Sentinel PLC Integration"/> \</p>

Sentinel is planned to communicate with industrial PLC systems over Ethernet using Modbus TCP.

The intended integration includes:

- Reading and exchanging measurement values.
- Publishing sensor-node data to PLC registers.
- Monitoring PLC and device status.
- Exchanging commands and control signals.
- Triggering predefined PLC operations based on measurement conditions.

This architecture enables Sentinel to act as a data acquisition and monitoring interface between distributed sensors and industrial automation systems.

## 07. DATA MANAGEMENT & SQL SERVER

\<p align="center">   \<img src="Documentation/Architecture/data-management.png" width="95%" alt="Sentinel Data Management Architecture"/> \</p>

Planned integration with Microsoft SQL Server for centralized measurement storage and historical data management.

The intended capabilities include:

- Automatic measurement data transmission.
- Centralized database storage.
- Historical measurement records.
- Timestamped sensor data.
- Remote data access and monitoring.
- Integration with external applications.

The network and database integration architecture is under development.

## 08. WINDOWS MONITORING APPLICATION

**Development Status: Pending**

\<p align="center">   \<img src="Media/Images/windows-application-preview\.png" width="95%" alt="Sentinel Windows Application Concept"/> \</p>

A dedicated Windows desktop application is planned to provide a centralized interface for monitoring, configuring and managing Sentinel devices.

Planned features:

- Real-time sensor monitoring.
- Live charts and historical trends.
- Multiple sensor-node management.
- Device configuration and monitoring.
- SQL Server integration.
- Alarm and event management.
- Data visualization and reporting.

## 09. AUTOMATION & EVENT-DRIVEN CONTROL

**Development Status: Pending**

\<p align="center">   \<img src="Documentation/Architecture/automation-workflow\.png" width="95%" alt="Automation and Control Workflow"/> \</p>

Sentinel is intended to support configurable monitoring conditions and event-driven interactions with industrial PLCs.

**Example: Temperature-Based Control**

When a measured temperature exceeds a predefined threshold, Sentinel can generate an event and communicate the corresponding command or control request to the connected PLC through Modbus TCP.

The PLC can then execute a predefined operation, such as activating a cooling system, controlling a relay or triggering an industrial alarm.

The control architecture will include configurable thresholds, event handling and communication monitoring, while safety-critical control remains under the PLC's authority.

## 10. MECHANICAL DESIGN

**Development Status: Pending — After Hardware Validation**

The mechanical enclosure will be designed following completion of hardware validation and system testing.

The enclosure design will consider display integration, PCB mounting, electrical connections, thermal management and industrial installation requirements.

## 11. DEVELOPMENT ROADMAP

| Development Area               | Status      |
| ------------------------------ | ----------- |
| Main Hardware Design           | Completed   |
| PCB Manufacturing              | Completed   |
| PCB Assembly                   | Completed   |
| Custom Sensor Node Design      | Planned     |
| SDRAM Integration              | In Progress |
| Display Integration            | In Progress |
| Main Firmware Development      | In Progress |
| Sensor Node Firmware           | Planned     |
| Wireless Node Communication    | Planned     |
| Ethernet / Network Integration | Planned     |
| Modbus TCP / PLC Integration   | Planned     |
| SQL Server Integration         | Planned     |
| Windows Monitoring Application | Pending     |
| Automation & Control Functions | Pending     |
| Hardware Validation            | Pending     |
| Mechanical Enclosure           | Pending     |

---

\<p align="center">
&#x20; \<strong>SENTINEL\</strong>\<br/>
&#x20; Industrial Connectivity · Distributed Data Acquisition · Embedded Control
\</p>
