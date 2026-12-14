# Simulations

These are estimates to decide the layout, not measurements. They use the real copper of board v14, with every part placed and routed.

## Switching spikes

FastHenry gives the loop inductance and ngspice the spike, with the TVS clamping at 42.1 V and 1 ns edges. TI does not publish the edge speed, so 1 ns is an assumption.

| Regulator | Peak at SW | Peak at VIN | My target | Absolute maximum |
|---|---|---|---|---|
| 5 V buck, 3.5 A | 47.1 V | 48.9 V | 50.4 V | 63 V |
| 9 V buck, 1 A | 45.1 V | 45.9 V | 56 V | 70 V |

The target is 80 % of the absolute maximum. With a full 6S battery, 25.2 V, the peaks at VIN are 32.0 V and 28.5 V.

The 5 V buck got there thanks to a 100 nF capacitor next to its pins. Without it, the peak was 54 V. A large ceramic capacitor has its own internal inductance, and a small one beside the chip gives the fast current a shorter way round.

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
