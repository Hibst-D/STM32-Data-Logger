# STM32 Data Logger

A battery-powered motion data logger built around the STM32F405. It is designed to read acceleration and rotation from an MPU-6050 sensor and record them to a microSD card.

**Status:** schematic drawn, firmware starting. The board has not been manufactured, so nothing here has been tested on real hardware yet.

## Where this fits

This is one small part of a larger project: a live-streaming black box for drones, which will record flight data, detect faults from vibration and send alerts by radio. This repository covers only the first building block, which is reading a motion sensor and storing its data reliably.

It is also my first firmware project. I am writing the sensor driver myself from the datasheet instead of using a ready-made library, and the commit history shows the work step by step.

## Hardware

Designed in Altium Designer.

| Block | Part | Connection |
|---|---|---|
| Microcontroller | STM32F405RGT6 | - |
| Motion sensor | MPU-6050 | I2C2 |
| Storage | microSD card, Würth 693071020811 socket | SDIO, 4-bit |
| Power | Single Li-ion or LiPo cell | 3.3 V buck converter |
| Programming | 5-pin header | SWD |

### Pin map

| Signal | STM32 pin |
|---|---|
| IMU SCL | PB10 |
| IMU SDA | PB11 |
| SD D0 to D3 | PC8 to PC11 |
| SD CLK | PC12 |
| SD CMD | PD2 |
| SWDIO | PA13 |
| SWCLK | PA14 |

## Roadmap

- [x] Draw the schematic
- [ ] Blink an LED and print over serial
- [ ] Write the MPU-6050 driver from the datasheet
- [ ] Sample at a fixed rate using a timer
- [ ] Buffer samples so that slow card writes do not lose data
- [ ] Log to the microSD card as CSV
- [ ] Handle a missing sensor, a missing card and a full buffer
- [ ] Design the PCB
- [ ] Test on real hardware

The firmware will be developed in simulation first, because I do not have a board yet.

## Repository layout

| Path | Contents |
|---|---|
| `hardware/` | Altium project and schematic |
| `docs/` | Schematic as a PDF, viewable without Altium (to be added) |
| `firmware/` | Source code (to be added) |
