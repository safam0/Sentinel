# Sentinel

### Industrial Monitoring, Data Acquisition & Control Platform

<p align="center">
  <img src="Media/Picture/Sentinel_title.png" width="95%" alt="Sentinel Industrial Monitoring Platform">
</p>

<p align="center">
  <strong>Monitor · Connect · Analyze · Control</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/MCU-STM32H743-blue" alt="STM32H743">
  <img src="https://img.shields.io/badge/Hardware-Custom%20Designed-orange" alt="Custom Hardware">
  <img src="https://img.shields.io/badge/Development-Under%20Development-yellow" alt="Under Development">
</p>

---

## 01. SYSTEM OVERVIEW

Sentinel is a modular industrial monitoring and data acquisition platform designed to collect, process, visualize, and manage data from distributed sensors and industrial equipment.

The platform is being developed around a high-performance central controller and a modular sensor-node architecture. It is intended for environmental monitoring, industrial measurement, data logging, and integration with industrial automation systems.

Sentinel is designed to provide a scalable solution that connects field-level measurements to local interfaces, industrial PLCs, and centralized data management systems.

<p align="center">
  <img src="Media\Picture\SENTINEL-Architecture.png" width="95%" alt="Sentinel System Architecture">
</p>

## 02. MODULAR SENSOR NETWORK

### Main Controller

The main controller serves as the processing and communication gateway of the Sentinel platform.

Its responsibilities include:

- Collecting measurement data from distributed sensor nodes
- Processing and managing incoming data
- Providing a local graphical user interface
- Managing data logging and storage
- Communicating with industrial equipment and external systems

### Custom Sensor Nodes

Sentinel is designed around a distributed sensor architecture in which dedicated electronic boards operate as sensor nodes.

Each node can be designed for a specific sensor type, measurement range, communication interface, or industrial application.

This modular approach allows new sensor types and measurement capabilities to be added without redesigning the main controller.

<!-- <p align="center">
  <img src="Documentation/Architecture/sensor-node-architecture.png" width="90%" alt="Sentinel Custom Sensor Nodes">
</p> -->

## 03. MAIN CONTROLLER HARDWARE

<p align="center">
  <img src="Media\Picture\Sentinel_Overview.png" width="90%" alt="Sentinel Main Controller PCB">
</p>

### Processing Unit

- **Microcontroller:** STM32H743IIT6
- **Processor Core:** Arm Cortex-M7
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
- MicroSD card interface for local data logging

### PCB Design

The main controller PCB has been custom-designed for the Sentinel platform.

<p align="center">
  <img src="Media\Picture\PCB_3D.png" width="85%" alt="Sentinel PCB 3D View">
</p>

<p align="center">
  <img src="Media\Picture\PCB_Top.png" width="48%" alt="PCB Top View">
  <img src="Media\Picture\PCB_Bottom.png" width="48%" alt="PCB Bottom View">
</p>

## 04. SENSOR COMPATIBILITY

Sentinel is designed to accommodate a wide range of industrial and environmental measurement applications through its modular sensor-node architecture.

The intended sensor coverage includes:

- **Temperature:** PT100, PT1000, RTDs, and thermocouples
- **Humidity:** Industrial and environmental humidity sensors
- **Pressure:** Absolute and differential pressure transmitters
- **Flow:** Flow meters and flow transmitters
- **Level:** Liquid and material level sensors
- **Gas Detection:** Industrial gas sensors and gas transmitters
- **Motion:** Vibration and acceleration sensors
- **Position:** Proximity, displacement, and position sensors
- **Light:** Ambient light and light intensity sensors
- **Electrical Measurements:** Voltage and current measurement devices

The sensor-node architecture is also intended to support common industrial signal types and interfaces, including:

- 4–20 mA
- 0–10 V
- Digital sensor interfaces
- Communication-based measurement devices

Additional sensor types can be integrated by developing suitable sensor nodes with the required analog front-end, signal-conditioning, and communication circuits.

Sensor compatibility depends on the electrical interface, measurement range, signal-conditioning requirements, and corresponding firmware implementation.

<!-- <p align="center">
  <img src="Media/Images/sensor-types.png" width="90%" alt="Industrial Sensor Categories">
</p> -->

## 05. COMMUNICATION & CONNECTIVITY

The main controller incorporates multiple wired and wireless communication interfaces for connecting sensor nodes, industrial equipment, and external systems.

<!-- <p align="center">
  <img src="Hardware/Images/communication-blocks.png" width="90%" alt="Sentinel Communication Interfaces">
</p> -->

### Ethernet

- LAN8742AI-CZ Ethernet PHY
- RMII interface to STM32H743
- Ethernet network connectivity
- Intended for PLC integration and server communication

### Isolated RS485

- ISO1410BDWR isolated transceiver
- Differential serial communication
- Designed for industrial networks and wired sensor-node connectivity

