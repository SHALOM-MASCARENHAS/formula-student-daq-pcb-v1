# Formula Student Data Logger PCB

Two versions of the data logger board for Team Arion's Formula Student car. Each connects the car's sensors to an STM32F411 and an SD card. Version 1 failed on the car, and version 2 is built on what we learned from it.

![Version 2 layout, top and bottom](v2/docs/pcb-layout.png)

| | Version 1 | Version 2 |
|---|---|---|
| Design date | August 2026 | October 2026 |
| Status | Failed in the car during engine start | Built and tested, including the UART link. It will run on the car this season |
| Files | [Schematic](v1/docs/schematic.pdf) · [PCB](v1/docs/pcb-layers.pdf) · [Parts](v1/bom/daq_pcb_v1_bom.csv) | [Schematic](v2/docs/schematic.pdf) · [PCB](v2/docs/pcb-layers.pdf) · [Parts](v2/bom/daq_pcb_v2_bom.csv) |

The firmware is in a separate repository: [AR26-DAQ-ITER1](https://github.com/SHALOM-MASCARENHAS/AR26-DAQ-ITER1).

## What went wrong with version 1

The logger stopped working when we started the car. A car vibrates a lot, and the engine shakes every wire and joint. We had not connected the sensors with proper automotive connectors.

**The lesson:** a board that works on the bench can still fail on the car. The connectors, the cable support and the mounting matter as much as the circuit.

Two other things may have contributed, but we have not confirmed either:

- **Supply dip:** the battery voltage drops while the starter motor runs, and version 1 has no capacitor on its 12 V input.
- **Mounting:** the 100 mm × 100 mm board is held by only two screws.

## What changed in version 2

| Area | Version 1 | Version 2 |
|---|---|---|
| Mounting | 2 screws | 4 screws, one in each corner |
| Sensor wiring | Signals spread over five connectors | One 6-pin connector for each side of the car and one for brake, throttle and RPM |
| 12 V input | No fuse or capacitor | Fuse and 10 µF capacitor |
| I2C pull-ups | 18 kΩ | 4.7 kΩ |
| IMU address | Address pin tied to the I2C data line | Address pin tied to 3.3 V, fixed at 0x69 |
| Wheel speed inputs | Divider only | 1 kΩ pull-up to 12 V, divider and 100 pF filter |
| RPM input | Divider only | Divider, BAT54S clamp to 3.3 V and ground, 100 pF filter |
| Display | I2C | UART link to a separate display board |
| Test points | 5 | 11, all labelled |

Version 2 also removes the coin cell, the lamp driver and the separate connectors for the LCD and the ride height sensor.

## Version 2 schematic

![Version 2 schematic](v2/docs/schematic.png)

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| PA0 | Front brake | PB6 | I2C SCL |
| PA1 | Rear brake | PB7 | I2C SDA |
| PA3 | Throttle | PA6 | SDIO CMD |
| PA5 | Front left wheel | PB15 | SDIO CLK |
| PB3 | Front right wheel | PB4 | SDIO D0 |
| PA2 | Engine RPM | PA9, PA10 | UART TX, RX |

**Firmware match:** the main branch of the firmware reads RPM on PB10 and expects the IMU at address 0x68. Version 2 needs PA2 and 0x69.

## Still open for the next version

- [ ] **Connectors:** the JST XH connectors on version 2 are not sealed automotive parts. The main fix from version 1 still has to come from the wiring harness or a new board.
- [ ] **12 V input:** add protection against reverse polarity and voltage spikes. The 10 µF capacitor is also too small to carry the board through a supply dip.
- [ ] **Brake and throttle range:** the buffers run from 5 V, but the ADC reads only up to 3.3 V. A 0.5 V to 4.5 V sensor would go past its range, so these inputs need a divider.
- [ ] **Throttle diode D1:** as drawn, it blocks current from the sensor into the filter capacitor. Check which way it is fitted, then correct the schematic.
- [ ] **Wheel speed pull-ups R15 and R16:** each 1 kΩ resistor dissipates 144 mW at 12 V while the sensor output is low, which is over its 125 mW rating. 2.2 kΩ brings this down to 65 mW.

## Version 1 files

![Version 1 layout, top and bottom](v1/docs/pcb-layout.png)

[Schematic as an image](v1/docs/schematic.png). R13 and R14 are on the version 1 PCB but not on its schematic.

Some resistors in both parts lists have no part number, because the one in the design file does not match the value or the package.

## My role

- **Version 1:** I designed the schematic and laid out the PCB.
- **Version 2:** a teammate designed the board under my guidance.

Both were made as part of Team Arion, Nitte Meenakshi Institute of Technology.
