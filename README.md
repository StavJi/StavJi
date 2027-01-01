<img src="img/foto.jpg" width="150" align="right" alt="Jiří Stavělík"/>

# Jiří Stavělík

**Firmware developer and hardware designer from the Olomouc area, Czech Republic**

I develop embedded devices from the schematic and PCB to the firmware. At work I develop firmware for STM32 microcontrollers and embedded Linux. At home it is audio electronics, nixie clocks and home automation.

[Website](https://stavji.github.io/StavJi/) · [Printables](https://www.printables.com/@Stavji_969817) · [Česky](README.cs.md)

## Featured projects

### Audio preamplifier

<a href="https://github.com/StavJi/PreAmpCtrl"><img src="img/preamp.jpg" width="70%" alt="Inside of the finished preamplifier"/></a>

A preamplifier with a relay attenuator. The control board, input selector and power supply are my own design:

| Repository | What it is |
|---|---|
| [PreAmpCtrl](https://github.com/StavJi/PreAmpCtrl) | Control board and its C++20 firmware for STM32F103: encoders, Apple Remote, sleep mode, logic tested on a PC |
| [input_selector](https://github.com/StavJi/input_selector) | Three-input stereo selector with a relay attenuator, 0 to -62 dB in 2 dB steps |
| [PreAmpPSU](https://github.com/StavJi/PreAmpPSU) | Mains power supply with a standby mode |

### Nixie clocks

| [ZM1080](https://github.com/StavJi/Nixie_Clock_ZM1080) | [Z574M](https://github.com/StavJi/Nixie_Clock_Z574M) | [IN-12](https://github.com/StavJi/Nixie_Clock_IN12) | [Single tube](https://github.com/StavJi/Nixie_Clock_SingleTube) |
|:---:|:---:|:---:|:---:|
| <img src="img/nixie_zm1080.jpg" alt="Nixie clock with ZM1080 tubes"/> | <img src="img/nixie_z574m.jpg" alt="Nixie clock with Z574M tubes"/> | <img src="img/nixie_in12.jpg" alt="Nixie clock with IN-12 tubes"/> | <img src="img/nixie_single.jpg" alt="Nixie clock with a single tube"/> |

The IN-12 clock runs C++17 firmware for ATmega328P, written without the Arduino libraries. The single-tube clock
has its own [Windows app](https://github.com/StavJi/Nixie_Clock_SW) in C#.

### More projects

| Project | What it is |
|---|---|
| [water_level_sensor](https://github.com/StavJi/water_level_sensor) | Water level sensor and pump control for garden irrigation, ESP32 with Ethernet |
| [can-parser](https://github.com/StavJi/can-parser) | Python application that decodes J1939 messages from CAN bus logs |
| [PlasickaKun](https://github.com/StavJi/PlasickaKun) | Ultrasonic marten repeller, C++ on STM32G031 |
| [AmpThermalProtection](https://github.com/StavJi/AmpThermalProtection) | Analog thermal protection for a car amplifier |
| [Lattice_DEV_kit](https://github.com/StavJi/Lattice_DEV_kit) | Development board for the Lattice MachXO2 |
| [esphome-nibe-gateway](https://github.com/StavJi/esphome-nibe-gateway) | ESPHome configuration connecting a NIBE heat pump to Home Assistant |

**Latest hardware work:** mainboard for a light show drone with five STM32 microcontrollers, RTK GPS, CAN, USB and
an SD card. I worked mainly on the hardware, the firmware is ArduPilot. The design is not public.

## Work experience

**Firmware Developer, URC Systems** · 2026 – present

- Firmware for small STM32 microcontrollers and embedded Linux

**Firmware Developer, VEIT Electronics** · 2020 – 2026

- Control system that keeps a stable environment while day-old chicks are transported: new units on the CAN bus,
  dual cooling and its control logic
- Poultry weighing systems: maintenance, new features, firmware update from a PC application, sorting chicks by weight
- Hardware and firmware for a chick sorting machine
- Technical specifications and coordination of development with an external company

**Software Test Engineer, Honeywell** · 2017 – 2019

- Automated test software for aerospace products, mainly satellite communication (SATCOM)
- Integration at the customer's site in Ottawa

**PLC Programmer (traineeship), SSI Schäfer** · 2014 – 2015

- Development of a storage system

## Education

**Brno University of Technology**, Automation and Measurement: master's degree (2017), bachelor's degree (2015)

## Skills

| | |
|---|---|
| **Languages** | C, C++, Python, basics of C# |
| **Firmware** | STM32, AVR, ESP32, FreeRTOS, embedded Linux, STM32CubeIDE, Atmel Studio |
| **Hardware** | schematics and PCB design in EAGLE and EasyEDA, work with an oscilloscope, generators and an audio analyzer |
| **Buses** | CAN, J1939, RS-485, RS-232, UART, SPI, I²C, 1-Wire, ARINC 429, AISG |
| **Tools** | Git, Bitbucket, Jira, Visual Studio |
| **Basics** | Fusion 360, SolidWorks; earlier also NI TestStand, LabVIEW and LabWindows/CVI |
| **Spoken** | Czech (native), English (good) |
