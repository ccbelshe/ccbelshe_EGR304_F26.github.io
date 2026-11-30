
---
title: Individual Block Diagram
tags:
- Block Diagram
- Pump Control
---

## Overview

My subsystem controls the Fill-A-Bot water pump using a PIC18F57Q43 Curiosity Nano and a DRV8871 H-bridge motor driver.

The main control board sends two digital command signals through the 8-pin ribbon connector. The microcontroller reads these signals and controls the motor driver through RD6 and RD7.

The board is powered locally through a 9 V DC barrel jack. The L7805 voltage regulator provides 5 V to the microcontroller, while the DRV8871 uses the 9 V motor supply.

## Individual Block Diagram

![Fill-A-Bot Pump Control Block Diagram](clays%20diagram.drawio%281%29.png)

## Connections

| Connection | Purpose |
|---|---|
| Ribbon pin 1 - RC2 | CMD1 digital input |
| Ribbon pin 2 - RC3 | CMD0 digital input |
| Ribbon pin 8 - GND | Common ground between boards |
| L7805 output - VTG | Regulated 5 V supply |
| RD7 - IN1 | Motor driver control |
| RD6 - IN2 | Motor driver control |
| JP1 - RA2 | Active-low pump enable |
| DRV8871 OUT1 and OUT2 | Pump motor connections |
| 9 V - VM | Motor driver power supply |

## Team Command Logic

| CMD1 | CMD0 | Pump Function |
|---|---|---|
| 0 | 0 | Stop |
| 0 | 1 | Forward |
| 1 | 0 | Stop |
| 1 | 1 | Stop |

## Design Decisions

The DRV8871 H-bridge replaces the original MOSFET design to allow bidirectional motor control.

A 68 kΩ current-limit resistor sets the approximate motor driver current limit to 0.94 A.

The pump uses a separate motor power path because it requires more current than the microcontroller can supply directly. All control and motor grounds share a common reference.

Power is not supplied through the team ribbon connector.

Manual forward and reverse operation were included for individual subsystem verification. Team communication uses 01 to start the pump and 00 to stop it.
