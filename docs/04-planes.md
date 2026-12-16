# Copper planes

Planes go where the current is high: battery, ground, switch node and regulator outputs. Feedback, bootstrap and dividers stay as thin traces, because they carry almost no current.

## Buck converters

![Copper planes around the buck converters](../img/buck-planes.png)

| Plane | What TI asks for | Source |
|---|---|---|
| GND on the top side | Ground of the input and output capacitors joined to the GND pin on the top layer | LMR51635 datasheet (SLUSF64B) p. 22, LMR51610 datasheet (SLUSEY1B) p. 23 |
| Battery, 5 V, 9 V | VIN, VOUT and GND connections as wide as possible | Same pages |
| Switch node | Short, and only as wide as the current needs | Same pages |
| GND vias | A group of vias to take heat to the inner planes | Same pages |
| Battery on inner layer 3 | Not from TI. My decision, to reach both bucks from the battery input | Own |

The switch node is a compromise. More copper cools the chip better, but it also radiates more. I kept it small.

### State in v23

![Buck converter planes in v23, top and bottom sides, each plane outlined and named](../img/buck-planes-v23.jpg)

The first image in this section shows the v7 planes. Since then the 9 V block changed, so this is where each plane stands in v23:

- **5 V buck (U3):** its own planes for the battery input, switch node, ground and 5 V output, plus a ground plane under its output capacitors. The power selector after it has planes for the buck output, USB VBUS and the selected 5 V.
- **9 V buck (U9):** a battery input plane and, from v23, a 9 V output plane joining the inductor to two output capacitors. The switch node stays a short 0.6 mm track, 1.2 mm long, which is what TI asks for: short and only as wide as the current needs. The output reaches the video connector on inner layer 2 at 0.6 mm.
- **Ground of the 9 V buck:** up to v22, the chip's GND pin and the ground pads of its capacitors joined the top pour through thermal-relief spokes, so the switching loop from the input capacitor to the chip passed through 0.25 mm necks. From v23 they connect solid. TI asks for local top-side planes tied to the GND pin (SLUSF64B §8.4.1). Found while reviewing why one buck had its own planes and the other did not.
- **Bottom side:** battery from the pads to the ESC connector, ground for the TVS diode, and USB VBUS.
- **Inner layer 3:** a 16 × 13 mm battery island under both bucks.

Effect of the planes in simulation:

| | Without planes | With planes |
|---|---|---|
| 5 V buck, input loop inductance | 0.75 nH | 0.61 nH |
| 9 V buck, input loop inductance | 1.03 nH | 0.68 nH |
| 5 V buck, peak voltage at VIN | 55.2 V | 53.9 V |

An earlier version of this page gave 51.0 V and 48.4 V. Those figures were too low, and [Mistakes](06-mistakes.md) explains why. Planes alone were not enough to reach my 50.4 V target: that took one more capacitor.

## 5 V selector and 3.3 V LDO

![Copper planes around the 5 V selector and the LDO](../img/mux-ldo-planes.png)

These two parts carry the whole current of their rail, so they get planes too. USB power goes through inner layer 2, because the MCU pins block the way on the bottom.

The USB ESD protection carries signals and gets no planes. Its datasheet asks for it to be as close as possible to the connector. It ended up 5.8 mm away, since there are only 2.7 mm between the connector and the MCU and it does not fit there.

Next: [Simulations](05-simulations.md)
