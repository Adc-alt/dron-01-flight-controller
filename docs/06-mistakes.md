# Mistakes

| What happened | What I changed |
|---|---|
| Routed the whole board before fixing the critical nets. The crystal ended up with a 14.9 mm trace | Crystal, buck loops and USB are settled by hand before anything else |
| An MCU supply pin had no decoupling capacitor. One from the microSD sat close by and hid it | Each decoupling capacitor is checked against its own pin |
| Chose a boot button that had zero stock | Stock is checked before a part is accepted |
| Some ceramic capacitors fell below the required value at their working voltage | Capacitors are chosen from the manufacturer's DC bias curve |
| Estimated 150 mm² for the two bucks. They needed 240 mm² | Zones were redrawn with real courtyards |
| Placed the IMU at the exact centre of the board, too close to a buck | Moved it 2.83 mm, to be compensated in PX4 |
| Sized the 9 V rail at 0.8 A, enough for an analog transmitter but not for a digital one with its camera | v17: LMR51635, rated 2 A, same as the reference board |
| Tracks entered some pads diagonally through a corner, and vias next to pads needed a short elbow | v16: straight out of the pad, then 45°; vias on the pad axis. Both checked by script |
| Added thermal vias under the 9 V buck that blocked the USB data lines on the other side | Moved or removed them. Vias are now checked on both sides |
| Drew extra GND planes around the bucks, expecting an improvement. They only overlapped the general fill | The gain came from the solid connection to the pads, not from the extra shapes |
| Gave 48.4 V as the peak of the 5 V buck. The model left out the internal inductance of the input capacitor, and the correct estimate was 54 V, over my target | Added that inductance to the model and a 100 nF capacitor next to the chip. Now 48.9 V |
| Used a thermal model of the bare board, with the chip temperature added by hand afterwards | Put the parts in the same 3D mesh and checked the heat balance of each chip |
| Let the sides of the parts give off heat as if they were in open air. The board came out 8 °C too cold | The sides give off no heat in the model, which is the safe assumption |
| Gave the 5 V buck its own copper planes and left the ground of the 9 V buck on thermal-relief spokes, so its switching loop passed through 0.25 mm necks | v23: solid ground connections and a 9 V output plane. Both bucks are now checked against the same datasheet layout rules |

## Still open

- The field of the 5 V buck is slightly over my own limit at one edge of the IMU.
- With a video transmitter and no airflow, the IMU overheats after 8 minutes.
- The stackup is assumed in the simulations and not yet defined in the board file.

Back to the [README](../README.md)
