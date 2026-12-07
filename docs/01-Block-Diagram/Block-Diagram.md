---
title: Individual Block Diagram
tags:
  - Block Diagram
  - Pump Control
  - Fill-A-Bot
---

# Individual Block Diagram

## Overview

My subsystem controls the water pump for Fill-A-Bot. The main controller decides when dispensing should start and stop. It sends that command to my board through the eight-pin ribbon connector. My PIC18F57Q43 Curiosity Nano reads the command and drives the pump through a DRV8871 H-bridge.

My board receives power through its own 9 V DC barrel jack. The 9 V supply powers the motor driver, and an L7805 regulator supplies 5 V to the control electronics. The ribbon cable carries the command signals and a common ground reference.

## Final Individual Block Diagram

![Final Fill-A-Bot pump-control block diagram](clays%20diagram.drawio%281%29.png)

## How Each Block Supports the Product Requirements

| Functional block | Role in the final design | Product requirement it supports |
|---|---|---|
| 9 V barrel jack and input fuse | The barrel jack supplies the pump board independently. The fuse provides overcurrent protection on the input. | Each subsystem can be powered and tested individually, and motor current stays on the pump board. |
| L7805 voltage regulator | Converts the 9 V input to 5 V for the Curiosity Nano and control circuitry. | The controller has a regulated supply while the motor runs from the 9 V rail. |
| Eight-pin ribbon connector | Carries two digital command signals from the main controller and provides a common ground between boards. | The main controller can coordinate pumping with the scale and flow-sensing subsystems. |
| PIC18F57Q43 Curiosity Nano | Reads the command bits and the pump-enable jumper, then sets the two motor-driver inputs. | The dispenser can start automatically, stop at the selected target, and respond to the user's stop command. |
| DRV8871 H-bridge | Switches motor current and sets the polarity across the pump terminals. | The board can drive the pump during dispensing and demonstrate electrical polarity reversal during subsystem testing. |
| Water pump | Moves water from the reservoir through the tubing to the receiving container. | The system physically dispenses the selected amount of water. |
| Pushbutton, debug LED, test points, and spare GPIO header | Provide access to local controls, status, supply voltages, and signals during troubleshooting. | The pump board can be tested before connecting it to the rest of the system. |

## Final Connections

| Connection | Function |
|---|---|
| J1 barrel jack to the motor supply | Provides the nominal 9 V input. |
| L7805 output to VTG | Provides regulated 5 V to the Curiosity Nano. |
| J3 ribbon pins 1 and 2 | Carry the two command signals from the main board. The final pump firmware reads RC3 as the high bit and RC2 as the low bit. |
| J3 ribbon pin 8 | Provides the common ground reference between boards. |
| JP1 to RA2 | Enables pump operation when the jumper pulls RA2 low. |
| RD7 to IN1 and RD6 to IN2 | Carry the PIC's control outputs to the DRV8871. |
| DRV8871 OUT1 and OUT2 to J2 | Apply the selected polarity across the pump motor. |

## Final Team Command Logic

The table shows automatic operation with JP1 installed and the local test button released.

| High bit (RC3) | Low bit (RC2) | Pump response |
|---|---|---|
| 0 | 0 | Stop |
| 0 | 1 | Run forward |
| 1 | 0 | Stop |
| 1 | 1 | Stop |

During a fill, the main controller sends `01` to start the pump. When the scale reports that the target has been reached, the main controller sends `00` to stop it. Removing JP1 disables the pump for every command.

I also included a manual test mode. With the team command at `00` and JP1 installed, the local pushbutton can run the pump. The Nano button selects motor polarity while the pump is stopped. This let me check forward and reverse polarity independently of the team's dispensing sequence.

## Design Decisions

I originally planned to use a single MOSFET to switch the pump on and off. I changed to the DRV8871 because the subsystem also needed to demonstrate reversed voltage across the motor terminals. The H-bridge lets the PIC control both motor polarity and on/off operation using RD6 and RD7.

I used a 68 kΩ resistor at R1 to set the DRV8871's nominal current-regulation threshold. Using the design equation, 64 divided by 68 gives approximately 0.94 A. This is the calculated driver setting. The pump's actual operating current depends on the load.

The motor receives power through the DRV8871 from the 9 V supply. This keeps motor current out of the PIC pins, the 5 V regulator, and the team ribbon cable. A shared ground gives both boards a reference for reading the command signals.

## Hardware Verification

During bench testing, I measured 9 V at the motor supply and 5 V at VTG. I checked continuity through the ribbon connector and measured 68 kΩ across R1. After installing and programming the replacement Curiosity Nano, I ran the pump with water.

During the final team demonstration, the main controller started the pump and stopped it when the scale reported that the target had been reached. This verified the complete control path from the team's dispensing command through my board to the pump.

## Downloadable Design Files

- [Download the final Draw.io block diagram source ZIP](Clays-block-diagram-source.zip)
