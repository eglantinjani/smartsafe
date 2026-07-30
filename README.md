English | [Italiano](README.it.md)

# SmartSafe

Bluetooth safe on STM32: it opens with a code sent from the phone and wakes up only when someone walks up to it.

![C](https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=stmicroelectronics&logoColor=white)
![Bluetooth LE](https://img.shields.io/badge/Bluetooth%20LE-0082FC?logo=bluetooth&logoColor=white)
![Event Driven](https://img.shields.io/badge/Event%20Driven-555555)
![Low Power](https://img.shields.io/badge/Low%20Power-555555)

**Authors:** Eglantin Jani ([@eglantinjani](https://github.com/eglantinjani))

**Period:** July 2026

## Context

Project developed for the **Digital Programmable Systems** course.

## Demo

![All components wired on the safe door](docs/images/collegato.jpg)

<p>
  <img src="docs/images/prototipo.jpg" width="45%" alt="Prototype">
  <img src="docs/images/dentro.jpg" width="45%" alt="Inside the safe">
</p>

## Features

- Opens with a code sent over Bluetooth Low Energy
- Wakes up the display and Bluetooth when someone is within 70 cm
- Stays in low power STOP mode when nobody is around
- Shows the safe status and the distance on the display
- Event driven firmware built on the ST Sequencer and virtual timers

## Hardware

- ST NUCLEO-WB09KE board
- HC-SR04 ultrasonic sensor with a 1 kΩ / 2 kΩ voltage divider on ECHO
- SG90 servo motor
- 16x2 LCD with PCF8574 I2C adapter
- Breadboard, resistors and jumper wires

<p>
  <img src="docs/images/scheda.jpg" width="32%" alt="NUCLEO-WB09KE board">
  <img src="docs/images/servo.jpg" width="24%" alt="SG90 servo">
  <img src="docs/images/breadboard.jpg" width="40%" alt="Breadboard wiring">
</p>

![Voltage divider](docs/images/partitore.png)

## Pinout

| Pin | Function | Component |
|---|---|---|
| PA9 | TIM17_CH1 PWM | Servo |
| PA8 | GPIO output | HC-SR04 TRIG |
| PA11 | GPIO input | HC-SR04 ECHO through divider |
| PB6 | I2C1_SCL | LCD |
| PB7 | I2C1_SDA | LCD |
| PA0 | GPIO input | Button B1 |
| PB5 | GPIO input | Button B2 |

![Pinout](docs/images/pinout.png)

## Installation

This repository contains only the files changed from the ST example. Requirements: STM32CubeIDE and the STM32CubeWB0 V1.5.0 package.

1. Copy the example `Projects/NUCLEO-WB09KE/Applications/BLE/BLE_p2pServer` from the STM32CubeWB0 package.
2. In CubeMX enable I2C1 on PB6/PB7, TIM2 with prescaler 63, TIM17 PWM on PA9 with prescaler 63, and GPIO PA8 output and PA11 input.
3. In the BLE service set the `PIN_C` characteristic to 20 bytes with variable length, then generate the code.
4. Copy the `Core` and `STM32_BLE` folders of this repository over the project, replacing the files.
5. Build and flash the board from STM32CubeIDE.

## Usage

1. Walk up to the safe: the display turns on and the safe appears as a Bluetooth device.
2. Connect with ST BLE Toolbox or any BLE app.
3. Write `APRI` on the `PIN_C` characteristic to open the safe.
4. Write any other value to close it.

## Documentation

- [report.pdf](report.pdf): project report

## Versions

| Branch | Content |
|---|---|
| [`main`](../../tree/main) | Final version |
| [`exam`](../../tree/exam) | Version presented at the exam |

## Structure

```
smartsafe/
├── Core/
│   ├── Inc/                      # app config, LCD library header
│   └── Src/
│       ├── main.c                # peripherals, servo and distance functions
│       ├── app_entry.c           # Sequencer task and virtual timer
│       └── i2c-lcd.c             # LCD library
├── STM32_BLE/App/
│   ├── p2p_server.c              # GATT service
│   └── p2p_server_app.c          # open and close logic
├── docs/images/                  # photos and diagrams
└── report.pdf                    # project report
```

## License

MIT
