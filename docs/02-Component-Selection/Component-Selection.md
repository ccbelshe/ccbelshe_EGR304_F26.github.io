# Component Selection

**Fill-A-Bot — Pump Control Subsystem**

## Overview

My subsystem controls the water pump used to move water from the reservoir into the container. The main controller communicates with my PIC18F57Q43 Curiosity Nano using direct digital signals.

The components were selected based on motor control requirements, power consumption, cost, ease of assembly, and compatibility with the other subsystems.

The original design used a single MOSFET to control the pump. This was replaced with a DRV8871 H-bridge to support bidirectional motor control and current regulation.

The completed PCB operates from a 9V DC supply with a regulated 5V supply for the control electronics. The subsystem was manufactured, assembled, programmed, and successfully integrated into the Fill-A-Bot system.

## Water Pump and Motor

The pump must provide sufficient water flow while allowing the system to stop dispensing when the desired amount is reached.

The pump also needs to support external mounting and tubing connections to simplify integration with the water reservoir.

### Component Comparison

| Option | Estimated Cost | Advantages | Limitations |
|---|---:|---|---|
| Gikfun R385 | $10.88 | Compact, external mounting, useful flow rate | Motor current and reverse behavior require evaluation |
| Adafruit 1150 Peristaltic Pump | $24.95 | Water remains inside tubing, easier cleaning | Higher cost and slower flow |
| DFRobot FIT0200 | $9.20 | Compact and inexpensive | Submersible installation |

### Selected Component

**Gikfun R385 Water Pump**

The R385 was selected because it provides a reasonable balance between cost, physical size, and compatibility with the tubing arrangement.

The pump assembly includes its own DC motor, eliminating the need for a separate motor purchase.

Although the original design considered a 12V motor supply, the completed system successfully demonstrated pump operation using a 9V supply.

Reversing the electrical polarity of the motor does not necessarily reverse the direction of water flow. The H-bridge supports electrical polarity reversal, while the physical pump mechanism determines the resulting water flow.

## Motor Driver

The pump motor requires more current than the PIC18F57Q43 can provide directly through its GPIO pins.

The original MOSFET design supported basic switching but could not independently reverse the motor polarity.

### Component Comparison

| Option | Advantages | Limitations |
|---|---|---|
| AOTF2618L MOSFET | Simple and inexpensive switching | Cannot independently reverse motor polarity |
| Discrete H-bridge | Bidirectional motor control | Additional components and circuit complexity |
| TI DRV8871 | Integrated H-bridge and current regulation | Requires appropriate current-limit selection and thermal consideration |

### Selected Component

**Texas Instruments DRV8871 H-Bridge Motor Driver**

The DRV8871 was selected because it provides bidirectional motor control in a single integrated device.

The microcontroller supplies digital control signals, while the DRV8871 handles the higher motor current.

The driver also provides internal switching and motor-current recirculation, eliminating the separate flyback diode used in the original MOSFET design.

### Current Regulation

A 68kΩ resistor is connected to the ILIM input of the DRV8871.

The nominal current regulation threshold is calculated using:

I_TRIP = 64 / R_ILIM

I_TRIP = 64 / 68

**I_TRIP ≈ 0.94A**

The installed resistor value was verified during hardware troubleshooting.

This threshold represents the nominal motor current regulation setting, not the measured operating current of the pump.

The DRV8871 was successfully used to control the pump during hardware testing and team integration.

