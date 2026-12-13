# Simulations

These are estimates to decide the layout, not measurements. They use the real copper of board v7, before the 5 V selector and the 3.3 V LDO were placed.

## Switching spikes

FastHenry gives the loop inductance and ngspice the spike, with the TVS clamping at 42.1 V and 1 ns edges. TI does not publish the edge speed, so 1 ns is an assumption.

| Regulator | Peak at SW | Peak at VIN | My target | Absolute maximum |
|---|---|---|---|---|
| 5 V buck, 3.5 A | 46.4 V | 48.4 V | 50.4 V | 63 V |
| 9 V buck, 1 A | 44.3 V | 45.0 V | 56 V | 70 V |

The target is 80 % of the absolute maximum.

## Magnetic field at the IMU

![Near magnetic field of each buck converter](../img/near-field.png)
*Voltage induced in a 1 mm² loop, 1 mm above the top side, during a 1 ns edge. Log scale. The red line is my 7 mV/mm² limit.*

How much is too much? TDK does not publish a magnetic field limit for the ICM-45686. It does give a maximum supply noise: 50 mV peak to peak, up to 1 MHz (DS-000577, section 3.3.2).

So I derived a limit. In the worst case the whole IMU body, 3 × 2.5 mm, acts as a single loop: 50 mV / 7.5 mm² ≈ 7 mV/mm².

| Check | Board v6 | Board v7 | Limit |
|---|---|---|---|
| Field from the 5 V buck at the IMU | 8.2 mV/mm² | 3.5 mV/mm² | 7 (own) |
| Field from the 9 V buck at the IMU | 1.6 mV/mm² | 1.7 mV/mm² | 7 (own) |
| IMU supply noise at 1.1 MHz | 0.3 mV | 0.12 mV | 50 mV (TDK) |

What this does not prove: the TDK limit stops at 1 MHz, just below the switching frequency, and says nothing about 1 ns spikes. The map includes only the input loop and one ground plane, so it does not predict an EMC test either. The real answer will come from the bench, comparing gyro noise with the bucks idle and at full load.

## Temperature

![Surface temperature at full load](../img/thermal.png)
*Top copper at full load, 25 °C ambient.*

Estimated junction temperature, from the average to the hottest pad. The maximum for both chips is 150 °C.

| Case | 5 V buck | 9 V buck |
|---|---|---|
| Full load, still air | 140–154 °C | 139–148 °C |
| Full load, propeller airflow | 100–113 °C | 99–108 °C |
| Typical load, still air | 98–106 °C | 122–131 °C |
| Typical load, propeller airflow | 69–76 °C | 92–101 °C |

With airflow it passes. **At full load in still air it does not**: the 5 V buck goes over its limit.

The main cause is size. The board has 3.1 W to lose through 26 cm² of surface, which heats all of it to about 89 °C. Planes and vias only take off 2 to 9 °C. The plan is more copper in phase 5, and a fan for full-load bench tests.

The 9 V buck also goes over the 125 °C that TI recommends in its layout guide when there is no airflow, even at typical load.

The 5 V selector and the 3.3 V LDO are not in this run. They add up to 1.3 W, so the real board will run hotter than the table says. That simulation is the next one.

Next: [Mistakes](06-mistakes.md)
