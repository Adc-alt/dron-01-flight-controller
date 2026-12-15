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

Next: [Copper planes](04-planes.md)
