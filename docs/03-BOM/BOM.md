---
title: Bill of Materials
tags:
  - Fill-A-Bot
  - Pump Control
  - EGR304
---

# Bill of Materials

## Overview

This is the final bill of materials for my Fill-A-Bot pump-control subsystem. It includes the components from my KiCad schematic, the parts required for the pump assembly, and the additional hardware used during development and testing.

Most of the basic components were available through lab stock or existing component supplies. The larger components and connectors were included in the original purchase requests.

The completed subsystem was manufactured, assembled, programmed, and successfully integrated with the other Fill-A-Bot subsystems.

## Complete Bill of Materials

| Reference | Component / Value | Design Qty | Original Purchase Qty | Source |
|---|---|---:|---:|---|
| C1 | 0.33 uF, 25V capacitor | 1 | 0 | Lab supplied |
| C2 | 0.1 uF, 16V capacitor | 1 | 0 | Lab supplied |
| C3 | 1 uF, 16V capacitor | 1 | 0 | Lab supplied |
| C4 | 0.1 uF, 16V capacitor | 1 | 0 | Lab supplied |
| C5 | 0.1 uF, 50V capacitor | 1 | 0 | Lab supplied |
| C6 | 47 uF, 25V capacitor | 1 | 0 | Lab supplied |
| D2 | Debug LED | 1 | 0 | Lab supplied |
| F1 | 1A slow-blow fuse | 1 | 3 | DigiKey |
| J1 | DC barrel jack | 1 | 1 | DigiKey |
| J2 | 2-pin pump connector | 1 | 1 | DigiKey |
| J3 | 2x4 ribbon header | 1 | 3 | DigiKey |
| J4 | 1x4 spare GPIO header | 1 | 0 | Lab stock |
| JP1 | 2-pin pump enable jumper | 1 | 0 | Lab stock |
| R1 | 68k ohm resistor | 1 | 0 | Lab supplied |
| R2 | 10k ohm resistor | 1 | 0 | Lab supplied |
| R3 | 1k ohm, 0.25W resistor | 1 | 0 | Lab supplied |
| R4 | 10k ohm, 0.25W resistor | 1 | 0 | Lab supplied |
| SW1 | Pushbutton switch | 1 | 0 | Lab supplied |
| TP1 | Test point | 1 | 0 | Lab supplied |
| TP2, TP3 | Test points | 2 | 0 | Lab supplied |
| U1 | L7805 5V voltage regulator | 1 | 0 | Lab stock |
| U2 | PIC18F57Q43 Curiosity Nano | 1 | 0 | Existing board; replacement required |
| U3 | DRV8871 H-bridge motor driver | 1 | 3 | DigiKey |

The original KiCad BOM contains 23 grouped entries representing 24 individual component instances.

The design quantity represents the number of components required for one PCB. The original purchase quantity includes components requested for assembly and available spares.

## Additional Pump Assembly Components

These components support the pump assembly, electrical connections, power distribution, and development process. They are listed separately because they are not all individual components in the KiCad schematic.

| Component | Quantity | Source | Notes |
|---|---:|---|---|
| Gikfun EK1912 R385 12V water pump kit | 1 | Amazon | $18.98 |
| 12V DC power adapter | 1 | Included with pump kit | Originally considered |
| 9V DC power adapter | 1 | Available supply | Final operating supply |
| Water tubing and fittings | 1 set | Included with pump kit | Fluid connections |
| Adafruit DRV8871 breakout board | 1 | DigiKey | Development and breadboard testing |
| 8-pin IDC ribbon sockets | 4 | DigiKey | Ribbon connections |
| 8-conductor ribbon cable | 5 feet | DigiKey | Team communication |
| 5x20 mm fuse holders | 2 | DigiKey | Original purchasing selection |

## Component Selection

### Microcontroller

The PIC18F57Q43 Curiosity Nano provides the control logic for the pump-control subsystem.

It receives digital signals from the other boards and sends the appropriate motor-control signals to the DRV8871 H-bridge.

The original Curiosity Nano was already available and did not require an initial purchase. During hardware development, the original board stopped functioning and required replacement.

After installing and programming the replacement microcontroller, the pump-control subsystem successfully operated during testing and team integration.

### Motor Driver

The DRV8871 H-bridge controls the pump motor and supports electrical polarity reversal.

The original MOSFET-based design was replaced with the H-bridge to satisfy the motor polarity reversal requirement.

Three DRV8871DDAR chips were included in the original DigiKey purchase request for PCB assembly and spares.

