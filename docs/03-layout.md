# Placement and validation routing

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

Next: [Copper planes](04-planes.md)
