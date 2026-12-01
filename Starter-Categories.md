# Starter Categories

*Version 0.7.0 and later.*

No part categories yet? One click creates a ready-made electronics category tree, with parameter templates on every leaf, named after DigiKey's own parameter names. Received parts then land in the right category with their parameters filled.

Open **Scan & Receive > Starter categories**.

![The Starter categories tab: families as cards with their leaves ticked, Resistors / SMD expanded to its templates with units and status badges, and a hand-made Capacitors flagged "exists but is not structural"](images/starter-categories-tab.png)

1. **Tick what you stock.** A family's box ticks or clears all its leaves. Leaves marked optional start unticked.
2. **Expand a leaf** to see its templates, their units and a badge:
   - **new**: it will be created;
   - **exists**: it is reused;
   - **conflict**: it is skipped. Hover the badge for the reason.
3. **Under:** pick where the families go. The default is the top level.
4. Press **Create selected**. A summary shows what will be created, what exists already and what is skipped:

![The summary before Create: counts of new, existing and skipped categories, templates and category parameters, the category to be made structural, and the conflicting Resistance template](images/starter-categories-confirm.png)

5. Press **Create**. The result replaces the summary, and the badges turn to **exists**:

![The result: created counts, Capacitors made structural, and the Resistance links skipped](images/starter-categories-result.png)

Running it again creates nothing. You can come back later to add a family you skipped.

## The rules

- **Two levels:** *Family / Leaf*, for example `Capacitors / MLCC`. There is no grouping level above the families.
- **Parents are structural, leaves are not.** Every category with children (a family) is created **structural**, so no part can be filed there. Parts go in the leaves.
- **Templates sit on leaves only.** InvenTree gives a new part the templates of its category *and of every parent*, so a template on a family would land on every leaf.
- **Units only where a value is one number:** `ohm`, `F`, `H`, `V`, `A`, `W`, `Hz`, with no prefix, so InvenTree can sort and filter by value.
  - Everything else is text, for example Tolerance ("±1%") or values with a test condition ("1.1 V @ 1 A").
- **Every new template** is for parts (model type Part) and enabled.
- **Nothing is deleted.** Nothing existing is changed, except a category you tick **Make structural** (below).

### What already exists

| You have... | What happens |
|---|---|
| A category with the same name in the same place (letter case aside) | It is reused, with its description. |
| A template with the same name (letter case aside) and the same units | It is reused and linked. Units that convert 1:1 agree, such as `Ω` and `ohm`. |
| A template with **other units**, or disabled, a checkbox, or for another model | It is a **conflict**: reported, never changed, and not linked. |
| A **leaf that is structural** | It is a **conflict**: parts cannot be filed there, so no templates are linked to it. |
| A **family, or the Under parent, that is not structural** | It is flagged *exists but is not structural*, and a **Make structural** tick appears, unticked. |

**Make structural** is the only change ever made to something that exists.

- It happens only when you tick it.
- InvenTree allows it only while no part sits directly in that category. Parts in its subcategories are fine.
- If parts sit directly in it, the tab says how many, and the category is left as it is. Move those parts into a leaf first if you want it structural.

### Rectifiers and Schottky diodes

DigiKey files both under one category, *Diodes - Rectifiers - Single*. The tree keeps separate **Diodes / Rectifier** and **Diodes / Schottky** leaves.

When you receive a diode:

- BinGoblin preselects the category you last picked for that DigiKey category.
- A DigiKey Schottky diode therefore goes to whichever of the two leaves you used last.
- Change the pick on the card when needed.

### Who can create

To create the tree, a user must be a superuser, or have **both**:

- a **staff** account, because InvenTree lets only staff create parameter templates;
- the **`part_category.add`** role.

Anyone signed in can look at the tab. See [[Permissions]].

## The tree

17 families, 74 leaves and 173 parameter templates. Leaves marked \* are optional and start unticked.

