---
title: Individual Block Diagram
tags:
  - Block Diagram
  - Pump Control
  - Fill-A-Bot
---

# Individual Block Diagram

## Overview

My subsystem controls the Fill-A-Bot water pump using a PIC18F57Q43 Curiosity Nano and a DRV8871 H-bridge motor driver.

The main control board sends two digital command signals through the eight-pin ribbon connector. The microcontroller reads these signals and controls the motor driver through RD6 and RD7.

The board is powered locally through a 9V DC barrel jack. The L7805 voltage regulator provides 5V to the microcontroller, while the DRV8871 uses the 9V motor supply.

The final block diagram represents the manufactured and assembled pump-control subsystem used during the final team demonstration.

## Final Individual Block Diagram

![Fill-A-Bot Pump Control Block Diagram](clays%20diagram.drawio%281%29.png)

## Functional Block Descriptions

### Power Input

The 9V DC barrel jack provides independent power to the pump-control subsystem.

Providing each subsystem with its own power input prevents motor operating current from passing through the team communication connector.

This supports reliable operation and simplifies integration between the individual boards.

### Power Protection

The input protection circuitry includes fuse protection to reduce the risk of damage caused by excessive current.

This is particularly important because the subsystem includes a motor that can experience changes in current during startup and operation.

Improved power protection is also identified as an opportunity for Hardware V2.0.

### Voltage Regulation

The L7805 voltage regulator converts the nominal 9V input into a regulated 5V supply for the control electronics.

Separating the regulated control supply from the motor supply allows the microcontroller to operate without directly supplying the pump motor current.

This supports reliable control and communication during dispensing.

### PIC18F57Q43 Curiosity Nano

The microcontroller receives digital commands from the main controller and determines the required pump operation.

The PIC provides the logic signals needed by the DRV8871 motor driver.

This allows the pump to start and stop automatically in response to the main controller, supporting the team's requirement for controlled liquid dispensing.

### DRV8871 H-Bridge Motor Driver

The DRV8871 supplies the current required by the pump motor while receiving low-current digital control signals from the microcontroller.

The H-bridge also allows electrical polarity reversal for individual subsystem verification.

The 68kΩ current-limit resistor establishes a nominal current regulation threshold of approximately 0.94A.

This block supports controlled motor operation while keeping the motor current separate from the microcontroller GPIO pins.

### Water Pump

The water pump moves water from the reservoir into the receiving container.

The pump operates when the main controller sends the appropriate start command and stops when the dispensing process is complete.

This directly supports the primary product requirement of automated liquid dispensing.

### Team Communication Interface

The eight-pin ribbon connector provides digital communication signals and a common ground reference between the subsystem boards.

Direct digital communication eliminates the need for UART or I2C between the individual subsystems.

This simplifies communication and allows the pump-control board to respond to commands from the main controller.

### Debugging Interface

The debug LED, pushbutton, test points, and spare GPIO connections provide additional access for hardware testing and troubleshooting.

These features supported individual subsystem verification before integration with the completed Fill-A-Bot system.

## Final Connections

| Connection | Purpose |
|---|---|
| Ribbon pin 1 - RC2 | CMD1 digital input |
| Ribbon pin 2 - RC3 | CMD0 digital input |
| Ribbon pin 8 - GND | Common ground between boards |
| L7805 output - VTG | Regulated 5V supply |
| RD7 - IN1 | Motor driver control |
| RD6 - IN2 | Motor driver control |
| JP1 - RA2 | Active-low pump enable |
| DRV8871 OUT1 and OUT2 | Pump motor connections |
| 9V - VM | Motor driver power supply |

## Final Team Command Logic

| CMD1 | CMD0 | Pump Function |
|---|---|---|
| 0 | 0 | Stop |
| 0 | 1 | Forward / Start |
| 1 | 0 | Stop |
| 1 | 1 | Stop |

The final team communication protocol uses 01 to start the pump and 00 to stop it.

Manual forward and reverse operation were included separately for individual subsystem verification.

These commands represent the subsystem communication protocol rather than the direct input truth table of the DRV8871.

## Product Requirements

| Functional Block | Contribution to Product Requirements |
|---|---|
| Power input | Independent subsystem operation |
| Power protection | Electrical reliability |
| Voltage regulator | Stable control voltage |
| Microcontroller | Automated pump control |
| Motor driver | Controlled motor operation |
| Water pump | Liquid dispensing |
| Ribbon connector | Coordinated system operation |
| Debugging interface | Testing and maintainability |

## Design Decisions

The original MOSFET motor-control design was replaced with the DRV8871 H-bridge to allow electrical polarity reversal.

A 68kΩ current-limit resistor sets the approximate motor driver current regulation threshold to 0.94A.

The pump uses a separate motor power path because it requires more current than the microcontroller can supply directly. All control and motor grounds share a common reference.

Power is not supplied through the team ribbon connector.

The final hardware operates from a 9V supply with a regulated 5V control rail.

The final team communication protocol was simplified to focus on reliable starting and stopping of the pump during dispensing.

## Hardware Verification

The completed subsystem was tested before integration with the other Fill-A-Bot boards.

Testing included verification of the motor supply voltage, regulated control voltage, communication connections, motor driver operation, and microcontroller programming.

The pump-control subsystem successfully operated during individual testing and the final team demonstration.

## Conclusion

The final block diagram represents the completed pump-control subsystem and its relationship with the other Fill-A-Bot boards.

Each functional block contributes to the electrical operation, automated dispensing, communication, or maintainability of the system.

The completed design successfully demonstrated pump operation and communication with the main controller.

## Downloadable Design Files

- [Download Final Draw.io Block Diagram Source ZIP](Clays-block-diagram-source%283%29.zip)