[DRV8871 Datasheet](https://www.ti.com/lit/ds/symlink/drv8871.pdf)

## Microcontroller

### Selected Component

**Microchip PIC18F57Q43 Curiosity Nano**

The Curiosity Nano was selected because it provides sufficient digital inputs and outputs for the subsystem and is compatible with the MPLAB X development environment used throughout the course.

The microcontroller receives commands from the main controller and provides the control signals required by the motor driver.

Additional GPIO connections support local debugging and hardware testing.

### Communication Protocol

| Command | Intended Operation |
|---|---|
| 00 | Stop |
| 01 | Forward / Start |
| 10 | Reserved / Stop |
| 11 | Reverse |

These commands describe the subsystem interface rather than the direct input truth table of the DRV8871.

During final system integration, the primary operating requirement was starting and stopping the pump in response to the main controller.

The direct digital interface avoids the need for UART or I2C communication between subsystem boards.

[Microchip PIC18F57Q43](https://www.microchip.com/en-us/product/PIC18F57Q43)

## Voltage Regulator

The control electronics require a regulated 5V supply.

Three linear voltage regulator options were considered.

| Option | Estimated Cost | Advantages | Limitations |
|---|---:|---|---|
| ST L7805CV | $1.08 | Fixed 5V output and simple implementation | Heat dissipation |
| TI LM2940CT-5.0 | $2.00 | Lower dropout voltage | Higher cost and capacitor requirements |
| ST LM317T | $1.13 | Adjustable output voltage | Additional resistors required |

### Selected Component

**ST L7805CV Voltage Regulator**

The L7805 was selected because it provides a fixed 5V output without requiring an adjustable resistor network.

The regulator powers the control electronics rather than the pump motor.

Input and output capacitors support stable regulator operation.

The regulated 5V supply was verified during hardware troubleshooting.

Using the final 9V supply also reduces regulator heat dissipation compared with the original 12V design.

[Voltage Regulator Datasheet](https://www.st.com/resource/en/datasheet/l78.pdf)

## Power Supply and Protection

The original power supply comparison considered the following 12V adapters.

| Supply Option | Estimated Cost | Output |
|---|---:|---|
| MEAN WELL GST25A12-P1J | $18.32 | 12V, 2.08A |
| MEAN WELL GST40A12-P1J | $22.93 | 12V, 3.34A |
| MEAN WELL GST60A12-P1J | $24.86 | 12V, 5A |

These adapters represent the preliminary component comparison rather than the final installed supply.

### Final Power Configuration

**Final operating voltage: 9V DC**

The completed PCB uses an independent barrel-jack power connection.

The 9V supply powers the motor driver and the input of the L7805 regulator. The regulated 5V output powers the control circuitry.

The design includes input fuse protection and diode protection circuitry.

The ribbon connector provides digital communication and a shared ground reference. It does not distribute motor power between subsystems.

Additional power calculations are provided in the Power Budget section.

## Communication and Connections

The pump control subsystem communicates with the other boards through an eight-pin ribbon connector.

The team interface reserves five positions for digital signals, two for analog signals, and one for ground.

| Connection | Function |
|---|---|
| CMD0 and CMD1 | Digital commands from the main controller |
| Common GND | Shared signal reference |
| PIC motor-control outputs | Control the DRV8871 inputs |
| DRV8871 motor outputs | Connect to the pump motor |
| 9V supply | Powers the motor driver and voltage regulator |
| 5V regulator output | Powers the control electronics |
| Debug pushbutton | Local testing |
| Debug LED | Visual status indication |

Direct pin-to-pin communication was selected to simplify integration and meet the team interface requirements.

## Supporting Components

| Component | Purpose |
|---|---|
| DC barrel jack | Independent power input |
| Fuse | Input overcurrent protection |
| Protection diode | Input protection |
| 68kΩ resistor | Sets motor current regulation threshold |
| 0.1µF bypass capacitor | High-frequency supply decoupling |
| 47µF bulk capacitor | Supports changes in motor supply current |
| Debug LED | Visual indication during testing |
| LED resistor | Limits LED current |
| Debug pushbutton | Manual testing input |
| Spare GPIO header | Additional testing connections |
| Ribbon connector | Communication between subsystems |
| Pump connector | Connection to the external pump |
| Pump enable jumper | Hardware enable connection |

Common resistors and capacitors were obtained through available component supplies.

The component choices were influenced by availability, ease of assembly, and compatibility with the PCB design.

## Firmware and MCC Configuration

The PIC18F57Q43 was programmed using MPLAB X IDE and the XC8 compiler.

The initial microcontroller configuration was developed during the component selection and schematic design stages.

The firmware was updated during subsystem verification to support pump operation and communication with the main controller.

[Download the initial MPLAB X project and MCC configuration](Pump_Control_CB.X.zip)

The final firmware project is available in the Microcontroller Code and Resources sections of this website.

## Hardware Testing and Verification

The completed pump control board underwent individual testing before integration with the other Fill-A-Bot subsystems.

The following items were checked during development:

- Motor driver supply voltage
- Regulated 5V control voltage
- Ground continuity
- Ribbon connector continuity
- Current-limit resistor value
- Microcontroller programming
- Pump operation
- Communication with the main controller
- Integrated system operation

During development, the original Curiosity Nano required replacement. After installing the replacement microcontroller and completing firmware testing, the pump control subsystem successfully operated during team integration.

The debug LED circuit experienced reliability issues and is identified as an area for improvement in Hardware V2.0.

Further testing of motor startup current, regulator temperature, and driver losses would improve the accuracy of the electrical design estimates.

## Conclusion

The final component selections allowed the pump control subsystem to successfully perform its primary function within the Fill-A-Bot system.

The PIC18F57Q43 handles control logic, the DRV8871 controls the pump motor, and the L7805 provides regulated power to the control electronics.

The design progressed from a basic MOSFET switching circuit to an assembled and functional H-bridge motor-control PCB.

The completed hardware was successfully demonstrated during subsystem testing and team integration.

Future revisions will focus on improving power protection, assembly reliability, debugging features, and mechanical integration.
## Final Microcontroller Pin Assignments

| PIC Pin | Direction | Function |
|---|---|---|
| RA2 | Input | JP1 active-low pump enable |
| RB4 | Input | Direction selection button |
| RC2 | Input | Team communication |
| RC3 | Input | Team communication |
| RD0 | Output | Debug status LED |
| RD1 | Input | Manual pump activation button |
| RD6 | Output | Motor driver control |
| RD7 | Output | Motor driver control |

These GPIO assignments are based on the final MPLAB X firmware used for subsystem verification and team integration.

The pump enable jumper must be installed for motor operation. Manual polarity reversal is supported during individual testing, while the team controller provides automatic pump start and stop commands.
