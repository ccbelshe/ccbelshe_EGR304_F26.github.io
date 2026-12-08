# Hardware V2.0

## Overview

The first version of the Fill-A-Bot pump control board successfully controlled the pump and communicated with the other subsystems during the final demonstration. Although the board was functional, several improvements could be made to increase reliability, simplify assembly, and improve overall performance.

## Proposed Hardware Improvements

### Power Protection

One of the biggest improvements would be better power protection for the PIC18F57Q43 Curiosity Nano. During development, the original microcontroller stopped functioning and had to be replaced. A future revision would include improved voltage protection, reverse polarity protection, and a more suitable fuse holder.

### PCB Layout and Assembly

The next PCB revision would provide additional spacing between components to make soldering and troubleshooting easier. Larger and more accessible test points would also allow voltage and logic signals to be measured more efficiently during testing.

On my [pump-control schematic](../04-Schematic/schematic.md), F1 is the input fuse. The fuse holder I had did not fit the PCB footprint, so I wired it off the board. For V2.0, I would print the footprint at actual size and check it against the holder before ordering the PCB. I would also route the 5 V output from U1 directly to the VTG pin on U2 so the board no longer needs the jumper I added during testing.

### LED Status Indicator

The onboard LED indicator experienced reliability issues during development. A future design would improve the LED circuit by verifying the current-limiting resistor value and ensuring that the LED operates within the microcontroller's output current limits.

### Pump Control

The DRV8871 motor driver would remain in the design because it successfully controlled the pump. Future improvements could include current monitoring and additional protection against unexpected motor loading.

### Mechanical Integration

The next version would include improved PCB mounting, cable management, and physical separation between the electronics and liquid reservoir. This would improve safety, durability, and ease of maintenance.

## Conclusion

The original pump control board successfully met its primary functional requirements. These proposed improvements would make Hardware V2.0 more reliable, easier to manufacture, and easier to troubleshoot while maintaining compatibility with the other Fill-A-Bot subsystems.
