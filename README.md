# AUV Electronics Integration PCB

## Project Overview

This project involves the design and development of a custom PCB for an Autonomous Underwater Vehicle (AUV). The board serves as a central electronics integration and interconnection platform, providing interfaces for sensors, computing hardware, thruster control, and auxiliary peripherals.

The PCB is designed to simplify hardware integration, organise signal and power distribution, and provide dedicated connections for the various subsystems of the AUV.

## PCB Design

### 3D PCB Layout

**Front View**

![PCB Front View](https://github.com/Uday-exe/AUV-Electronic-Subsystem-PCB/blob/main/front_3d.png)

**Back View**

![PCB Back View](https://github.com/Uday-exe/AUV-Electronic-Subsystem-PCB/blob/main/back_3d.png)

## Key Features

The PCB incorporates dedicated interfaces for the following subsystems:

### 1. Sensor Interfaces
- **IMU Interface:** Dedicated connector for integrating an Inertial Measurement Unit for orientation and motion sensing.
- **Pressure Sensor Interface:** Connector for interfacing with the pressure sensor for depth measurement and underwater navigation.
- **Sonar Interface:** Dedicated connection for integrating the sonar system for underwater object detection and ranging.

### 2. Computing Interface
- **NVIDIA Jetson Orin PCIe Interface:** Dedicated interface for connecting the NVIDIA Jetson Orin computing platform through PCIe, enabling high-speed communication with the onboard electronics.

### 3. Thruster Control
- **8 Thruster Connections:** Dedicated connectors for interfacing with eight thrusters, supporting the AUV's propulsion and manoeuvring system.
- **Motor Driver Integration:** Dedicated mounting area for the motor driver, along with the required electrical connections for interfacing it with the main PCB.

### 4. Servo Control
- **Servo Driver Interface:** Dedicated connector for integrating the servo driver, allowing control of auxiliary actuators and mechanisms.

## Hardware Design Considerations

- Centralised interconnection of the AUV's electronics subsystems.
- Dedicated connectors for sensors, communication interfaces, and actuators.
- Provision for onboard motor driver mounting.
- Structured routing for thruster and peripheral connections.
- Mechanical mounting provisions for integrating the PCB into the AUV enclosure.
- Modular design to simplify assembly, maintenance, and future hardware upgrades.

## Design Tools

- **PCB Design:** KiCad
- **3D PCB Visualisation:** KiCad 3D Viewer

## Applications

This PCB is designed for integration into an Autonomous Underwater Vehicle and supports the interconnection of its major electronics subsystems, including:

- Navigation and orientation sensing.
- Depth measurement.
- Underwater sonar integration.
- Onboard computing and processing.
- Eight-thruster propulsion and control.
- Auxiliary servo-actuated mechanisms.

## Project Status

PCB design and layout completed.

Further development involves hardware integration, electrical validation, and testing within the AUV platform. 
NOTE: This PCB was developed as a part of a 3 layered stack in an autonomous underwater vehicle. Various sensors and components like motor driver, servo driver etc needed to be mounted on the stack therefore I directly created the pcb using measurements without a schematic. 

---

**Designed for:** Autonomous Underwater Vehicle (AUV)  
**PCB Design Tool:** KiCad  
**Project Domain:** Embedded Systems | PCB Design | Robotics | Underwater Systems
