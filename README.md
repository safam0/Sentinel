# SENTINEL
### Industrial Environmental Data Logger

<p align="center">
  <strong>A Custom Embedded Platform for Environmental Monitoring, Data Acquisition and Visualization</strong>
</p>

<p align="center">
  <img src="Media/Images/sentinel-hero.jpg" width="90%" alt="Sentinel Data Logger"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-STM32H743-blue"/>
  <img src="https://img.shields.io/badge/Hardware-Custom%20PCB-orange"/>
  <img src="https://img.shields.io/badge/Status-Under%20Development-yellow"/>
</p>

---

## 01. PROJECT OVERVIEW

**Sentinel** is a custom-designed embedded data logging platform developed for environmental monitoring and data acquisition.

The system is built around a high-performance STM32H7 microcontroller and combines external memory, graphical display, sensor interfaces and data storage capabilities in a dedicated hardware platform.

The project covers the complete embedded development process, including hardware architecture, PCB design, firmware development, peripheral integration and system validation.

## 02. HARDWARE PLATFORM

<p align="center">
  <img src="Hardware/Images/board-top.jpg" width="85%" alt="Sentinel PCB - Top View"/>
</p>

### Main Controller

- Microcontroller: STM32H743
- Core: Arm Cortex-M7
- Clock: Up to 480 MHz
- External memory interface: FMC

### External Memory

- SDRAM: IS42S32400F-6BL
- Capacity: 16 MB
- Data bus: 32-bit
- Interface: FMC SDRAM

### Display System

- Display: 7-inch TFT
- Interface: RGB / LTDC
- Graphical interface development

### Data Acquisition

- Temperature monitoring
- Humidity monitoring
- Pressure monitoring architecture
- Sensor interface integration

## 03. PCB DESIGN

<p align="center">
  <img src="Hardware/Images/pcb-3d-top.png" width="85%" alt="PCB 3D Top View"/>
</p>

<p align="center">
  <img src="Hardware/Images/pcb-top.png" width="48%" alt="PCB Top Layer"/>
  <img src="Hardware/Images/pcb-bottom.png" width="48%" alt="PCB Bottom Layer"/>
</p>

The custom PCB is designed to integrate the main processing platform, external memory, display interface and supporting hardware peripherals.

**Design highlights:**
- Custom STM32H7-based hardware
- External SDRAM interface
- High-speed memory routing
- Display connectivity
- Power management
- Peripheral interfaces

## 04. FIRMWARE DEVELOPMENT

The firmware is being developed with a modular architecture to support hardware abstraction, peripheral management and application-level functionality.

| Software Component | Platform / Technology |
|---|---|
| MCU Platform | STM32H743 |
| Development Environment | STM32CubeIDE |
| HAL | STM32 HAL |
| Memory Interface | FMC |
| Display Interface | LTDC |
| Programming Language | C |

## 05. SYSTEM ARCHITECTURE

<p align="center">
  <img src="Documentation/Architecture/system-block-diagram.png" width="90%" alt="Sentinel System Architecture"/>
</p>

The overall architecture is designed around a central processing unit responsible for sensor data acquisition, processing, visualization and storage.

## 06. DEVELOPMENT STATUS

| Development Area | Status |
|---|---|
| Hardware Design | Completed |
| PCB Manufacturing | Completed |
| PCB Assembly | Completed |
| SDRAM Integration | In Progress |
| Display Integration | In Progress |
| Firmware Development | In Progress |
| System Validation | Pending |

## 07. PROJECT GALLERY

<p align="center">
  <img src="Media/Images/sentinel-board-01.jpg" width="90%" alt="Sentinel Hardware"/>
</p>

<p align="center">
  <img src="Media/Images/sentinel-board-02.jpg" width="48%" alt="Hardware Detail"/>
  <img src="Media/Images/sentinel-board-03.jpg" width="48%" alt="PCB Detail"/>
</p>

---

<p align="center">
  <strong>SENTINEL</strong><br/>
  Embedded Engineering · Hardware Design · Firmware Development
</p>
