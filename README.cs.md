<img src="img/foto.jpg" width="150" align="right" alt="Jiří Stavělík"/>

# Jiří Stavělík

**Vývojář firmwaru a návrhář hardwaru z Olomoucka**

Vyvíjím elektronická zařízení od schématu a desky až po firmware. V práci dělám firmware pro mikrokontroléry STM32 a embedded Linux, doma audio elektroniku, digitronové hodiny a domácí automatizaci.

[Web](https://stavji.github.io/StavJi/cs.html) · [Printables](https://www.printables.com/@Stavji_969817) · [English](README.md)

## Vybrané projekty

### Audio předzesilovač

<a href="https://github.com/StavJi/PreAmpCtrl"><img src="img/preamp.jpg" width="70%" alt="Vnitřek hotového předzesilovače"/></a>

Předzesilovač s reléovým atenuátorem. Řídicí deska, přepínač vstupů a zdroj jsou můj vlastní návrh:

| Repozitář | Co to je |
|---|---|
| [PreAmpCtrl](https://github.com/StavJi/PreAmpCtrl) | Řídicí deska a její firmware v C++20 pro STM32F103: enkodéry, Apple Remote, režim spánku, logika testovaná na PC |
| [input_selector](https://github.com/StavJi/input_selector) | Stereofonní přepínač tří vstupů s reléovým atenuátorem, 0 až -62 dB po 2 dB |
| [PreAmpPSU](https://github.com/StavJi/PreAmpPSU) | Síťový zdroj s pohotovostním režimem |

### Digitronové hodiny

| [ZM1080](https://github.com/StavJi/Nixie_Clock_ZM1080) | [Z574M](https://github.com/StavJi/Nixie_Clock_Z574M) | [IN-12](https://github.com/StavJi/Nixie_Clock_IN12) | [Jedna digitronka](https://github.com/StavJi/Nixie_Clock_SingleTube) |
|:---:|:---:|:---:|:---:|
| <img src="img/nixie_zm1080.jpg" alt="Hodiny s digitronkami ZM1080"/> | <img src="img/nixie_z574m.jpg" alt="Hodiny s digitronkami Z574M"/> | <img src="img/nixie_in12.jpg" alt="Hodiny s digitronkami IN-12"/> | <img src="img/nixie_single.jpg" alt="Hodiny s jednou digitronkou"/> |

Hodiny s IN-12 mají firmware v C++17 pro ATmega328P, napsaný bez knihoven Arduino. K hodinám s jednou digitronkou
patří [aplikace pro Windows](https://github.com/StavJi/Nixie_Clock_SW) v C#.

### Další projekty

| Projekt | Co to je |
|---|---|
| [water_level_sensor](https://github.com/StavJi/water_level_sensor) | Snímač hladiny vody a ovládání čerpadla pro závlahu, ESP32 s ethernetem |
| [can-parser](https://github.com/StavJi/can-parser) | Aplikace v Pythonu, která dekóduje zprávy J1939 ze záznamů sběrnice CAN |
| [PlasickaKun](https://github.com/StavJi/PlasickaKun) | Ultrazvuková plašička kun, C++ na STM32G031 |
| [AmpThermalProtection](https://github.com/StavJi/AmpThermalProtection) | Analogová teplotní ochrana autozesilovače |
| [Lattice_DEV_kit](https://github.com/StavJi/Lattice_DEV_kit) | Vývojová deska s obvodem Lattice MachXO2 |
| [esphome-nibe-gateway](https://github.com/StavJi/esphome-nibe-gateway) | Konfigurace ESPHome, která připojí tepelné čerpadlo NIBE k Home Assistantu |

**Poslední hardwarová práce:** základní deska dronu pro světelné show s pěti mikrokontroléry STM32, RTK GPS, CAN, USB
a SD kartou. Dělal jsem hlavně hardware, firmware je ArduPilot. Návrh není veřejný.

## Pracovní zkušenosti

**Vývojář firmwaru, URC Systems** · 2026 – dosud

- Firmware pro malé mikrokontroléry STM32 i embedded Linux

**Vývojář firmwaru, VEIT Electronics** · 2020 – 2026

- Řídicí systém, který udržuje stabilní prostředí při přepravě jednodenních kuřat: nové jednotky na sběrnici CAN,
  dvojité chlazení a jeho řízení
- Systémy pro vážení drůbeže: údržba, nové funkce, aktualizace firmwaru z aplikace na PC, třídění kuřat podle hmotnosti
- Hardware a firmware pro stroj na třídění kuřat
- Technické zadání a koordinace vývoje s externí firmou

**Software Test Engineer, Honeywell** · 2017 – 2019

- Automatizovaný testovací software pro letecké produkty, hlavně satelitní komunikaci (SATCOM)
- Integrace přímo u zákazníka v Ottawě

**Programátor PLC (stáž), SSI Schäfer** · 2014 – 2015

- Vývoj skladového systému

## Vzdělání

**Vysoké učení technické v Brně**, automatizační a měřicí technika: magisterský titul (2017), bakalářský titul (2015)

## Dovednosti

| | |
|---|---|
| **Programování** | C, C++, Python, základy C# |
| **Firmware** | STM32, AVR, ESP32, FreeRTOS, embedded Linux, STM32CubeIDE, Atmel Studio |
| **Hardware** | schémata a návrh desek v EAGLE a EasyEDA, práce s osciloskopem, generátory a audio analyzátorem |
| **Sběrnice** | CAN, J1939, RS-485, RS-232, UART, SPI, I²C, 1-Wire, ARINC 429, AISG |
| **Nástroje** | Git, Bitbucket, Jira, Visual Studio |
| **Základy** | Fusion 360, SolidWorks; dříve i NI TestStand, LabVIEW a LabWindows/CVI |
| **Jazyky** | čeština (rodilý mluvčí), angličtina (dobrá) |
