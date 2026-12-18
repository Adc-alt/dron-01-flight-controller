# Dron 01: STM32H743 flight controller

A 36 × 36 mm, 6-layer flight controller for 2S to 6S multirotors, designed from scratch in KiCad. It is pin-compatible with the PX4 target of the [MicoAir743-Lite](https://docs.px4.io/main/en/flight_controller/micoair743-lite.html), so stock PX4 firmware runs on it. The power stage, the placement, the routing and the part selection are my own.

This repository is the design record: what was decided and why, what the simulations predict, and what went wrong on the way.

![Top and bottom renders of board v23](img/board.png)
*Board v23. Left: top side. Right: bottom side, seen from below.*

| | |
|---|---|
| **Revision** | v23 |
| **Status** | Sent to fabrication, December 2026 |
| **Validation** | Simulation only. No bench measurements yet |

> Every electrical and thermal figure in this repository comes from a simulation or a datasheet. Bench results will replace them as the boards are tested.

## Key specifications

| Parameter | Value |
|---|---|
| Size and mounting | 36 × 36 mm, 30.5 × 30.5 mm hole pattern, M3 |
| Stackup | 6 layers: signal / GND / signal and 5 V / 3.3 V and battery / GND / signal |
| MCU | STM32H743VIT6, LQFP-100, 8 MHz crystal |
| IMU | ICM-45686 on SPI |
| Barometer | SPA06-003 on I2C |
| Input | 2S to 6S battery, 25.2 V maximum, SMAJ26A TVS |
| 5 V rail | LMR51635 buck, 1.1 MHz, 2 A load budget, USB as fallback through a TPS2116 |
| 9 V rail | LMR51635 buck, 8.8 V, 2 A, for a video transmitter |
| 3.3 V rails | AP7361C for the MCU and peripherals. A separate TPS7A20 for the IMU and barometer |
| Motor outputs | 4 × DShot on TIM1 with DMA |
| Storage | microSD, 4-bit SDMMC |
| Firmware | Stock PX4 target `boards/micoair/h743-lite` |
| Complexity | 102 components, 351 vias, both sides populated |

## Power architecture

```mermaid
flowchart LR
    BAT["Battery, 2S to 6S<br>SMAJ26A TVS"] --> B5["LMR51635<br>5 V buck"]
    BAT --> B9["LMR51635<br>9 V buck"]
    BAT --> ESC["ESC connector"]
    USB["USB-C VBUS"] --> MUX["TPS2116<br>source selector"]
    B5 --> MUX
    MUX --> V5["5 V"]
    V5 --> LDO["AP7361C<br>3.3 V"]
    V5 --> SENS["TPS7A20<br>3.3 V sensors"]
    V5 --> EXT["GPS, telemetry, RC<br>and LED connectors"]
    LDO --> MCU["MCU, microSD, status LED"]
    SENS --> IMU["IMU and barometer"]
    B9 --> VTX["Video transmitter connector"]
```

The selector takes the buck first and USB as a fallback, so the board can be configured from USB alone.

## Interfaces

| Connector | Function | Signals |
|---|---|---|
| J13 | Battery | Solder pads |
| J3 | 4-in-1 ESC | Battery, M1 to M4, telemetry RX, current sense |
| J2 | USB-C | USB full speed, DFU bootloader, 5 V fallback |
| J5 | GPS and compass | USART3 and I2C1, with 4.7 kΩ pull-ups on the board |
| J6, J7, J8 | Telemetry 1 to 3 | USART1, UART4 with RTS/CTS, UART5 |
| J9 | RC receiver | USART6 |
| J12 | Video transmitter | 9 V and USART2 for the OSD |
| J11 | LED strip and buzzer | PE5 (TIM15_CH1) and a buzzer driver |
| J4 | microSD | SDMMC |
| J1 | Debug | SWD: 3.3 V, SWDIO, SWCLK, GND |

J1, J3, J5 to J9, J11 and J12 are JST SH, 1 mm pitch. The pin-by-pin check against the PX4 target is in [Choosing the parts](docs/02-components.md#pinout-against-px4).

## Design verification

![3D temperature map of the board on the bench](img/thermal-top.jpg)
*3D finite element model of the board with 97 of its parts: 576,911 elements. On the bench, still air, 25 °C ambient, 1.59 W.*

| Check | Result | Limit | Verdict |
|---|---|---|---|
| Switching spike at VIN, 5 V buck | 48.9 V | 63 V | Pass |
| Switching spike at VIN, 9 V buck | 48.1 V | 63 V | Pass |
| Hot-plug of a full 6S battery, with a 470 µF electrolytic on the battery pads | 25.7 V | 50 V | Pass |
| Hot-plug of a full 6S battery, no electrolytic | Up to 54 V | 50 V | Fail |
| Temperature in flight, hottest chip | 59 °C | 150 °C | Pass |
| Temperature on the bench, no airflow | 86 °C in the 5 V buck, 65 °C in the IMU | 150 °C and 85 °C | Pass |
| Temperature on the bench, no airflow, video transmitter on | IMU passes 85 °C after 8 minutes | 85 °C | Fail |
| Magnetic field of the 5 V buck at the IMU | 6.9 mV/mm² at the centre, 9.0 at the worst corner | 7 mV/mm² (own limit) | Marginal |

The spike, field and thermal runs use the copper of v14, and the 9 V buck cases were repeated on v17. Later revisions moved no power or sensor part. How each figure was obtained, and what it does not prove, is in [Simulations](docs/05-simulations.md).

## Known limitations

- **Bench use with a video transmitter needs a fan.** Without airflow the IMU passes its 85 °C maximum after 8 minutes. The working rule is 5 minutes at most.
- **The input needs an electrolytic capacitor.** A 470 µF, 35 V part goes on the battery pads, or the one on the ESC does the job. There is no room for it on the board.
- **The 5 V buck field is over my own limit at one edge of the IMU.** The limit is pessimistic and the figure is uncertain by about 1 mV/mm². It is the first thing to measure.
- **The debug connector has no NRST.** A firmware that locks the debug port is recovered through the USB DFU bootloader.
- **Two functions need a custom PX4 target:** the LED strip output and RTS/CTS on telemetry 2.
- **The stackup is assumed in the simulations** and not yet defined in the board file.

## Documentation

| | Document | Covers |
|---|---|---|
| 1 | [Design process](docs/01-process.md) | Layer count, and the order of work: frame, critical blocks, validation routing, the rest |
| 2 | [Choosing the parts](docs/02-components.md) | Regulators, capacitors under DC bias, pinout against PX4, debug and boot |
| 3 | [Placement and routing](docs/03-layout.md) | Zones, buck loops, IMU position, pad entries, changes from v14 to v23 |
| 4 | [Copper planes](docs/04-planes.md) | Which nets get a plane, and what the datasheets ask for |
| 5 | [Simulations](docs/05-simulations.md) | Switching spikes, battery hot-plug, magnetic field at the IMU, 3D temperature |
| 6 | [Mistakes](docs/06-mistakes.md) | What went wrong, what changed, and what is still open |
| 7 | [How to run these simulations](docs/07-simulation-guide.md) | The method step by step, to repeat it on your own board |

## Revision history

| Revision | Change |
|---|---|
| v14 | First fully routed board. 3D thermal model |
| v15, v16 | Silkscreen cleanup. Tracks leave their pads straight |
| v17 | 9 V buck raised from 0.8 A to 2 A |
| v20 | Teardrops on vias and through-hole pads |
| v21 | Second audit of every pad entry: 229 findings down to 14, each with a reason |
| v22 | I2C pull-ups for the compass, LED strip output, forward arrow on the silkscreen |
| v23 | Solid ground connections and an output plane for the 9 V buck |

## Project goals

1. Design my own flight controller board.
2. Fly it with my own firmware: attitude estimation, cascaded PID, DShot.
3. Run PX4 on the same board and compare the two.

## Bring-up plan

1. Scope the input at the connector over several 6S plug-ins, and compare the worst one with the simulated 25.7 V.
2. Compare gyro noise with the bucks idle and at full load.
3. Log temperatures after 15 minutes on the bench.
4. Check that the USB-C shell leg under the 9 V inductor does not stick out of the top side.

## Repository contents

| Path | Contents |
|---|---|
| `docs/` | The seven documents listed above |
| `img/` | Renders, layout captures and simulation plots |

The KiCad project files are not published.

## Tools

KiCad 10, [FastHenry](https://www.fastfieldsolvers.com/) for loop inductance, ngspice for switching spikes and hot-plug, [Elmer FEM](https://www.elmerfem.org/) for temperature, PyVista for the 3D views, and [CopperHawk](https://github.com/copperhawk-pcb/copperhawk) for layout review.