### LoRa

- RA-01SC-I wireless module
- SPI interface
- Intended for long-range communication with distributed sensor nodes

### ESP32-C6

- ESP32-C6-WROOM-1 module
- Wi-Fi connectivity
- Bluetooth Low Energy
- IEEE 802.15.4 wireless communication
- Zigbee support

### USB Type-C

- USB 2.0 Full-Speed interface
- USB device connectivity
- Development, configuration, and service connectivity

### Display Interface

- RGB LCD interface
- LTDC synchronization signals
- I2C touch interface

The hardware interfaces are incorporated into the main controller design. Their firmware integration and validation are part of the ongoing development process.

## 06. INDUSTRIAL PLC INTEGRATION

### Modbus TCP over Ethernet

<!-- <p align="center">
  <img src="Documentation/Architecture/plc-integration.png" width="95%" alt="Sentinel PLC Integration Architecture">
</p> -->

**Development Status: Planned**

Sentinel is intended to communicate with industrial PLC systems through Modbus TCP over Ethernet.

The planned functionality includes:

- Exposing sensor measurements through Modbus registers
- Reading measurement values from Sentinel using a PLC
- Monitoring device and communication status
- Exchanging predefined control commands
- Integrating distributed sensor measurements into industrial automation systems

This architecture allows Sentinel to act as a data acquisition gateway between field sensors and PLC-based automation systems.

## 07. CENTRALIZED DATA MANAGEMENT

### Microsoft SQL Server

<!-- <p align="center">
  <img src="Documentation/Architecture/data-management.png" width="95%" alt="Sentinel Data Management Architecture">
</p> -->

**Development Status: Planned**

Sentinel is intended to support centralized measurement storage using Microsoft SQL Server.

The main controller will be able to transmit measurement data over Ethernet to a designated server-side service. This service will handle database communication and store incoming data in Microsoft SQL Server.

Planned capabilities include:

- Automatic measurement data transmission
- Timestamped measurement records
- Historical data storage
- Centralized device and measurement management
- Data retrieval by external applications
- Integration with the Windows monitoring application

The final communication protocol and server-side architecture are yet to be implemented.

## 08. WINDOWS MONITORING APPLICATION

**Development Status: Pending**

<!-- <p align="center">
  <img src="Media/Images/windows-application-preview.png" width="95%" alt="Sentinel Windows Application Concept">
</p> -->

A dedicated Windows desktop application is planned to provide a centralized graphical interface for monitoring, configuring, and managing Sentinel devices.

Planned features include:

- Real-time sensor monitoring
- Live measurement charts
- Historical data visualization
- Sensor-node management
- Device configuration
- SQL Server integration
- Alarm and event monitoring
- Measurement reporting
- Centralized device monitoring

The application is intended to provide users with convenient access to current and historical measurement data.

## 09. AUTOMATION & EVENT-DRIVEN CONTROL

**Development Status: Pending**

<!-- <p align="center">
  <img src="Documentation/Architecture/automation-workflow.png" width="95%" alt="Sentinel Automation Workflow">
</p> -->

Sentinel is intended to support configurable monitoring rules and event-driven communication with industrial PLCs.

### Example: Temperature-Based Automation

When a measured temperature exceeds a predefined threshold, Sentinel can generate an event and send a corresponding control request to a connected PLC through Modbus TCP.

The PLC can then execute a predefined operation, such as:

- Activating a cooling system
- Triggering an alarm
- Changing an operating state
- Starting or stopping an equipment sequence

Safety-critical control decisions and equipment protection will remain under the authority of the PLC.

## 10. MECHANICAL DESIGN

**Development Status: Pending — After Hardware Validation**

The mechanical enclosure will be designed after hardware validation and system testing.

The enclosure design will consider:

- PCB mounting and mechanical protection
- 7-inch display integration
- External connectors and cable access
- Thermal management
- Serviceability and maintenance
- Industrial installation requirements

## 11. DEVELOPMENT ROADMAP

| Development Area | Status |
|---|---|
| Main Controller Hardware Design | Completed |
| PCB Manufacturing | Completed |
| PCB Assembly | Completed |
| SDRAM Integration | In Progress |
| Display Integration | In Progress |
| Main Controller Firmware | In Progress |
| Custom Sensor Node Design | Planned |
| Sensor Node Firmware | Planned |
| Wireless Node Communication | Planned |
| Ethernet Firmware Integration | Planned |
| Modbus TCP / PLC Integration | Planned |
| SQL Server Integration | Planned |
| Windows Monitoring Application | Pending |
| Automation & Control Functions | Pending |
| Hardware Validation | Pending |
| Mechanical Enclosure Design | Pending |

---

<p align="center">
  <strong>SENTINEL</strong>
  <br>
  Industrial Connectivity · Distributed Data Acquisition · Embedded Control
</p>
