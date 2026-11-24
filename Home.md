
# UNIT SmartHome Kit

The **UNIT SmartHome Kit** is an educational platform designed to teach embedded electronics and programming through the assembly of a fully functional smart home model.

Built around the **UNIT DualMCU ONE** — a carrier board that combines an **ESP32** and an **RP2040** on a single PCB — the kit guides you through assembling a laser-cut MDF structure, wiring up real sensors and actuators, and bringing the house to life with PWM control, I2C communication, and a companion mobile app.

SmartHome can run fully connected through the app over WiFi, or completely stand-alone in **Offline mode**, where all automation logic runs locally on the RP2040 with no network required.

<div align="center">
    <a href="#"><img src="https://img.shields.io/badge/version-1.1.1-blue.svg" alt="Version"></a>
    <a href="#"><img src="https://img.shields.io/badge/language-C%2FC%2B%2B-lightgrey.svg" alt="Language"></a>
    <a href="#"><img src="https://img.shields.io/badge/app-Android-3DDC84.svg" alt="Android App"></a>
    <a href="#"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License"></a>
    <br>
</div>

<div align="center">
  <img src="./assets/General/smarthome_isometric.png" width="420px" alt="UNIT SmartHome Kit">
</div>

## Project Resources

- Main code repository: [UNIT-Electronics-MX/unit_kit_smarthome](https://github.com/UNIT-Electronics-MX/unit_kit_smarthome)
- Hardware files: [hardware](https://github.com/UNIT-Electronics-MX/unit_kit_smarthome/tree/main/hardware)
- Firmware (ESP32 / RP2040): [software](https://github.com/UNIT-Electronics-MX/unit_kit_smarthome/tree/main/software)

## Overview

<div align="center">

| Feature | Description |
|:---|:---|
| Type | Educational Smart Home kit |
| Model | UNIT SmartHome v1.1.1 |
| Brand | UNIT Electronics |
| Development board | UNIT DualMCU ONE (ESP32 + RP2040) |
| Power supply | 12V 2A, barrel jack |
| Connectivity | USB-C (programming), Qwiic (I2C), WiFi (app control) |
| Assembled dimensions | 18 x 15 x 19 cm |
| Packaging dimensions | 27 x 17 x 15 cm |
| Development IDEs | Arduino IDE, MicroPython, CircuitPython, Raspberry Pi C/C++ SDK |
| Estimated build time | ~4 hours assembly + ~1 hour setup |

</div>

## Features

- Laser-cut MDF structure with an acrylic roof/floor and a handful of 3D-printed brackets
- Dual-microcontroller carrier board (ESP32 + RP2040): **UNIT DualMCU ONE**
- 10 sensors: flame, rain, temperature & humidity, ambient light, RFID, IR remote, capacitive button, rotary encoder, PIR motion
- Actuators: servo-driven door, DC fan motor, passive buzzer, OLED display, and 3 addressable Neopixels
- I2C sensor/actuator expansion through a Qwiic Hub and a PCA9685 PWM driver
- Self-hosted WiFi provisioning portal — no hardcoded network credentials
- Companion Android app for live sensor readings and actuator control
- Fully autonomous **Offline mode** with on-board automation rules (no app or WiFi needed)
- Compatible with Arduino IDE, MicroPython, CircuitPython, and the Raspberry Pi C/C++ SDK

# System Architecture

SmartHome is organized around a central carrier board that fans out to the sensors and actuators through a standard sensor shield and a Qwiic/I2C bus.

Main subsystems include:

<div align="center">

| Module | Function |
|:---|:---|
| UNIT DualMCU ONE (ESP32 + RP2040) | Main controller — WiFi/app connectivity and firmware upload runs on the ESP32; sensor polling, actuator control and the OLED menu run on the RP2040 |
| Sensor Shield V5 | Breaks out the digital/analog sensors and actuators to the DualMCU ONE |
| UNIT Hub I2C QW/ST | Qwiic hub distributing the I2C bus to the OLED display, the temperature/humidity sensor and the DualMCU ONE |
| PCA9685 | 16-channel PWM driver powering the door servo and the Neopixels |
| MX1508 H-Bridge | Drives the DC fan motor |
| 12V 2A power adapter | Main power source for the assembled house |

</div>

<div align="center">
  <img src="assets\assembly_animation.gif" width="320px" alt="UNIT SmartHome assembled">
  <p><i>SmartHome structure, fully assembled and closed</i></p>
</div>

See **[2. Components](2.-Components.md)** for the full bill of materials, **[3. How to Build It](3.-How-to-Build-It.md)** for the assembly guide, and **[5. Getting Started](5.-Getting_Started.md)** for firmware upload, app pairing, and Offline mode.

> **Note:** The firmware and connections shown in this guide are a reference configuration. You can develop your own code and modify the connections to suit your needs, always verifying the polarity and voltage levels of each module before powering on.

## License

All hardware and documentation in this project are licensed under the **MIT License**.
Please refer to [`LICENSE`](https://github.com/UNIT-Electronics-MX/unit_kit_smarthome/blob/main/LICENSE) for full terms.

<div align="center">
  <sub>Made by <a href="https://uelectronics.com">UNIT Electronics</a></sub>
</div>
