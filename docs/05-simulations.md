# Simulations

These are estimates to decide the layout, not measurements. They use the real copper of board v14, with every part placed and routed. The 9 V buck runs were repeated on v17.

To do the same on your own board, see [How to run these simulations](07-simulation-guide.md).

## Switching spikes

FastHenry gives the loop inductance and ngspice the spike, with the TVS clamping at 42.1 V and 1 ns edges. TI does not publish the edge speed, so 1 ns is an assumption.

| Regulator | Peak at SW | Peak at VIN | My target | Absolute maximum |
|---|---|---|---|---|
| 5 V buck, 3.5 A | 47.1 V | 48.9 V | 50.4 V | 63 V |
| 9 V buck, 2 A (v17) | 43.4 V | 48.1 V | 50.4 V | 63 V |

The target is 80 % of the absolute maximum. With a full 6S battery, 25.2 V, the peaks at VIN are 32.0 V and 28.5 V.

The 5 V buck got there thanks to a 100 nF capacitor next to its pins. Without it, the peak was 54 V. A large ceramic capacitor has its own internal inductance, and a small one beside the chip gives the fast current a shorter way round.

## Plugging in the battery

**Without an electrolytic capacitor at the input, plugging in a full 6S battery takes the board to about 49 V, and up to 54 V with short leads.** With an electrolytic of 100 µF or more, it stays at 26 to 29 V. The fix is in what gets connected to the board, not in the board.

![Board input voltage when a 6S battery is plugged in](../img/hotplug.png)

The battery leads behave like an inductor, and the ceramic capacitors at the input have almost no losses. When the connector touches, the current rises to about 190 A and the voltage overshoots the battery, like a spring. The TVS diode clamps, but at that current its own voltage rises too.

| How the battery is connected | Peak at the input | Limit |
|---|---|---|
| Straight to the board pads, no electrolytic | 38–54 V | 50 V (input capacitors) |
| Same, with capacitors that lose more capacitance | up to 62 V | 63 V (5 V buck) |
| To the ESC with its 470 µF electrolytic, board through the ESC cable | 25.9 V | 50 V |
| To the ESC without an electrolytic | 45.4 V | 50 V |
| Straight to the board, with a 100 µF electrolytic | 28.6 V | 50 V |
| Full 4S, straight, no electrolytic | 37.9 V | 50 V |

- **The TVS survives:** it takes up to 43 A and 6.4 mJ. ST rates the SMAJ26A at 43 A for an 8/20 µs pulse (DS1251, table 2), so it is at its limit in current and well within it in energy.
- **The decision:** a 470 µF, 35 V low-impedance electrolytic (Rubycon 35ZLH470MEFC10X16, 10 × 16 mm) is part of the bill of materials as a loose part. It is soldered on the battery pads together with the battery leads, legs kept short, the way commercial flight controllers ship it. With it, the peak stays at 25.7 V. When the board is fed from a 4-in-1 ESC, the ESC's own electrolytic does the job and this one is left out.
- **Why it is not on the board:** there is no 9 × 5 mm slot left for a 33 µF polymer tantalum, which would give 31 to 37 V. The 5 mm aluminium part that does fit only brings the peak down to 39 to 49 V, barely better than nothing.

The model, in ngspice: battery and leads between 100 and 400 nH and 15 and 60 mΩ; the contact closes in 10 ns with no spark and no bounce, which is the worst case; three shapes for the DC bias curve of the 10 µF capacitors, since only their value at 25.2 V is known; the TVS from ST's 8/20 µs data. Without the TVS, the model matches the exact RLC formula: 0.3161 V against 0.3160 V.

## Magnetic field at the IMU

![Near magnetic field of each buck converter](../img/near-field.png)
*Voltage induced in a 1 mm² loop, 1 mm above the top side, during a 1 ns edge. Log scale. The red line is my 7 mV/mm² limit.*

How much is too much? TDK does not publish a magnetic field limit for the ICM-45686. It does give a maximum supply noise: 50 mV peak to peak, up to 1 MHz (DS-000577, section 3.3.2).

So I derived a limit. In the worst case the whole IMU body, 3 × 2.5 mm, acts as a single loop: 50 mV / 7.5 mm² ≈ 7 mV/mm².

| Check | Board v6 | Board v7 | Board v14 | Limit |
|---|---|---|---|---|
| Field from the 5 V buck at the IMU | 8.2 mV/mm² | 3.5 mV/mm² | 9.0 mV/mm² | 7 (own) |
| Field from the 9 V buck at the IMU | 1.6 mV/mm² | 1.7 mV/mm² | 1.6 mV/mm² | 7 (own) |
| IMU supply noise at 1.1 MHz | 0.3 mV | 0.12 mV | 0.15 mV | 50 mV (TDK) |

**The 5 V buck is now over my limit at one edge of the IMU**: 6.9 mV/mm² at the centre and 9.0 at the worst corner. The extra capacitor has a price. The fast current is now shared between two loops, and far away their fields cancel less than before.

