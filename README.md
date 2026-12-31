# Data Logger PCB, Version 1

The first data logger board for Team Arion's Formula Student car, AR26. It connects the car's sensors to an STM32F411 and an SD card.

![PCB layout, top and bottom](docs/pcb-layout.png)

**Status:** built and fitted in the car. It failed while the car was being started, because the sensors were not connected with proper automotive connectors. The design is dated August 2026.

The firmware is in a separate repository: [AR26-DAQ-ITER1](https://github.com/SHALOM-MASCARENHAS/AR26-DAQ-ITER1).

## Main lesson: connectors

**What happened:** the logger stopped working when we started the car.

**Why:** a car vibrates a lot, and the engine shakes every wire and joint. We had not connected the sensors with automotive connectors. The board itself uses unsealed 2.54 mm connectors (CN1 to CN5), which are made for wiring inside equipment.

**What I would do next time:**

- Use sealed automotive connectors that lock, with crimped contacts.
- Hold each cable close to the connector, so the wire does not pull on the contact.
- Keep the 12 V supply in its own connector. On this board, 12 V sits next to 5 V on CN1.
- Shake and tug every connection while logging, before the board goes in the car.

### Other things that could have added to it

These come from reading the schematic. We have not confirmed that any of them played a part.

- **Supply dip:** the battery voltage drops while the starter motor runs. The board has no bulk capacitor on its 12 V input. The firmware records a brown-out reset, so the log can show whether this happened.
- **Mounting:** the 100 mm × 100 mm board is held by only two screws, and several parts are plug-in modules.

## What is on the board

![Schematic](docs/schematic.png)

[Schematic as PDF](docs/schematic.pdf)

| Block | Parts | Job |
|---|---|---|
| Processor | STM32F411CEU6 module | Reads the sensors and writes the log |
| Supply | MP1584EN buck module, two 5 V regulators, one 3.3 V regulator | Separate 5 V supplies for the processor and the external sensors |
| Brake and throttle inputs | 1 kΩ and 100 nF filter, OPA2330 op-amp buffer | Smooth the signal and drive the ADC |
| Wheel speed and RPM inputs | 18 kΩ and 6.2 kΩ divider | Bring a 12 V pulse down to about 3.1 V |
| I2C | TCA9548A multiplexer | Lets two sensors with the same address share the bus |
| Motion | GY-6500 module (MPU-6500) | Acceleration and rotation |
| Storage | SD card reader | 1-bit SDIO |
| Lamp outputs | TPL7407L driver | Seven low-side outputs |

## Pins used

| Pin | Signal | Pin | Signal |
|---|---|---|---|
| PA0 | Front brake | PB6 | I2C SCL |
| PA1 | Rear brake | PB7 | I2C SDA |
| PA3 | Throttle | PA6 | SDIO CMD |
| PA5 | Front left wheel | PB15 | SDIO CLK |
| PB3 | Front right wheel | PB4 | SDIO D0 |
| PA2 | Engine RPM | PA9, PA10 | UART TX, RX |

The main branch of the firmware reads engine RPM on PB10 and uses a different pin order for the lamp outputs. Match the pins before using it with this board.

## Changes for version 2

- [ ] Sealed, locking automotive connectors for the supply and every sensor.
- [ ] More mounting points, close to the connectors and heavy modules.
- [ ] Input protection on 12 V: fuse, reverse polarity, voltage spikes and a bulk capacitor.
- [ ] A divider on the brake and throttle inputs. The buffers run from 5 V, but the ADC reads only up to 3.3 V, so a 0.5 V to 4.5 V sensor would go past its range.
- [ ] Check the direction of D1. As drawn, it blocks current from the throttle sensor into the filter capacitor, so the throttle reading may lag or read wrong.
- [ ] Stronger I2C pull-ups. The parts list has 18 kΩ, which is weak for sensors on long wires.

## Files

| File | What it is |
|---|---|
| [docs/schematic.pdf](docs/schematic.pdf) | Schematic |
| [docs/pcb-layers.pdf](docs/pcb-layers.pdf) | Top, bottom and drill layers |
| [bom/daq_pcb_v1_bom.csv](bom/daq_pcb_v1_bom.csv) | Parts list |

- The part numbers for the 18 kΩ, 6.2 kΩ and 1 kΩ resistors are left out, because the ones in the design file do not match the values.
- R13 and R14 are on the PCB but not on this schematic.

## My role

I did the PCB layout and wiring as part of Team Arion, Nitte Meenakshi Institute of Technology.
