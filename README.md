# TI MSPM0 Custom Development Board

A custom **TI MSPM0 microcontroller development board** designed from schematic to PCB using **KiCad**.

The board integrates USB-C connectivity, USB-to-UART communication, SWD programming/debugging, regulated power rails, an accelerometer interface, and GPIO expansion into a compact custom PCB.

## PCB Preview

![TI MSPM0 3D PCB](Images/PCB_3D_View.png)

## Project Overview

This project demonstrates the complete PCB design workflow for a custom microcontroller development board, including:

* Schematic design
* Component selection
* Custom symbol/footprint integration
* Power supply design
* USB-C interface
* USB-to-UART communication
* Microcontroller programming/debugging
* Sensor interface
* PCB placement and routing
* 3D PCB visualization
* Design-rule verification

## Main Features

### Microcontroller

* TI MSPM0 microcontroller
* GPIO access for external peripherals
* SWD programming and debugging interface
* Reset circuitry
* External clock/crystal circuitry
* Local decoupling capacitors

### USB Interface

The board includes a USB-C connector for power and USB connectivity.

A **CH340E USB-to-UART converter** is included to provide serial communication between the USB interface and the MSPM0 microcontroller.

### Power Supply

The board contains a regulated **3.3 V power rail** for the digital circuitry.

The design also includes additional power filtering and a **1.35 V rail** for the required circuitry.

### Sensor Interface

An accelerometer is integrated into the design and connected to the MSPM0 through a digital interface.

This allows the board to be extended toward motion-sensing and embedded-control applications.

### Programming and Debugging

A dedicated **SWD header** is provided for programming and debugging the MSPM0 microcontroller.

## Hardware Architecture

```text
             USB-C
               │
       ┌───────┴────────┐
       │                │
       │    Power       │
       │   Regulation  │
       │                │
       └───────┬────────┘
               │
             +3.3V
               │
        ┌──────┴───────┐
        │              │
        │   MSPM0 MCU  │
        │              │
        └──┬───────┬───┘
           │       │
       SWD │       │ UART
           │       │
      ┌────┘       └──────┐
      │                   │
   SWD Header          CH340E
                          │
                        USB-C

           MSPM0
             │
             │
       Accelerometer
```

## Design Files

The repository contains the KiCad hardware design files:

```text
KiCad/
├── TI MSPMO.kicad_pro
├── TI MSPMO.kicad_sch
├── TI MSPMO.kicad_pcb
├── TI MSPMO.kicad_dru
├── MSPM0.kicad_sym
└── sym-lib-table
```

## Schematic

![Schematic](Images/Schematic.png)

The schematic contains the MSPM0 microcontroller, USB-C interface, CH340E USB-to-UART converter, power regulation, SWD interface, accelerometer, clock circuitry, reset circuitry, and supporting passive components.

## PCB Layout

![PCB Layout](Images/PCB_Layout.png)

The PCB was designed with dedicated attention to:

* Component placement
* Power routing
* Ground connections
* Signal routing
* Decoupling capacitor placement
* USB connectivity
* MCU and sensor placement
* Mechanical mounting

## 3D PCB View

![3D PCB View](Images/PCB_3D_View.png)

The KiCad 3D Viewer was used to verify component placement and the overall mechanical appearance of the PCB.

## Tools Used

| Tool                    | Purpose                  |
| ----------------------- | ------------------------ |
| KiCad                   | Schematic and PCB design |
| KiCad 3D Viewer         | PCB visualization        |
| Texas Instruments MSPM0 | Main microcontroller     |
| CH340E                  | USB-to-UART interface    |

## Project Status

**Schematic:** Designed

**PCB Layout:** Designed

**3D Model:** Verified in KiCad

**Manufacturing:** Not yet documented

**Hardware Testing:** To be updated after PCB fabrication

## Future Improvements

* Complete final DRC verification
* Fabricate and assemble the PCB
* Test all power rails
* Verify USB communication
* Test SWD programming
* Validate UART communication
* Test accelerometer functionality
* Develop MSPM0 firmware
* Add application-specific peripherals
* Document hardware test results

## Disclaimer

This project is intended for educational, prototyping, and embedded-system development purposes.

Always verify the schematic, PCB layout, component specifications, electrical rules, and manufacturing outputs before fabricating the board.

## Author

**Shubham Kushwaha**

B.Tech Student | Electronics & Embedded Systems | PCB Design
