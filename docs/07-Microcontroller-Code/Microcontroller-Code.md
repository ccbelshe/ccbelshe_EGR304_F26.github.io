
# Microcontroller Code

## Fill-A-Bot – Pump Control Subsystem

### Hardware and Software

- Microcontroller: PIC18F57Q43 Curiosity Nano
- Motor Driver: DRV8871 H-Bridge
- Development Environment: MPLAB X IDE
- Compiler: XC8
- Motor Supply Voltage: 9 V
- Microcontroller Supply Voltage: 5 V

### Subsystem Functionality

The microcontroller controls the pump through the DRV8871 motor driver. The subsystem supports pump activation, shutdown, polarity reversal, and digital communication with the team's main control board.

### Team Communication

| Signal | PIC Pin | Function |
|---|---|---|
| CMD1 | RC2 | Command bit 1 |
| CMD0 | RC3 | Command bit 0 |
| GND | GND | Common ground |

The main control board sends 01 to start the pump and 00 to stop the pump.

### Hardware Verification

The MPLAB X project contains the firmware and MCC-generated configuration files for the pump control subsystem.

### Project Download

[Download Microcontroller Code (ZIP)](../Pump_Control_Verification.zip)
