---
tags:
  - Fill-A-Bot
  - Pump Control
  - EGR304
---

# Schematic

## Overview

My part of the Fill-A-Bot project focuses on controlling the water pump. The circuit uses a PIC18F57Q43 Curiosity Nano to receive commands from the main controller and a DRV8871 H-bridge to control the pump motor.

I designed the subsystem around three main requirements: reliable motor control, independent power distribution, and straightforward communication with the other boards. The schematic brings these functions together while keeping the higher-current motor circuit separate from the microcontroller's control signals.

The final circuit was manufactured, assembled, programmed, and successfully demonstrated during team integration.

## Schematic

![Fill-A-Bot Pump Control Schematic](CB_Pump_Control.svg)

[View Full-Resolution Schematic PDF](CB_Pump_Control.pdf)

[Download KiCad Project ZIP](CB_Pump_Control.zip)

## Circuit Design

### Power Input and Protection

The board has its own DC barrel jack so it can receive power independently of the other subsystems. The design includes a 1A slow-blow fuse to protect the input against excessive current.

The final hardware operates from a nominal 9V DC supply. This allows the motor to receive power through the H-bridge without drawing its operating current through the microcontroller.

The original design considered a 12V supply, but the completed subsystem successfully operated using 9V.

### Voltage Regulation

I selected the L7805 regulator to provide a 5V rail for the control electronics. The input and output capacitors help maintain stable operation when the supply experiences changes in load.

Since the regulator steps 9V down to 5V, the excess electrical energy is dissipated as heat. The estimated regulator power dissipation is approximately 0.514W, as calculated in the Power Budget section.

The regulated 5V rail was verified during hardware troubleshooting. The external-power configuration of the Curiosity Nano was also an important consideration during programming and testing.

### Microcontroller

The PIC18F57Q43 Curiosity Nano handles the control logic for the subsystem. It receives incoming digital commands and provides the appropriate control signals to the motor driver.

Using the PIC for command processing also provides flexibility to adjust the motor-control behavior in firmware without changing the communication method between boards.

The microcontroller was programmed using MPLAB X IDE and the XC8 compiler.

During final integration, the microcontroller successfully received the start and stop commands from the main controller and operated the pump accordingly.

### Motor Driver

I selected the DRV8871 H-bridge because the pump-control subsystem needs to support motor polarity reversal. A single MOSFET can switch the motor on and off, but it cannot reverse the motor's polarity on its own.

The DRV8871 handles the motor current while the PIC provides the logic signals. This keeps the high-current switching separate from the microcontroller's GPIO pins.

The driver uses a 68kΩ current-limit resistor. Based on the DRV8871 current-limit equation:

I_TRIP = 64 / 68 ≈ 0.94A

This gives a nominal current regulation threshold of approximately 0.94A. The installed resistor value was verified during hardware troubleshooting.

The 0.1µF bypass capacitor and 47µF bulk capacitor support stable operation of the motor driver supply.

The H-bridge allows electrical polarity reversal, although the mechanical construction of the pump determines whether reversing the motor changes the direction of water flow.

The motor driver successfully operated the pump during subsystem testing and the final team demonstration.

[DRV8871 Datasheet](https://www.ti.com/lit/ds/symlink/drv8871.pdf)

## Motor Control Logic

The subsystem was designed to receive two digital command signals from the main controller. I chose a simple two-bit command structure because it provides the required operating states without needing a more complicated communication protocol.

| Command | Intended Operation |
|---|---|
| 00 | Stop |
| 01 | Forward / Start |
| 10 | Reserved / Stop |
| 11 | Reverse |

These are the intended subsystem commands, not the driver's direct input truth table.

During final integration, the primary operating requirement was starting and stopping the pump in response to commands from the main controller.

## Team Communication

The board communicates with the main controller through an eight-pin ribbon connector. Following the class interface requirements, the connector reserves five pins for digital signals, two for analog signals, and one for ground.

| Ribbon Pin | Function |
|---|---|
| 1–5 | Digital signals |
| 6–7 | Analog signals |
| 8 | Shared ground |

Communication is handled through direct pin-to-pin connections rather than UART or I2C. This keeps the interface simple and allows the boards to exchange logic signals without additional communication hardware.

Each subsystem also has its own power input, so the ribbon connector is used for communication and a common ground reference rather than distributing power between boards.

The ribbon connector continuity was verified before final system integration.

## Debugging and Testing

I included a debug LED, pushbutton, test points, and spare GPIO connections to make troubleshooting easier during hardware assembly and testing.

The following electrical and functional checks were performed during development:

| Test | Result |
|---|---|
| Motor supply voltage | Nominal 9V verified |
| Control supply voltage | 5V verified |
| Ground continuity | Verified |
| Ribbon connector continuity | Verified |
| Current-limit resistor | 68kΩ verified |
| Microcontroller programming | Successful |
| Pump operation | Successful |
| Team communication | Successful |
| Integrated system demonstration | Successful |

During development, the original Curiosity Nano stopped functioning and required replacement. After installing the replacement microcontroller, the subsystem successfully operated the pump.

The debug LED also experienced reliability issues during development. Improving the LED circuit and power protection are proposed changes for Hardware V2.0.

Additional measurements of motor startup current, operating current, and regulator temperature would improve future hardware revisions.

## Final Design Evaluation

The completed schematic provided the foundation for the manufactured pump control PCB.

The combination of independent power distribution, regulated control voltage, digital communication, and H-bridge motor control allowed the subsystem to perform its primary function within the Fill-A-Bot system.

The final hardware successfully demonstrated pump operation and communication with the other subsystems.

## Design Files

- [Schematic Image](CB_Pump_Control.svg)
- [Schematic PDF](CB_Pump_Control.pdf)
- [KiCad Project ZIP](CB_Pump_Control.zip)
