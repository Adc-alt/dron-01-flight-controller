# Dron 01: designing a flight controller from scratch

A 36 × 36 mm, 6-layer flight controller built around an STM32H743. This repo is the build log: what I decided, why, what the simulations said, and what I got wrong along the way.

![Top and bottom renders of board v17](img/board.png)
*Board v17, 15 December 2026. Left: top. Right: bottom, seen from below. All 104 parts placed and every net routed.*

> **Status: work in progress.** The board has not been fabricated. Every electrical and thermal figure here comes from a simulation or a datasheet, not from a measurement.

## The idea

1. Design my own flight controller board.
2. Fly it with my own firmware: attitude estimation, cascaded PID, DShot.
3. Run PX4 on the same board and compare the two.

To keep the number of unknowns low, the board copies the pinout, sensors, buses and 8 MHz crystal of a controller that PX4 already supports, the [MicoAir743-Lite](https://docs.px4.io/main/en/flight_controller/micoair743-lite.html). The target is to run its PX4 firmware unmodified. The power stage, the layout and the part selection are my own.

## Where it stands

| Phase | What it covers | Status |
|---|---|---|
| 1. Frame | Outline, holes, fixed connectors, zones | Done |
| 2. Critical blocks | Both buck converters, IMU, MCU | Done |
| 3. Validation routing | Only the risky areas, plus simulation | Done |
| 4. Remaining placement | The other 42 parts | Done |
| 5. Remaining routing | Signals, 5 V and 3.3 V planes, stitching vias | Done |
| 6. Verification | Second round of simulation, layout review, silkscreen | In progress |

If a block does not fit or turns out to be noisy, I go back a phase.

## What the simulations say

![3D temperature map of the board on the bench](img/thermal-top.jpg)
*3D finite element model of the board with 97 of its parts: 576,911 elements. On the bench, still air, 25 °C ambient, 1.59 W.*

| Question | Result on v14 | Limit |
|---|---|---|
| Do the buck converters survive their own spikes? | Yes: 48.9 V and 45.9 V | 63 V and 70 V |
| Does it survive plugging in a full 6S battery? | Yes, with a 470 µF electrolytic soldered on the battery pads: 25.7 V. Without one, up to 54 V | 50 V (input capacitors) |
| Does it stay cool in flight? | Yes: 59 °C in the hottest chip | 150 °C |
| And on the bench, with no airflow? | Yes: 86 °C in the 5 V buck, 65 °C in the IMU | 150 °C and 85 °C |
| And on the bench with a video transmitter? | **No**: the IMU passes 85 °C after 8 minutes | 85 °C |
| Do the bucks disturb the IMU? | Borderline: 6.9 mV/mm² at its centre, 9.0 at the worst corner | 7 mV/mm² (my own limit) |

The simulations were run on v14. Since then v15 to v17 changed the silkscreen, how tracks enter their pads, and the 9 V buck (now 2 A). The 9 V buck rows are the ones still to redo.

How each number was obtained, and what it does not prove, is in [Simulations](docs/05-simulations.md).

## The board

| Block | Part | Notes |
|---|---|---|
| MCU | STM32H743VIT6, LQFP-100 | Bottom side |
| IMU | ICM-45686 | Top side, near the centre, with its own LDO (TPS7A20) |
| Barometer | SPA06-003 | In the corner furthest from the bucks |
| 5 V buck | LMR51635 | 1.1 MHz. 2 A load budget |
| 9 V buck | LMR51635 | 8.8 V, 2 A, for the video transmitter. The connector passes 1 A per contact |
| 5 V source selection | TPS2116 | Buck first, USB as fallback |
| 3.3 V | AP7361C | MCU, microSD, LED |
| Input | 2S to 6S battery, SMAJ26A TVS | Clamps at 42.1 V |

## Read the process

1. [From autorouter to floorplan](docs/01-process.md): why I stopped routing and started again from the parts
2. [Choosing the parts](docs/02-components.md): how the regulators shrank the board
3. [Placement and routing](docs/03-layout.md): zones, buck loops, where the IMU goes, the finished routing
4. [Copper planes](docs/04-planes.md): which nets get one, and what the datasheets ask for
5. [Simulations](docs/05-simulations.md): switching spikes, battery hot-plug, magnetic field at the IMU, 3D temperature
6. [Mistakes](docs/06-mistakes.md): what went wrong and what I changed

## Next

- Redo the switching spike and temperature runs of the 9 V buck at its new current, define the stackup in the board file and run the final checks.
- Fabricate it, then measure: gyro noise with the bucks idle and at full load, and temperatures after 15 minutes on the bench.

## Tools

KiCad 10, [FastHenry](https://www.fastfieldsolvers.com/) for loop inductance, ngspice for switching spikes, [Elmer FEM](https://www.elmerfem.org/) for temperature, PyVista for the 3D views, and [CopperHawk](https://github.com/copperhawk-pcb/copperhawk) for layout review.
