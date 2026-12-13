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

Next: [Placement and validation routing](03-layout.md)
