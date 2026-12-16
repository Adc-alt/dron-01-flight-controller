# Placement and routing

## Zones

Before placing anything, each block got a reserved area. Noisy and hot circuits go to the north, next to the battery input. The barometer goes to the opposite corner. The IMU stays close to the centre.

![Reserved zones on both sides](../img/zones.png)

The outline, the 30.5 × 30.5 mm hole pattern and the connector positions follow the MicoAir743-Lite. Each hole has a Ø7 mm keep-out for an M3 washer.

## Buck converters

Each converter copies the layout figure in its datasheet. TI asks for parts "as close as possible" and gives no distances, so I measured mine and wrote them down.

| Connection | 5 V buck | 9 V buck |
|---|---|---|
| Input capacitor to VIN / GND | 0.80 / 0.80 mm | 1.75 / 1.79 mm |
| SW to inductor | 1.77 mm | 0.80 mm |
| Bootstrap capacitor to CB | 0.61 mm | 0.82 mm |
| Feedback divider to FB | 0.61 mm | 0.61 mm |

On the 5 V buck, the part closest to the chip is a 100 nF capacitor, with the 10 µF one right behind it at 1.94 mm. [Simulations](05-simulations.md) explains why.

The input capacitor matters most. The current in that loop is pulsed, and the area of the loop is the antenna.

## Where the IMU goes

The IMU wants to sit at the centre of rotation and also far from the bucks. Both cannot be true on a board this small.

| Position | Distance to nearest buck part | Distance to board centre |
|---|---|---|
| Exact centre | 2.11 mm | 0 mm |
| **Chosen** | **4.11 mm** | **2.83 mm** |
| Further out | 5.11 mm | 4.24 mm |

PX4 can compensate for the offset with `EKF2_IMU_POS_X/Y/Z`. It cannot compensate for a noisy supply.

## Validation routing

Only the risky nets were routed: buck loops, battery input, IMU bus, crystal, reset and analog supply.

![Validation routing](../img/validation-routing.png)

Ground is not routed, because the two inner GND planes provide it. The exception is the critical loops. Their ground connection is drawn by hand, so that the automatic fill cannot leave it long or thin.

What this phase uncovered:

- Seven vias from the bucks and the IMU landed on MCU pins, on a resistor or on the USB-C connector, on the other side of the board. They all had to move.
- The IMU bus went from two vias per net to one.
- Moving the crystal group 1.4 mm cut one oscillator trace from 3.6 to 1.7 mm.

## The rest of the board

With the critical blocks fixed, the other 42 parts went around them and the remaining nets were routed. Board v14 has no DRC errors and nothing left unconnected.

![The four routed layers of board v14](../img/routing.png)
*All four layers seen from the top. Brown: traces. Green: 5 V. Blue: 3.3 V. Orange: battery. Pink: USB power. Grey: GND. The two solid GND planes are not shown.*

| What | How it ended up |
|---|---|
| 3.3 V | A plane on inner layer 3, in one piece |
| 5 V | A plane on inner layer 2, from the source selector to the connectors |
| GND | Two full inner layers, plus the fill of the other layers and the stitching vias |
| USB | D+ 45.6 mm and D− 42.9 mm, two vias each. The ESD protection was turned 180° so that the pair does not cross |
| microSD | 29 to 40 mm depending on the line. At 50 MHz they do not need length matching |

This time an automatic router did help with the plain signals. The difference with the first attempt is that everything critical was already routed and locked.

## Details that make it look hand-routed

Versions 15 and 16 changed nothing electrical. They fixed what a reviewer notices first.

| Version | What changed |
|---|---|
| v15 | Silkscreen: labels only on connectors, the MCU and a few parts that need them, none over pads |
| v16 | Every track leaves its pad straight, through an end or a side, and only then turns 45°. No track enters through a corner |
| v16 | A via next to a pad sits on the pad axis: pad, short straight track, via. No elbow when there is room for a straight line |

Both rules are checked by script on the whole board, not by eye.

## The 9 V buck at 2 A (v17)

The new inductor is 4 × 4 mm instead of 3 × 3, so the block had to be laid out again in the same corner. The inductor now sits over the slot of a USB-C shell leg, which passes between its two pads. The leg must not stick out of the top side, which is on the list for the fabrication check. Three output capacitors stay next to the inductor and the fourth moved to pin 1 of the video connector, with the 9 V track coming straight down into the pin. Making room for it meant moving three nearby vias and passing one microSD line between the pads of that capacitor.

## Layout techniques (v20)

Which techniques from professional boards this one uses, and why it skips the rest.