| Family | Leaves |
|---|---|
| **Resistors** | SMD, Through-Hole, Current Sense, Arrays, Potentiometers, Thermistors\* |
| **Capacitors** | MLCC, Electrolytic, Polymer, Tantalum, Film, Supercapacitors\* |
| **Inductors** | Power, Ferrite Beads, Common Mode Chokes\* |
| **Timing** | Crystals, Oscillators |
| **Protection** | Fuses, Resettable Fuses (PTC), Fuse Holders\*, Varistors\* |
| **Diodes** | Rectifier, Schottky, Zener, TVS-ESD, LED |
| **Transistors** | BJT, MOSFET, IGBT-Other\* |
| **ICs** | Microcontrollers, Power - LDO, Power - DC-DC, Power - Battery, Power - Gate Drivers, Motor Drivers, Amplifiers, Interface, Logic, Memory, ADC-DAC, Sensors, RF-Wireless, Clock-Timing, Optocouplers-Isolators, Other |
| **Connectors** | Headers-Sockets, Wire-to-Board, USB, Terminal Blocks, FFC-FPC, Board-to-Board\*, Power-Barrel |
| **Switches** | Tactile, Slide-Toggle-Rocker |
| **Relays** | Signal-Power, Solid State |
| **Electromechanical** | Buzzers-Speakers, Fans |
| **Optoelectronics** | Displays, Light Pipes-Lenses\* |
| **Modules** | Dev Boards, Wireless, Power, Sensor-Breakout |
| **Hardware** | Screws-Bolts, Nuts-Washers, Standoffs-Spacers, Enclosures-Mounting |
| **Cables** | Hook-up Wire, Multi-conductor, Assemblies, Heat Shrink-Sleeving |
| **PCBs** | Bare Boards, Stencils-Panels |

<details>
<summary>Templates per leaf</summary>

Most leaves also get these **common three**: **Package / Case**, **Mounting Type** and **Operating Temperature**. They are written as "+ common three" below. Leaves without it list their templates in full.


**Resistors**

| Leaf | Templates |
|---|---|
| SMD | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Temperature Coefficient, Composition + common three |
| Through-Hole | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Composition, Temperature Coefficient + common three |
| Current Sense | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Temperature Coefficient + common three |
| Arrays | Resistance (`ohm`), Tolerance, Number of Resistors, Circuit Type, Power Per Element (`W`) + common three |
| Potentiometers | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Number of Turns, Taper, Adjustment Type + common three |
| Thermistors | — + common three |

**Capacitors**

| Leaf | Templates |
|---|---|
| MLCC | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), Temperature Coefficient + common three |
| Electrolytic | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Ripple Current @ Low Frequency, Ripple Current @ High Frequency, Lifetime @ Temp., Impedance (`ohm`) + common three |
| Polymer | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Ripple Current @ High Frequency, Lifetime @ Temp. + common three |
| Tantalum | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Type + common three |
| Film | Capacitance (`F`), Tolerance, Voltage Rating - AC (`V`), Voltage Rating - DC (`V`), Dielectric Material + common three |
| Supercapacitors | — + common three |

**Inductors**

| Leaf | Templates |
|---|---|
| Power | Inductance (`H`), Tolerance, Current Rating (Amps) (`A`), Current - Saturation (Isat) (`A`), DC Resistance (DCR) (`ohm`), Shielding + common three |
| Ferrite Beads | Impedance @ Frequency, Current Rating (Amps) (`A`), DC Resistance (DCR) (`ohm`), Number of Lines + common three |
| Common Mode Chokes | — + common three |

**Timing**

| Leaf | Templates |
|---|---|
| Crystals | Frequency (`Hz`), Frequency Tolerance, Load Capacitance (`F`), ESR (Equivalent Series Resistance) (`ohm`) + common three |
| Oscillators | Frequency (`Hz`), Frequency Stability, Voltage - Supply, Output, Type + common three |

**Protection**

