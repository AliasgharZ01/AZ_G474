# AZ_G474 — STM32G474 Development Header Board

\<p align="center">
&#x20; \<img src="Images/AZ_G474_top-view\.jpg" width="600" alt="AZ_G474 Top View">
\</p>

\<p align="center">
&#x20; \<b>Compact STM32G474 Development Board\</b>
&#x20; \<br>
&#x20; Hardware Design | Schematic | Datasheet | Documentation
\</p>

\<p align="center">
&#x20; \<a href="[https://lionelectronic.ir/products/7206-AZ_G474](https://lionelectronic.ir/products/7206-AZ_G474)">Product Page\</a> •
&#x20; \<a href="[https://github.com/AliasgharZ01/AZ_G474](https://github.com/AliasgharZ01/AZ_G474)">GitHub Repository\</a>
\</p>

---

## Overview

**AZ_G474 (AH_G474)** is a compact development header board based on the **STM32G474RBT6** microcontroller from STMicroelectronics.

Designed for embedded development, prototyping, and control applications, the board provides convenient access to MCU peripherals and GPIO pins in a compact form factor.

The board features USB Type-C connectivity, SWD programming and debugging, RTC backup support, and two GPIO headers for interfacing with external circuits and modules.

## Key Features

- **Microcontroller:** STM32G474RBT6
- **CPU Core:** Arm Cortex-M4, up to 170 MHz
- **Flash Memory:** 128 KB
- **SRAM:** 128 KB
- **Main Clock:** 16 MHz crystal
- **RTC Clock:** 32.768 kHz crystal
- **USB Interface:** USB Type-C, USB 2.0 Full-Speed
- **Power Input:** 5 V via USB Type-C
- **Programming & Debugging:** SWD interface via 3-pin XH connector
- **GPIO Access:** 43 GPIO pins
- **Headers:** Two 25-pin headers (J3 and J4), 2.54 mm pitch
- **Communication Interfaces:** UART, SPI, I²C, FDCAN
- **Analog Peripherals:** ADC and DAC
- **Timer Features:** Advanced timers and PWM
- **RTC Backup:** On-board CR1220 battery holder connected to VBAT
- **Voltage Regulator:** AP2120N3.3
- **User Interface:** NRST push-button, BOOT jumper, PC13 user LED and POWER LED
- **Board Dimensions:** 65 × 26 mm

## Board Gallery

\<p align="center">   \<img src="Images/AZ_G474_top-view\.jpg" width="48%" alt="AZ_G474 Top View">   \<img src="Images/AZ_G474_back-view\.jpg" width="48%" alt="AZ_G474 Back View"> \</p>

\<p align="center">   \<img src="Images/AZ_G474_mcu-closeup.jpg" width="48%" alt="AZ_G474 MCU Close-up">   \<img src="Images/AZ_G474_packaged.jpg" width="48%" alt="AZ_G474 Packaged"> \</p>

## Power Supply

The board is powered through its USB Type-C connector using a 5 V supply. An AP2120N3.3 voltage regulator provides the 3.3 V rail required by the microcontroller and associated circuitry.

| Parameter             | Specification |
| --------------------- | ------------- |
| Input Voltage         | 5 V           |
| Input Connector       | USB Type-C    |
| Regulator             | AP2120N3.3    |
| Output Voltage        | 3.3 V         |
| Maximum External Load | 50 mA         |

**Important:** The total external load drawn from the board's 3.3 V rail must not exceed 50 mA.

## Programming & Debugging

Firmware programming and debugging are supported through the SWD interface.

- SWD connector: 3-pin XH
- Supported interface: Serial Wire Debug (SWD)

## RTC Backup

An on-board CR1220 coin-cell battery holder provides backup power to the MCU's VBAT domain, supporting RTC operation when the main power supply is disconnected.

## Repository Structure

| Directory      | Description                            |
| -------------- | -------------------------------------- |
| `Datasheet/`   | Technical datasheets and documentation |
| `Schematic/`   | Circuit schematic files                |
| `User Manual/` | User manual and operating instructions |
| `Images/`      | Board photographs and product images   |

## Applications

AZ_G474 is suitable for:

- Embedded systems development
- Industrial and automation control
- Electronic prototyping
- Motor control applications
- Analog and digital signal processing
- Communication interface development
- General-purpose STM32 development

## Important Notes

1. Supply the board with 5 V through the USB Type-C connector.
2. Do not exceed the specified 50 mA external load on the 3.3 V rail.
3. Use the SWD interface for firmware programming and debugging.
4. The CR1220 battery is intended for RTC backup through VBAT.

## Product Information

For product details and purchasing information, visit:

[**AZ_G474 — Lion Electronic**](https://lionelectronic.ir/products/7206-AZ_G474)

## License

This project is released under the **MIT License**.

See the [LICENSE](LICENSE) file for details.
