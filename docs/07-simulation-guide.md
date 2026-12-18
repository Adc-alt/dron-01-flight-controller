# How to run these simulations on your own board

[Simulations](05-simulations.md) shows my results. This page explains the method, so that you can repeat it on another board. Everything uses free tools.

| Simulation | Question it answers | Tool | Difficulty |
|---|---|---|---|
| [1. Battery hot-plug](#1-battery-hot-plug) | Does plugging in the battery break the input? | ngspice | Easy |
| [2. Switching spike](#2-switching-spike-of-a-buck) | Is the buck layout tight enough? | FastHenry, ngspice | Medium |
| [3. Temperature](#3-temperature) | Which chip overheats, and when? | Elmer FEM | Medium to hard |
| [4. Magnetic field](#4-magnetic-field-at-a-sensor) | Is the sensor too close to the buck? | Own calculation, Python | Hard |

Start with the first one. It needs no layout, so you can do it before placing a single part.

## Three rules for all of them

1. **Estimate by hand first.** If the simulation is far from the estimate, find out why before you believe either of them.
2. **Test the model on a case with a known answer.** Each section below gives one.
3. **Change what you do not know.** If a value is a guess, run the lowest and the highest credible ones. Report the range, not one number.

## 1. Battery hot-plug

The battery leads are an inductor and the ceramic capacitors at the input have almost no losses. Together they ring when the connector touches, and the voltage overshoots the battery.

**What you need**

| Value | Where to get it | Mine |
|---|---|---|
| Battery voltage, fully charged | 4.2 V per cell | 25.2 V |
| Inductance of battery and leads | Roughly 1 nH per mm of wire, less if the two wires run together | 100 to 400 nH |
| Resistance of battery, leads and connector | Battery data, or a guess with a range | 15 to 60 mΩ |
| Input capacitance **at the battery voltage** | The manufacturer's DC bias curve, not the nominal value | 10 µF parts that are 4 µF at 25 V |
| TVS clamping | Datasheet, 8/20 µs values. This pulse lasts microseconds | 53.5 V at 43 A |

**By hand**

With C the total input capacitance, L and R the series inductance and resistance:

- damping: `ζ = (R / 2) · √(C / L)`
- peak voltage: `V = Vbat · (1 + e^(−πζ / √(1 − ζ²)))`
- peak current, upper bound: `I = Vbat · √(C / L)`

With 8.2 µF, 200 nH and 34 mΩ this gives 43 V from a 25 V battery. With little resistance the peak gets close to twice the battery voltage.

**In ngspice**

1. Put in series: a source that steps from 0 V to the battery voltage in 10 ns, the inductance, and the resistance. No spark and no contact bounce is the worst case.
2. Connect the input capacitors from that node to ground, each with its series resistance.
3. Run a transient of about 40 µs, with every voltage starting at zero. Read the peak.
4. Add the TVS as a diode with its breakdown voltage and its dynamic resistance.
5. Make the capacitance depend on voltage. In ngspice, a capacitor can be defined by its charge: `Q = f(V)`.
6. Add the electrolytic you are considering, with its series resistance and about 15 nH for its legs. Repeat for each candidate.
7. Sweep the inductance and the resistance over their ranges. Keep the worst peak.

**Check:** without the TVS and with a constant capacitor, the simulation must match the formula. Mine does, to 0.1 V.

**Compare with:** the voltage rating of the input capacitors, the maximum input of each regulator, and the peak current of the TVS.

## 2. Switching spike of a buck

When the high-side switch turns on, the current jumps from one path to another in about a nanosecond. The loop between the input capacitor and the chip has some inductance, and the fast current through it makes a voltage spike on the chip's pins.

### Step A: the loop inductance

**By hand.** For a track of length `l` and width `w`, over a ground plane at a distance `h`:

`L ≈ 1.26 nH/mm · h · l / w`

It only holds when the track is much wider than `h`. It is still useful, because it shows what matters: short, wide, and with the ground plane close. My plane is 0.1 mm below the top side.

**In FastHenry.** It computes the inductance of copper shapes that you describe as straight bars.

1. Find the loop: positive pad of the input capacitor, VIN pin, GND pin, ground pad of the capacitor. Use the smallest capacitor, closest to the chip.
2. Measure the copper of that loop in KiCad: position, width and length of each piece, and the vias.
3. Describe it. Each track or plane becomes a grid of bars of the real copper thickness. I used the KiCad Python API to turn the copper into a grid. For one buck, a few rectangles drawn by hand are enough to start.
4. Add the ground plane of the next layer, at the distance your fab gives for its stackup. Without it the result is far too high.
5. Add the vias as vertical bars that join both layers.
6. Short the two pads of the capacitor. Its own inductance is added later.
7. Place the port between the VIN and GND pins. Solve at 100 MHz, where the fast edge lives.
8. The inductance is the imaginary part of the impedance divided by `2πf`.

Mine are 0.61 and 0.68 nH.

### Step B: the voltage spike

**By hand:** `ΔV = (L_loop + L_capacitor) · ΔI / Δt`

Do not forget the internal inductance of the capacitor, about 0.45 nH in a 1206 part. I did, and my first result was 6 V too low.

This formula gives a low estimate. The loop also rings with the capacitance of the switches. In my 5 V buck the formula adds 7 V and the simulation adds 12 V.

**In ngspice**

1. Input capacitor with its internal inductance and resistance, starting at the worst input voltage. I used the clamping voltage of the TVS.
2. Loop inductance in series, half on the VIN side and half on the ground side.
3. Two switches with the on-resistance from the datasheet, their output capacitance, and the dead time. Add the body diode to the low-side one.
4. A constant current source as the inductor. Its current does not change during the few nanoseconds of an edge.
5. A current edge of 1 ns. Most manufacturers do not publish this value, so treat it as an assumption and try others.
6. Measure the peak **between the pins of the chip**, not against the ideal ground.

**Check:** move inductance from the loop to the capacitor and keep the sum. The peak must stay the same.

**Compare with:** the absolute maximum of the VIN and SW pins. My target is 80 % of it.

## 3. Temperature

**What you need**

| Value | Where to get it |
|---|---|
| Power lost in each chip | LDO: `(Vin − Vout) · I`. Buck: efficiency curve of the datasheet, minus the loss in the inductor. MCU: supply current × voltage |
| Thermal resistance of each chip, to the board and to its top | Datasheet, `RθJB` and `RθJC(top)` |
| Copper of each layer | The board file |
| Conductivity | Copper 385 W/m·K. FR-4 0.8 along the board and 0.3 through it |

**By hand.** Average temperature rise of the whole board: `ΔT = P / (h · A)`. A is the area of both sides. For h, use about 15 W/m²·K for a board this small in still air, radiation included, and 40 with air from a propeller. My 1.59 W on 36 × 36 mm gives about 41 °C over ambient in still air. The simulation puts the IMU 40 °C over.

**In Elmer**

1. **Start with the board alone.** Make a box with one thin layer per copper layer and FR-4 between them.
2. Give each cell of a copper layer the conductivity of copper or FR-4, depending on what is there. A shortcut is to give the whole layer an average, according to how much of it is copper. It is fine for the board average and poor close to a hot chip.
3. Add the vias. They carry most of the heat through the board. Where there are many, raise the vertical conductivity of the FR-4 in proportion to the copper of their walls.
4. Put the power of each chip on the area of its pads.
5. On the outer faces set convection and radiation, with an emissivity of 0.9.
6. Solve the steady state. To see how long it takes to heat up, solve it again in time, with density and heat capacity.
7. Open the result in ParaView.
8. Inside of each chip: `T = T_board + P · RθJB`. This is on the safe side, because it ignores the heat that leaves through the top.

That is enough for a first answer. In my case the board alone gave the same IMU temperature as the full model. I then added the parts to the mesh, to get the chips themselves right.

**Checks**

- The heat that leaves through the faces must equal the power you put in.
- Halve the cell size. If the result changes by several degrees, the mesh is too coarse.
- Change the air coefficient by 30 % in both directions. This is the largest uncertainty, so give the result as a range.

**Compare with:** the maximum junction temperature of each chip, and the operating maximum of the sensors, which is often lower. My limit was the IMU, at 85 °C.

## 4. Magnetic field at a sensor

This is the hardest one, and the one I trust the least. If you only want to choose a position for the IMU, distance does most of the work: put it as far from the buck's input loop as you can, and keep an unbroken ground plane under that loop.

**The method**

1. Take the same loop as in step 2A, with its ground plane.
2. Find how the current spreads. At 100 MHz it follows the path of least inductance, not of least resistance, so in the plane it gathers under the track. I divided the copper into short bars, computed the inductance between every pair of them, and solved for the currents.
3. Add up the field of every bar with the Biot-Savart law, at the height of the sensor. I used 1 mm above the board.
4. Convert it into something you can compare: the voltage induced in a 1 mm² loop, `V = B · area / Δt`, with B the field produced by the current step and Δt the edge time.

Do not leave out the ground plane. Its current flows the opposite way and cancels much of the field.

**Checks**

- The inductance of your loop must match the one from FastHenry.
- A single straight wire must match the textbook formula.

**Compare with:** there is usually no published limit. I derived mine from the supply noise that the IMU tolerates, and [Simulations](05-simulations.md#magnetic-field-at-the-imu) explains how. Use the result to compare two placements, more than as a pass or fail.

## What none of this replaces

These models tell you which version of a layout is better, and which risk to look at first. They do not predict an EMC test, and they do not replace measuring the real board.

Back to the [README](../README.md)