| Leaf | Templates |
|---|---|
| Fuses | Current Rating (Amps) (`A`), Voltage Rating - DC (`V`), Voltage Rating - AC (`V`), Response Time, Breaking Capacity + common three |
| Resettable Fuses (PTC) | Current - Hold (Ih) (Max) (`A`), Current - Trip (It) (`A`), Voltage - Max (`V`), Resistance - Initial (`ohm`) + common three |
| Fuse Holders | Mounting Type |
| Varistors | — + common three |

**Diodes**

| Leaf | Templates |
|---|---|
| Rectifier | Voltage - DC Reverse (Vr) (Max) (`V`), Current - Average Rectified (Io) (`A`), Voltage - Forward (Vf) (Max) @ If, Reverse Recovery Time (trr), Diode Configuration + common three |
| Schottky | Voltage - DC Reverse (Vr) (Max) (`V`), Current - Average Rectified (Io) (`A`), Voltage - Forward (Vf) (Max) @ If, Diode Configuration + common three |
| Zener | Voltage - Zener (Nom) (Vz) (`V`), Tolerance, Power - Max (`W`), Impedance (Max) (Zzt) (`ohm`) + common three |
| TVS-ESD | Voltage - Reverse Standoff (Typ) (`V`), Voltage - Breakdown (Min) (`V`), Voltage - Clamping (Max) @ Ipp, Current - Peak Pulse (10/1000µs) (`A`), Power - Peak Pulse (`W`), Type, Unidirectional / Bidirectional + common three |
| LED | Color, Wavelength - Dominant, Voltage - Forward (Vf) (Typ) (`V`), Current - Test (`A`), Millicandela Rating, Lens Style + common three |

**Transistors**

| Leaf | Templates |
|---|---|
| BJT | Transistor Type, Current - Collector (Ic) (Max) (`A`), Voltage - Collector Emitter Breakdown (Max) (`V`), DC Current Gain (hFE) (Min) @ Ic, Vce, Power - Max (`W`), Frequency - Transition (`Hz`) + common three |
| MOSFET | FET Type, Drain to Source Voltage (Vdss) (`V`), Current - Continuous Drain (Id) @ 25°C (`A`), Rds On (Max) @ Id, Vgs, Vgs(th) (Max) @ Id, Gate Charge (Qg) (Max) @ Vgs, Power Dissipation (Max) (`W`) + common three |
| IGBT-Other | — + common three |

**ICs**

| Leaf | Templates |
|---|---|
| Microcontrollers | Core Processor, Core Size, Speed (`Hz`), Number of I/O, Voltage - Supply (Vcc/Vdd), Program Memory Size, RAM Size, Connectivity + common three |
| Power - LDO | Output Type, Number of Regulators, Voltage - Input (Max) (`V`), Voltage - Output (Min/Fixed) (`V`), Current - Output (`A`), Voltage Dropout (Max) + common three |
| Power - DC-DC | Topology, Output Configuration, Voltage - Input (Min) (`V`), Voltage - Input (Max) (`V`), Voltage - Output (Min/Fixed) (`V`), Current - Output (`A`), Frequency - Switching (`Hz`) + common three |
| Power - Battery | Battery Chemistry, Function, Charge Current - Max (`A`), Voltage - Supply, Interface + common three |
| Power - Gate Drivers | Driven Configuration, Channel Type, Number of Drivers, Gate Type, Voltage - Supply, Current - Peak Output (Source, Sink) + common three |
| Motor Drivers | Motor Type - Stepper, Motor Type - AC, DC, Function, Output Configuration, Voltage - Supply, Current - Output (`A`), Interface + common three |
| Amplifiers | Amplifier Type, Number of Circuits, Gain Bandwidth Product (`Hz`), Slew Rate, Voltage - Supply, Single/Dual (±), Current - Input Bias + common three |
| Interface | Type, Protocol, Number of Drivers/Receivers, Data Rate, Voltage - Supply + common three |
| Logic | Logic Type, Number of Circuits, Number of Inputs, Voltage - Supply, Logic Level - Low/High + common three |
| Memory | Memory Type, Memory Format, Technology, Memory Size, Memory Interface, Clock Frequency (`Hz`) + common three |
| ADC-DAC | Number of Bits, Sampling Rate (Per Second), Number of Inputs/Outputs, Interface, Reference Type + common three |
| Sensors | Sensor Type, Output Type, Interface, Voltage - Supply, Sensing Range + common three |
| RF-Wireless | Frequency (`Hz`), Protocol, Modulation, Sensitivity, Power - Output, Voltage - Supply + common three |
| Clock-Timing | Type, PLL, Number of Circuits, Frequency - Max (`Hz`), Voltage - Supply + common three |
| Optocouplers-Isolators | Number of Channels, Voltage - Isolation, Output Type, Current Transfer Ratio (Min) + common three |
| Other | — + common three |