[DRV8871 Motor Driver - DigiKey](https://www.digikey.com/en/products/detail/texas-instruments/DRV8871DDAR/5639726)

The current-limit resistor is R1, which has a resistance of 68k ohms.

The nominal current regulation calculation is:

`I_TRIP = 64 / 68 = 0.94 A`

The installed resistor value was verified during hardware troubleshooting.

The calculated threshold represents the nominal motor current regulation setting rather than the measured operating current of the pump.

The DRV8871 successfully controlled the pump during hardware testing and final integration.

### Breadboard Testing

The DRV8871DDAR is a surface-mount component, so it cannot plug directly into a breadboard.

One Adafruit DRV8871 breakout board was included in the original DigiKey purchase request to support preliminary testing before PCB assembly.

The breakout board was intended to provide easier access to motor-control signals and power connections during development.

The final manufactured PCB uses the DRV8871DDAR surface-mount component.

### Fuse Protection

The board was designed with a 1A slow-blow fuse on the power input.

Three Littelfuse 0218001.MXP fuses and two fuse holders were included in the original DigiKey purchase request.

[1A Slow-Blow Fuse - DigiKey](https://www.digikey.com/en/products/detail/littelfuse-inc/0218001-MXP/777598)

During assembly, compatibility issues were encountered between the fuse and fuse holder.

Future hardware revisions should improve fuse-holder selection and input protection to simplify assembly and reduce the possibility of electrical damage.

Additional measurements of pump operating and startup current would help verify the appropriate fuse rating.

### Power Supply

The original pump-control subsystem design considered a 12V DC supply.

However, the completed hardware successfully operated using a 9V DC power supply.

The L7805 voltage regulator provides a regulated 5V supply for the microcontroller and supporting control circuitry.

The motor driver receives power from the nominal 9V supply, keeping the higher-current motor load separate from the regulated control supply.

Operating from 9V also reduces the estimated heat dissipation of the linear voltage regulator compared with the original 12V design.

Additional calculations are included in the Power Budget section.

### Pump

The selected pump is the Gikfun EK1912 R385 12V diaphragm water pump kit.

The kit includes the pump, power adapter, and tubing needed for the fluid dispensing system.

- Vendor: Amazon
- Quantity: 1
- Original price: $18.98
- Rated voltage: 12V
- Final demonstrated supply voltage: 9V

[Gikfun EK1912 Pump Kit - Amazon](https://www.amazon.com/dp/B07DW4WRV8)

Although the pump is rated for 12V operation, successful pump operation was demonstrated using the final 9V system supply.

The pump was connected to the output of the DRV8871 motor driver.

### Team Communication

The subsystem uses an eight-pin ribbon connector for communication with the other Fill-A-Bot boards.

The team interface assigns the following connections:

- Pins 1-5: Digital signals
- Pins 6-7: Analog signals
- Pin 8: Common ground

Each board has its own power input. The boards communicate through direct pin-to-pin signals rather than I2C or UART.

The intended motor-control commands are:

- 00 = Stop
- 01 = Forward / Start
- 10 = Reserved / Stop
- 11 = Reverse

During final integration, the primary operating requirement was starting and stopping the pump in response to the main controller.

The ribbon connector provided the communication signals and shared ground reference required for successful integration.

## Purchasing Summary

The original components that were not available through lab stock were included in two purchase requests.

**DigiKey:** DRV8871 motor drivers, one Adafruit DRV8871 breakout board, fuses, fuse holders, power connector, pump connector, and ribbon cable components.

**Amazon:** Gikfun EK1912 R385 12V pump kit, including the power adapter and tubing.

| Vendor | Original Estimated Cost |
|---|---:|
| DigiKey | $42.18 |
| Amazon | $18.98 |
| **Total** | **$61.16** |

The original purchasing estimate does not include taxes, shipping, replacement microcontrollers, or additional components obtained during hardware development.

## Assembly and Component Changes

Several component-related issues were encountered during assembly and testing.

- Additional passive components were obtained during PCB assembly.
- Fuse-holder compatibility required further investigation.
- The original Curiosity Nano required replacement.
- The debug LED circuit experienced reliability issues.
- The final operating supply was changed from the originally considered 12V supply to 9V.

These experiences helped identify improvements for future hardware revisions.

The primary circuit architecture remained based on the PIC18F57Q43 Curiosity Nano, DRV8871 motor driver, and L7805 voltage regulator.

## Testing and Verification

Following PCB assembly, electrical and functional checks were performed to verify the operation of the pump-control subsystem.

| Verification Item | Result |
|---|---|
| Nominal 9V motor supply | Verified |
| Regulated 5V control supply | Verified |
| Ground continuity | Verified |
| Ribbon connector continuity | Verified |
| 68k ohm current-limit resistor | Verified |
| Microcontroller programming | Successful |
| Pump operation | Successful |
| Team communication | Successful |
| Final system integration | Successful |

The completed subsystem successfully controlled the pump during individual hardware testing and the final team demonstration.

Additional measurements of motor operating current, startup current, and regulator temperature would improve future component selection and power-budget accuracy.

## Future Component Improvements

Future revisions of the pump-control board should consider:

- Improved input voltage protection.
- A more suitable fuse and fuse-holder combination.
- Improved LED current-limiting circuitry.
- More accessible test points.
- Additional motor current monitoring.
- Improved mechanical mounting and connector placement.

These improvements are discussed further in the Hardware V2.0 section.

## Conclusion

The final component selections allowed the pump-control subsystem to successfully perform its primary function within the Fill-A-Bot system.

The completed design integrated motor control, voltage regulation, digital communication, and hardware debugging features onto a single manufactured PCB.

The development and assembly process also identified several opportunities to improve component reliability, electrical protection, and ease of assembly in future revisions.

## Project Information

**Project:** Fill-A-Bot

**Course:** EGR304 - Fall 2026

**Subsystem:** Pump Control

**Student:** Clay Belsher

The component list is based on the original KiCad schematic and the additional components required for pump assembly, development, and testing.