I am not moving the IMU for this. The limit is pessimistic, and even in that worst case the chip would see 67 mV for 1 ns instead of 50 mV. A coarser mesh gives 7.9 instead of 9.0, so the figure is uncertain by about 1 mV/mm². It is the first thing I will measure on the real board.

What this does not prove: the TDK limit stops at 1 MHz, just below the switching frequency, and says nothing about 1 ns spikes. The map includes only the input loop and one ground plane, so it does not predict an EMC test either. The real answer will come from the bench, comparing gyro noise with the bucks idle and at full load.

## Temperature

**The board does not need changes because of heat.** This is a 3D finite element model solved with Elmer. The board, its six copper layers, its vias and 97 parts are in the same mesh, taken from the KiCad files.

![Bench case, top side](../img/thermal-top.jpg)
*My drone on the bench: no video transmitter, still air, 1.59 W, 25 °C ambient. The labels give the temperature inside each chip.*

| °C inside the chip | In flight | On the bench | With video, in flight | With video, on the bench | Everything at maximum, in flight | Maximum |
|---|---|---|---|---|---|---|
| 5 V buck (U3) | 59 | 86 | 76 | 116 | 113 | 150 |
| 9 V buck (U9) | 41 | 69 | 95 | 136 | 109 | 150 |
| 3.3 V LDO (U5) | 50 | 78 | 65 | 106 | 92 | 150 |
| MCU (U1) | 53 | 83 | 61 | 105 | 83 | 125 |
| IMU (U7) | 38 | 65 | 48 | **88** | 62 | 85 |
| Barometer (U8) | 36 | 63 | 43 | 82 | 54 | 85 |

These runs are on v14, where the 9 V buck was an LMR51610 at 0.8 A. In v17 it is an LMR51635 rated 2 A, but the video connector passes 1 A per contact, so I ran the cases again on v17 with 1 A: 0.73 W in the buck (switching loss estimated for 2 A and kept whole, on the safe side) and 0.12 W in its inductor.

| °C inside the chip, v14 → v17 | In flight | With video, in flight | With video, on the bench | Everything at maximum, in flight |
|---|---|---|---|---|
| 9 V buck (U9) | 41 → 41 | 95 → 87 | 136 → 127 | 109 → 102 |
| IMU (U7) | 38 → 38 | 48 → 48 | **88 → 87** | 62 → 61 |

The buck runs cooler at a higher current because its package moves heat into the board better (24.1 °C/W from junction to board, against 36.6). The IMU on the bench with video is still over 85 °C, so that case still needs a fan.

On a 40 °C day, add about 15 °C. With everything at maximum and no airflow, 4.41 W, almost every chip goes over its limit. That is not a real use case, but it has to be avoided on the bench.

![Margin of each chip against its maximum](../img/thermal-margin.png)

### The case that fails

With a video transmitter on the bench, the 9 V buck becomes the hottest point and the IMU ends up over its 85 °C maximum.

![Bench case with a video transmitter](../img/thermal-video.jpg)

It takes 8 minutes to get there, so the rule is simple: no more than 5 minutes on the bench without a fan.

![Temperature against time](../img/thermal-time.png)

### Inside the model

![Mesh of the whole board](../img/thermal-mesh.jpg)
*Cells of 0.25 mm, and 0.125 mm around the 5 V buck.*

![Mesh detail around the 5 V buck](../img/thermal-mesh-detail.jpg)
*Each part touches the board only through its pads.*

![Section through the 5 V buck](../img/thermal-section.jpg)
*Section through the 5 V buck. The board has almost the same temperature on both sides. The jump is between the board and the inside of each chip.*

![Bench case, bottom side](../img/thermal-bottom.jpg)
*Bottom side. The MCU sends three quarters of its heat to the board through its pins.*

- **Chips:** each one has two thermal resistances, to the board and to its top. Those of the MCU and both bucks come from their datasheets. The LDO manufacturer does not give the first one, so it is assumed.
- **Still air:** natural convection formulas for each side, plus radiation, which carries 45 % of the heat on the bench.
- **Propeller airflow:** 40 W/m²K, assumed, about 4 m/s.

### Can it be trusted?

| Check | Result |
|---|---|
| Energy | 1.590 W in, 1.590 W out |
| Each powered chip | Heat going down plus heat going up equals its losses |
| An earlier, simpler model with only the board | 65.3 °C at the IMU, against 65.4 °C |
| Finer mesh, from 0.5 to 0.25 mm | The IMU moves 0.6 °C and the 5 V buck 4.2 °C |
| Air formulas 30 % off in either direction | IMU at 61 to 72 °C on the bench, 36 to 43 °C in flight |

The air is what matters most, and it is also the least certain. The model leaves out the cables, which take some heat away, and the ESC underneath, which may add some.

Next: [Mistakes](06-mistakes.md)
