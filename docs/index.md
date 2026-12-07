# Fill-A-Bot Pump Control

**Clay Belsher | EGR 304 | Fall 2026**

## Project Summary

Fill-A-Bot is an automated water-dispensing system designed to fill a container to a selected amount. The main controller coordinates the user interface, measurement subsystems, and pump control board.

My responsibility is the design, manufacturing, programming, and testing of the pump-control subsystem.

## My Contribution

My pump-control board uses a **PIC18F57Q43 Curiosity Nano** and a **DRV8871 H-bridge motor driver** to control the water pump.

The subsystem includes independent power distribution, voltage regulation, motor control, digital communication, input protection, and hardware debugging features.

## Final Hardware Specifications

| Parameter | Specification |
|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Motor driver | DRV8871 |
| Input supply | 9V DC |
| Control supply | 5V DC |
| Voltage regulator | L7805 |
| Current-limit resistor | 68kΩ |
| Motor current regulation | Approximately 0.94A |
| Communication | Direct digital signals |
| Team connector | 8-pin ribbon header |
| PCB design software | KiCad |
| Programming software | MPLAB X IDE |

## Team Communication

The final team communication protocol uses digital commands to start and stop the pump.

| Command | Pump Operation |
|---|---|
| 00 | Stop |
| 01 | Forward / Start |
| 10 | Stop |
| 11 | Stop |

Electrical polarity reversal was included separately for individual subsystem verification.

Each subsystem uses its own power supply and shares a common ground through the ribbon connector.

## Final Design Status

The pump-control PCB was manufactured, assembled, programmed, and tested.

The final hardware successfully operated using a 9V power supply with a regulated 5V control rail.

The subsystem was successfully integrated with the other Fill-A-Bot boards and demonstrated pump operation during the final team demonstration.

## Design Documentation

| Page | Contents |
|---|---|
| [Block Diagram](01-Block-Diagram/Block-Diagram.md) | Functional blocks, connections, and communication |
| [Component Selection](02-Component-Selection/Component-Selection.md) | Component comparisons and design decisions |
| [Bill of Materials](03-BOM/BOM.md) | Components and purchasing information |
| [Schematic](04-Schematic/schematic.md) | Circuit design and verification |
| [Power Budget](05-Power-Budget/Power-Budget.md) | Final 9V power calculations |
| [PCB Design](06-PCB-Design/PCB.md) | PCB layout, manufacturing, and assembly |
| [Hardware V2.0](09-Hardware-V2/Hardware-V2.md) | Proposed hardware improvements |
| [Resources](10-Resources/Resources.md) | Downloadable project files and technical references |

## Final Project Outcome

The completed pump-control subsystem successfully demonstrated its primary function within the integrated Fill-A-Bot system.

The project provided practical experience in schematic design, PCB manufacturing, soldering, embedded programming, hardware troubleshooting, and subsystem integration.

## Team Project

Visit the [Fill-A-Bot Team Website](https://egr304-2026-f-201.github.io/) for the complete system design and my teammates' individual documentation.
