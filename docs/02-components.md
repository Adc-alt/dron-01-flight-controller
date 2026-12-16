# Choosing the parts

Every part has to be in stock at LCSC, and ceramic capacitors are chosen by their real capacitance at the working voltage, not by the number on the label.

## The regulator was the bottleneck

The 5 V inductor was huge. The inductor was not the problem: the regulator was.

| Step | Regulator | Consequence |
|---|---|---|
| 1 | TPS54360B, ~485 kHz, non-synchronous | 10 µH inductor plus a large external diode |
| 2 | LMR38020, ~950 kHz, synchronous | 4.7 µH, no diode, no external compensation |
| 3 | **LMR51635**, 1.1 MHz, TSOT-23-6 | 3.3 µH in a 4.0 mm package |

A buck converter stores energy in the inductor on every cycle. Switching faster means less energy per cycle, so the inductor can be smaller. A synchronous converter replaces the external diode with an internal transistor.

## The 9 V rail

The video transmitter connector needs 9 V. A second LMR38020 worked in the schematic and did not fit on the board. The LMR51610 in SOT-23-6 did. Its inductor is sized for the peak current in flight, not for a short circuit on the output, so the short-circuit case is on the bench test list.

In v17 it became an LMR51635, the same chip as the 5 V buck, in the same SOT-23-6 size. The LMR51610 is a 1 A part, and the reference board gives its video port 9 V at 2 A. A digital video system with a camera can draw more than 1 A at 9 V. The new inductor is a 4.7 µH, 4 × 4 mm part rated 6.3 A, above the 6.0 A maximum current limit of the chip. The output needs four 22 µF capacitors: three fit next to the inductor and the fourth sits on pin 1 of the video connector. The connector itself passes 1 A per contact, so a transmitter that needs more, like the DJI O4 Pro, is wired to the battery pads. A jumper to choose between 9 V and the battery on that pin was planned, but there was no room for it.

## Other changes that freed space

| Before | After |
|---|---|
| 14-pin debug connector in the middle of the board | 4-pin JST SH at the edge |
| Boot button pressed from above | Side-actuated button at the edge |
| 3.3 V LDO in SOT-223 | 3 × 3 mm DFN |
| 5032 crystal | 3225 crystal, with the load capacitors recalculated |
| A second I²C connector that duplicated the first | Removed |

## Real capacitance

A ceramic capacitor loses capacitance when DC voltage is applied. A part that looks right on paper can end up below what the chip needs.

| Where | Required | Real value at working voltage |
|---|---|---|
| Input of each buck | ≥ 2.2 µF | 3.99 µF |
| 5 V output | ≥ 33 µF | 47.5 µF |
| VCAP pins of the MCU | 2.2 µF ± 20 % | 2.3 µF |
| MCU bulk capacitor | ≥ 3.76 µF | 6.16 µF |

## Pinout against PX4

I checked every MCU pin against the stock PX4 target for the MicoAir743-Lite (`boards/micoair/h743-lite`, main branch): the board config, timers, SPI, I2C, NuttX board header and sensor start script. Everything matches, so the stock firmware runs on this board.

| Block | Pins | Result |
|---|---|---|
| Motors M1 to M4 | PE14, PE13, PE11, PE9 on TIM1, with DMA for DShot | Outputs 1 to 4 |
| IMU | SPI3: PB3, PB4, PD6, chip select PD4, data ready PD5 | Same bus and pins |
| Barometer | I2C2 on PB10/PB11, address 0x77 | Same |
| Serial ports | TELEM1, TELEM2, TELEM3, GPS1, RC and a spare RX on their USARTs | Same |
| Video transmitter | USART2 on PA2/PA3 | PX4 calls this port GPS2, so the MSP OSD goes there |

From v22, PE5 drives the LED strip connector. In the stock target it is PWM output 9, so the strip needs the `neopixel` driver in a custom target. The spare UART receive pin (PE0) stays unconnected; an SBUS receiver goes on the RC port.

Known differences: the RTS/CTS lines of TELEM2 are PWM outputs 13 and 14 in the stock target, so flow control needs a custom target. The battery divider is 1:21.00 against the 21.12 PX4 ships with.

## Debug and boot

I checked the debug connector and the boot button against ST's AN4938. The debug connector J1 is a 4-pin JST SH with 3.3 V, SWDIO, SWCLK and GND. It needs no external resistors, because SWDIO has an internal pull-up and SWCLK an internal pull-down (§6.3.3). The boot button SW1 pulls BOOT0 to 3.3 V, and a 10 kΩ resistor holds it low otherwise, as in Fig. 14.

ST's reference connector also carries NRST, and J1 does not. Without it the debugger cannot connect while the MCU is held in reset. If a firmware locks out the debug port, hold SW1 while plugging in USB: the MCU starts in its DFU bootloader. SWO is not available because PB3 is the IMU's SPI clock.

Next: [Placement and routing](03-layout.md)
