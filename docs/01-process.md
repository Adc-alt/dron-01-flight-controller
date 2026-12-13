# From autorouter to floorplan

## First attempt: let the autorouter decide

With all the parts on the board, I ran Freerouting on different layer counts.

| Stackup | Result |
|---|---|
| 2 layers | Dropped early: an LQFP-100 does not fit in 36 × 36 mm this way |
| 4 layers, signal / GND / GND / signal | 39 connections left unrouted |
| 4 layers, signal / GND / signal / signal | 7 left unrouted, and no continuous ground under the bottom layer |
| **6 layers** | 254 of 254 connections routed |

Six layers stayed: signal, GND, signal, power, GND, signal. Every signal layer has a ground plane next to it. Eight layers would not help, because the bottleneck is getting out of the MCU pins, not the space inside the board.

The 6-layer board was "finished", but it was not good. The autorouter closes connections and knows nothing about the circuit. It gave the crystal a 14.9 mm trace with other nets running underneath, and it dropped vias right against the MCU pads.

## The turn: stop routing

The parts filled 64 % of the two sides. A debug connector took 6.6 % of the board in the middle, and a boot button took another 3.2 %. Routing was hard because of decisions made much earlier, so I stopped and went back to the parts.

The order I follow now:

1. **Frame.** Outline, holes, keep-outs, connectors that the drone dictates, and one zone per block.
2. **Critical blocks.** Buck converters, IMU, MCU with its crystal and decoupling.
3. **Validation routing.** Route only the risky areas and simulate them.
4. **Remaining placement.**
5. **Remaining routing.**
6. **Verification.**

Phase 3 is the one that pays off. It tests the placement while moving a block is still cheap.

Next: [Choosing the parts](02-components.md)
