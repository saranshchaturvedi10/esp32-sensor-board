# ESP32 Sensor Board

A 2-layer PCB with an ESP32-WROOM-32 and a BME280 temperature, humidity and pressure sensor, designed in KiCad.

![3D view of the board](images/board-3d.png)

## Schematic

![Schematic](images/schematic.png)

## PCB layout

![PCB layout](images/pcb-layout.png)

## Features

- ESP32-WROOM-32 module (Wi-Fi and Bluetooth)
- BME280 sensor over I2C, address 0x76
- AMS1117-3.3 regulator, powered from 5 V
- EN (reset) and BOOT push buttons
- Status LED on IO4
- 4-pin header for power and programming
- Board size 50 x 55 mm, ground plane on both layers

## Connections

| Signal | ESP32 pin |
|---|---|
| SDA | IO21 |
| SCL | IO22 |
| LED | IO4 |
| BOOT button | IO0 |

| Header J1 pin | Signal |
|---|---|
| 1 | +5V |
| 2 | GND |
| 3 | TXD0 (connect to adapter RX) |
| 4 | RXD0 (connect to adapter TX) |

Use a USB-to-serial adapter with 3.3 V signals. To enter download mode, hold BOOT, press and release EN, then release BOOT.

## Design notes

- Antenna placed past the board edge to keep copper away from it
- Decoupling capacitors placed close to the ESP32 and BME280 supply pins
- 0.5 mm tracks for +5V and +3V3, 0.25 mm for signals
- Sensor placed away from the regulator to reduce heating effects

## Checks

- DRC: 0 errors, 0 unconnected items
- 2 remaining warnings: ESP32 silkscreen clipped at the board edge, expected because of the antenna overhang

## Files

- `esp32_sensor_board.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: KiCad project
- `gerbers/`: Gerber and drill files
- `bom.csv`: parts list

## Status

Design complete. The board has not yet been manufactured or tested.

## Author

Saransh Chaturvedi, B.Tech ECE, JIIT Noida