| Technique | Status | Detail |
|---|---|---|
| Copper planes and pours | Done | Solid GND on inner layers 1 and 4 (1088 mm² each). Inner layer 3 carries 3.3 V and the battery; inner layer 2 carries GND and 5 V. Top and bottom have a GND pour plus power islands |
| Via stitching | Done | 348 vias, 179 of them GND. 128 GND vias carry no track: they only stitch the pours to the inner GND planes |
| Teardrops | Done in v20 | 351 teardrops on vias and through-hole pads, with KiCad's default shape. None on SMD pads: on 0402 parts and the 0.5 mm pitch LQFP the extra copper unbalances the solder joint and can make a part tombstone. Design rule check unchanged from v19 |
| Length matching (serpentines) | Not needed | USB Full Speed: D+ and D− differ by 2.1 mm, about 14 ps. microSD at up to 50 MHz: 11 mm spread, about 70 ps against a 20 ns period. IMU SPI: 8.9 to 10.6 mm. A serpentine would only add crosstalk and take up space |

Larger 0.3 mm vias would make the board cheaper to build, but 34 vias would end up under 0.2 mm from nearby copper and 12 via pairs would be too close. That means rerouting half the board centre, so the 0.2 mm vias stay.

## Pad entries, reviewed again (v21)

The v16 rows above claimed that every track left its pad straight. That was wrong. The checks only looked at the first segment, so they missed a track that left an IMU pad sideways and came back diagonally across it. v21 is a full second pass over the whole board.

The rule, as checked now: a track leaves along the pad axis, runs straight for at least 0.1 mm past the pad edge, and only then turns, by 45°. No 90° turn next to a pad, no track heading back towards its pad, and no track grazing its own pad. A via next to a pad sits on the pad axis.

A new audit follows every track for 1.2 mm from each pad, on all six layers. It reported 229 findings on v19 and 14 on v21.

| Change from v19 to v21 | Count |
|---|---|
| Pad entries rerouted | about 40 |
| 90° corners turned into 45° mitres | about 70 |
| Fixes done by hand | 35 |
| Segments at an odd angle squared to 0/45/90° | 11 |
| Vias moved onto the pad axis | 2 |

No part moves, so the placement file stays the same. DRC is the same as v19: nothing unconnected.

The 14 findings left are forced, and each one has a reason:

- One IMU pad has only 0.06 mm of straight track before the bend. A ground via sits 0.15 mm away and cannot move, because tracks on two other layers box it in.
- Three pads keep a side exit: the pad end runs into a neighbour via, or the pin is the corner pin of the LQFP.
- Five power pads are 0.13 to 0.25 mm off the pad axis, because a neighbour track or via is at minimum clearance. One of them is deliberate: the 9 V track drops in a straight line to the connector pin.
- Two +5 V vias keep a short 45° leg, because on the pad axis they would hit a neighbour track.
- Two shapes are deliberate: the U-shaped link between the two D− pads of the USB-C connector, and the wide +BATT strap between two regulator pins.

v21 is the version sent for a quote. The simulations were not run again: no part moves, the via count is the same (348), the net that changes most changes by 1.6 mm (an I²C line), and the USB pair changes by 0.03 mm.

## Final review fixes (v22)

A last review against what a drone board needs found four gaps. v22 fixes three of them and documents the fourth.

- **I2C1 pull-ups.** The GPS connector carries the compass bus, and many GPS modules have no pull-ups of their own. Two 4.7 kΩ resistors to 3.3 V now sit on that bus, one next to the connector and one on the SDA track. On a bus of about 30 mm their position does not matter.
- **LED strip output.** The LED pin of the LED/buzzer connector was unconnected. It now goes to PE5 (TIM15_CH1) for a WS2812 strip, on a straight bottom-side track. To make room, the buzzer track hops to inner layer 2 between two vias and one ground via moved.
- **Forward arrow.** The top silkscreen now has an arrow and "FWD" pointing at the GPS connector edge. With the board mounted that way, PX4's stock IMU rotation is correct.
- **SBUS stays open.** The only free UART receive pin is PE0, and it has no free escape route: two I²C tracks, a TELEM2 via and the boot pin box it in. An SBUS receiver goes on the RC connector instead, where PX4 detects it.

The IMU's reserved pins were checked too: the datasheet allows them unconnected. DRC with schematic parity: nothing unconnected and no parity errors. The board has 351 vias and 356 teardrops. The simulations were not run again: no power part or IMU part moves, and the new tracks carry slow signals.

## Buck ground fix (v23)

v23 changes only the top-side copper fill around the 9 V buck. Its GND pin and the ground pads of its capacitors now connect solid instead of through thermal-relief spokes, and a 9 V output plane joins the inductor to its output capacitors. No part or track moves. DRC with schematic parity is the same as v22. Details in [Copper planes](04-planes.md).

Next: [Copper planes](04-planes.md)
