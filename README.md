# Dron 01: designing a flight controller from scratch

A 36 × 36 mm, 6-layer flight controller built around an STM32H743. This repo is the build log: what I decided, why, what the simulations said, and what I got wrong along the way.

![Top and bottom renders of board v8](img/board.png)
*Board v8, 13 December 2026. Left: top. Right: bottom, seen from below. 70 parts placed, 32 to go.*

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
| 4. Remaining placement | 42 parts | 10 placed, 32 to go |
| 5. Remaining routing | Signals, remaining planes, stitching vias | Pending |
| 6. Verification | Layout review and a second round of simulation | Pending |

If a block does not fit or turns out to be noisy, I go back a phase.

## The board

| Block | Part | Notes |
|---|---|---|
| MCU | STM32H743VIT6, LQFP-100 | Bottom side |
| IMU | ICM-45686 | Top side, near the centre, with its own LDO (TPS7A20) |
| Barometer | SPA06-003 | In the corner furthest from the bucks |
| 5 V buck | LMR51635 | 1.1 MHz. 2 A load budget |
| 9 V buck | LMR51610 | 8.8 V, 0.8 A, for the video transmitter |
| 5 V source selection | TPS2116 | Buck first, USB as fallback |
| 3.3 V | AP7361C | MCU, microSD, LED |
| Input | 2S to 6S battery, SMAJ26A TVS | Clamps at 42.1 V |

## Read the process

1. [From autorouter to floorplan](docs/01-process.md): why I stopped routing and started again from the parts
2. [Choosing the parts](docs/02-components.md): how the regulators shrank the board
3. [Placement and validation routing](docs/03-layout.md): zones, buck loops, where the IMU goes
4. [Copper planes](docs/04-planes.md): which nets get one, and what the datasheets ask for
5. [Simulations](docs/05-simulations.md): switching spikes, magnetic field at the IMU, temperature
6. [Mistakes](docs/06-mistakes.md): what went wrong and what I changed

## Next

- Place the remaining 32 parts, starting with the 100 nF capacitor next to the 5 V buck.
- Repeat the thermal simulation with the 5 V selector and the 3.3 V LDO included.
- Route D+/D−, distribute 5 V and 3.3 V, then run the final checks.

## Tools

KiCad 10, [FastHenry](https://www.fastfieldsolvers.com/) for loop inductance, ngspice for switching spikes, Elmer FEM for temperature, and [CopperHawk](https://github.com/copperhawk-pcb/copperhawk) for layout review.