**Connectors**

| Leaf | Templates |
|---|---|
| Headers-Sockets | Number of Positions, Pitch - Mating, Number of Rows, Gender, Contact Finish, Current Rating (Amps) (`A`), Mounting Type |
| Wire-to-Board | Connector Type, Number of Positions, Pitch - Mating, Current Rating (Amps) (`A`), Contact Type, Mounting Type |
| USB | Connector Type, USB Type, Number of Positions, Current Rating (Amps) (`A`), Mounting Type |
| Terminal Blocks | Number of Positions, Pitch, Wire Gauge, Current Rating (Amps) (`A`), Voltage Rating (`V`), Mounting Type |
| FFC-FPC | Number of Positions, Pitch, Contact Type, Flip Lock, Current Rating (Amps) (`A`), Mounting Type |
| Board-to-Board | Mounting Type |
| Power-Barrel | Mounting Type |

**Switches**

| Leaf | Templates |
|---|---|
| Tactile | Circuit, Actuator Height, Operating Force, Voltage Rating - DC (`V`), Current Rating (Amps) (`A`), Mounting Type |
| Slide-Toggle-Rocker | Circuit, Switch Function, Voltage Rating - DC (`V`), Current Rating (Amps) (`A`), Mounting Type |

**Relays**

| Leaf | Templates |
|---|---|
| Signal-Power | Coil Voltage (`V`), Contact Form, Contact Rating (Current) (`A`), Switching Voltage, Coil Current (`A`), Mounting Type |
| Solid State | Output Type, Voltage - Load, Current - Output (`A`), Voltage - Input, Mounting Type |

**Electromechanical**

| Leaf | Templates |
|---|---|
| Buzzers-Speakers | — |
| Fans | — |

**Optoelectronics**

| Leaf | Templates |
|---|---|
| Displays | Display Type, Diagonal Screen Size, Resolution, Interface, Voltage - Supply |
| Light Pipes-Lenses | — |

**Modules**

| Leaf | Templates |
|---|---|
| Dev Boards | Main Purpose, Core Processor, Platform, Interface |
| Wireless | Protocol, Frequency (`Hz`), Antenna Type, Interface |
| Power | Voltage - Input (Min) (`V`), Voltage - Input (Max) (`V`), Voltage - Output (`V`), Current - Output (`A`), Power (Watts) (`W`) |
| Sensor-Breakout | — |

**Hardware**

| Leaf | Templates |
|---|---|
| Screws-Bolts | Thread Size, Length, Head Type, Drive Style, Material |
| Nuts-Washers | — |
| Standoffs-Spacers | Thread Size, Length, Type, Material |
| Enclosures-Mounting | — |

**Cables**

| Leaf | Templates |
|---|---|
| Hook-up Wire | Wire Gauge, Number of Conductors, Color, Voltage - Rated (`V`), Length |
| Multi-conductor | — |
| Assemblies | — |
| Heat Shrink-Sleeving | — |

**PCBs**

| Leaf | Templates |
|---|---|
| Bare Boards | — |
| Stencils-Panels | — |

</details>

Template names are DigiKey's parameter names, so a receive fills them without any mapping. See [[Parameters]] for how values are stored.
