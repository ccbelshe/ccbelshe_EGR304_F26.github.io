# Power Budget

**Clay Belsher — Fill-A-Bot Pump Control**

## Final Design Overview

The power budget estimates the electrical requirements of the Fill-A-Bot pump control subsystem. The final hardware operates from a 9V DC power supply, which provides power to the pump and DRV8871 H-bridge motor driver. An L7805 voltage regulator supplies the 5V control electronics.

The purpose of this power budget is to estimate current consumption, supply requirements, power dissipation, and the thermal requirements of the voltage regulator.

The calculations include a 25% design margin to account for variations in component current consumption. The operating currents remain estimates, while functional operation using the 9V supply was demonstrated during hardware testing and team integration.

## Estimated Current Requirements

| Component | Assumed Current | Basis |
|---|---:|---|
| Water pump | 500mA | Estimated operating current; startup and stall current require measurement |
| PIC18F57Q43 Curiosity Nano | 100mA | Allowance for the complete development board |
| Debug LED | 5mA | Estimated LED operating current |
| Other control loads | 1mA | Allowance for signal inputs and supporting circuitry |
| L7805 operating current | 10mA | Regulator operating current allowance |
| DRV8871 motor driver | Not quantified separately | Additional driver losses require measurement |

## Power Budget Calculations

### 5V Control Supply

The microcontroller, debug LED, and supporting control circuitry operate from the regulated 5V supply.

Total control current:

100mA + 5mA + 1mA = **106mA**

With a 25% design margin:

106mA × 1.25 = **132.5mA**

Estimated control circuit power:

P = V × I

P = 5V × 0.106A

**P = 0.530W**

### 9V Main Supply

The 9V source supplies power to both the motor driver and the L7805 regulator.

Estimated regulator input current:

106mA + 10mA = **116mA**

Estimated total source current:

500mA + 116mA = **616mA**

With a 25% design margin:

616mA × 1.25 = **770mA**

The design margin provides additional capacity for variations in operating conditions. However, motor startup current, stall current, and additional DRV8871 power consumption must also be considered when determining the required supply rating.

### Estimated Input Power

The total estimated input power is calculated using:

P = V × I

P = 9V × 0.616A

**P = 5.544W**

Estimated input power with a 25% design margin:

P = 9V × 0.770A

**P = 6.930W**

### Estimated Motor Power

Using the estimated pump operating current:

P = 9V × 0.500A

**P = 4.500W**

The actual motor power depends on the voltage across the motor terminals, motor loading, and losses through the DRV8871.

### Voltage Regulator Heat Dissipation

The L7805 reduces the nominal 9V supply voltage to the regulated 5V control voltage.

Estimated regulator power dissipation:

P = (9V − 5V) × 0.106A + (9V × 0.010A)

P = 0.424W + 0.090W

**P = 0.514W**

The regulator converts excess electrical energy into heat. Using a 9V supply instead of the previously considered 12V supply reduces the estimated regulator heat dissipation.

Actual component temperature depends on the PCB layout, regulator package, ambient temperature, and operating conditions.

## Motor Driver Current Regulation

The DRV8871 H-bridge allows the microcontroller to control the polarity applied to the pump without supplying motor current directly through its GPIO pins.

The current regulation threshold is determined by the external ILIM resistor.

The installed current-limit resistor is 68kΩ.

I_TRIP = 64 / R_ILIM

I_TRIP = 64 / 68

**I_TRIP ≈ 0.94A**

This threshold provides motor current regulation. It does not represent the normal operating current of the pump or guarantee the maximum total supply current.

The estimated pump operating current of 500mA remains below this nominal current regulation threshold.

## Final Power Budget Summary

| Parameter | Estimated Value |
|---|---:|
| Main supply voltage | 9V |
| Control voltage | 5V |
| Pump operating current | 500mA |
| 5V control load | 106mA |
| 5V load with 25% margin | 132.5mA |
| Regulator operating current | 10mA |
| Regulator input current | 116mA |
| Total estimated source current | 616mA |
| Source current with 25% margin | 770mA |
| Estimated motor power | 4.500W |
| Estimated control circuit power | 0.530W |
| Estimated operating input power | 5.544W |
| Input power with 25% margin | 6.930W |
| Estimated regulator heat dissipation | 0.514W |
| Motor current regulation threshold | 0.94A |

## Power Distribution

The pump receives power from the motor supply through the DRV8871 H-bridge. Motor current does not pass through the L7805 voltage regulator or the microcontroller.

The L7805 provides regulated 5V power to the PIC18F57Q43 Curiosity Nano and supporting control circuitry.

Each Fill-A-Bot subsystem has its own power supply. The ribbon connector provides digital communication signals and a common ground reference between the individual control boards.

The ribbon connector does not distribute motor power between subsystems.

No battery or separate 3.3V supply is included in this subsystem power budget.

## Design Considerations

- The 9V supply provides power to the motor driver and voltage regulator.
- The DRV8871 prevents motor current from passing directly through the microcontroller GPIO pins.
- Current regulation helps limit excessive motor current.
- The bypass and bulk capacitors help stabilize the motor driver supply.
- Fuse protection helps protect the power input circuit.
- The common ground reference supports communication between the individual subsystems.
- The external power configuration of the Curiosity Nano must be considered when connecting external power and USB.

Motor startup demand and additional driver losses are not fully represented by the estimated operating current calculations.

## Hardware Verification

The assembled pump control PCB was tested using the final 9V power supply.

The regulated 5V supply and motor driver supply were checked during hardware troubleshooting.

The completed subsystem successfully controlled the pump during individual testing and integration with the other Fill-A-Bot subsystems.

The successful demonstration verified functional operation. However, a complete measurement of operating current, startup current, stall current, and regulator temperature was not performed as part of this power budget.

These measurements would improve the accuracy of future hardware revisions.

## Conclusion

The final power budget estimates an operating supply current of 616mA and an input power of approximately 5.544W.

Including a 25% design margin increases the estimated supply current requirement to 770mA before accounting for additional motor driver demand and startup conditions.

The estimated L7805 heat dissipation is 0.514W using the final 9V supply.

The pump control subsystem successfully operated during the final demonstration. Future revisions could improve the power budget by incorporating measured motor current, startup demand, and component temperatures.

## Spreadsheet Results

The following screenshots document the original 9V power budget calculations used during the design process.

The updated calculations above reflect the final operating voltage and retain the original estimated component current requirements.

![Power budget — loads and motor rail](CB_Power_Budget_1.png)

![Power budget — control rail and regulator input](CB_Power_Budget_2.png)

![Power budget — source total and heat](CB_Power_Budget_3.png)

## Downloadable Files

- [Download the editable Excel power budget](CB_Pump_Power_Budget.xlsx)
- [Download the Excel power budget ZIP](CB_Pump_Power_Budget.zip)
