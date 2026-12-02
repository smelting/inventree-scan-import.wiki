# Starter Categories

*Version 0.7.0 and later.*

No part categories yet? One click creates a ready-made electronics category tree, with parameter templates on every leaf, named after DigiKey's own parameter names. Received parts then land in the right category with their parameters filled.

Open **BinGoblin > Settings > Starter categories**.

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

### After a BinGoblin update

A newer BinGoblin may add templates to leaves you already created. It never renames or removes one. Open the tab again: a leaf with additions shows **+N new parameters**, and **Create** adds only those templates and links. Nothing you have is changed.

![Resistors / Thermistors made by an older version: "+8 new parameters", with Resistance, Tolerance and the B values marked new and the common three marked exists](images/starter-categories-update.png)

![The summary before Create, naming the parameters each existing category gets](images/starter-categories-update-confirm.png)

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
- Starter categories suggest nothing here, because both leaves list that DigiKey category.

### Other suppliers' names

DigiKey, LCSC and Mouser sometimes name the same parameter or category differently. The tree records each supplier's names, and the receive uses them in two ways.

- **Starter aliases.** A DigiKey, LCSC or Mouser parameter whose name differs from the template's can still fill it. For example, DigiKey's "Breaking Capacity" fills **Breaking Capacity @ Rated Voltage**, and LCSC's "Power(Watts)" fills **Power (Watts)**. The card labels it *matched by starter alias*.
  - Some aliases count only in certain supplier categories. LCSC's "Resistance @ 25℃" fills **Resistance** for an NTC or PTC thermistor, but not for a resettable fuse, where it means something else.
  - This happens only when you already have that template and it is enabled. A receive never creates a template.
  - An alias wins over a template named like the alias and over a mapping remembered from earlier: LCSC's "Package" fills **Package / Case** even where a "Package" template exists. Your pick on the card wins over an alias; only an exact name match among the category's own templates cannot be remapped.
- **One template per quantity.** Each quantity has one template in the tree; the other names suppliers give it are aliases. "Voltage Rating" is an alias of **Voltage - Rated**, "Pitch - Mating" of **Pitch**, "Power - Max" and "Power Dissipation (Max)" of **Power (Watts)**, "Number of Circuits" of **Number of Channels**, "Contact Rating (Current)" of **Current Rating (Amps)**, "Voltage - Supply (Vcc/Vdd)" of **Voltage - Supply**. Every leaf lists only the one template. A category made by an older version that still links "Voltage Rating" keeps it: **Create** counts it as the leaf's Voltage - Rated and adds nothing beside it. To merge old duplicates, see [[Parameters#duplicate-parameters]].
- **Suggested category.** Sometimes nobody has picked a category for a part's DigiKey, LCSC or Mouser category yet. If exactly one of your starter leaves lists that category, the card preselects it and labels it *suggested by starter categories*.
  - The bag cannot be received until you press **Use it** or pick another category. Your pick is then remembered as usual.
  - This works whether the tree sits at the top level or under a parent category.
- **Names that differ between suppliers.** The leaf names stay the same, and a few descriptions explain the differences:
  - DigiKey and LCSC put ferrite beads under *Filters*.
  - DigiKey and LCSC use "Wire to Board" for screw terminal blocks. Those belong in **Connectors / Terminal Blocks**, not **Connectors / Wire-to-Board**.
- **Mouser.** Mouser's category names are used the same way: a Mouser bag whose category one starter leaf lists gets that leaf suggested.
- **Sources.** DigiKey names come from open-source DigiKey tools. LCSC names come from LCSC's own product data. Mouser categories come from a Mouser category-tree export used by Binner.

### Who can create

To create the tree, a user must be a superuser, or have **both**:

- a **staff** account, because InvenTree lets only staff create parameter templates;
- the **`part_category.add`** role.

Anyone signed in can look at the tab. See [[Permissions]].

## The tree

17 families, 74 leaves and 217 parameter templates. Leaves marked \* are optional and start unticked.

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
<summary>Templates and supplier categories per leaf</summary>

Most leaves also get these **common three**: **Package / Case**, **Mounting Type** and **Operating Temperature**. They are written as "+ common three" below. Leaves without it list their templates in full.

The **Supplier categories** column lists where DigiKey, LCSC and Mouser file the same parts. "—" means the supplier has no matching category, or none was found.


**Resistors**

| Leaf | Templates | Supplier categories |
|---|---|---|
| SMD | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Temperature Coefficient, Composition + common three | DigiKey: Chip Resistor - Surface Mount<br>LCSC: Chip Resistor - Surface Mount<br>Mouser: Thick Film Resistors - SMD; Thin Film Resistors - SMD |
| Through-Hole | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Composition, Temperature Coefficient + common three | DigiKey: Through Hole Resistors; Chassis Mount Resistors<br>LCSC: Through Hole Resistors<br>Mouser: Metal Film Resistors - Through Hole |
| Current Sense | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Temperature Coefficient + common three | Mouser: Current Sense Resistors - SMD |
| Arrays | Resistance (`ohm`), Tolerance, Number of Resistors, Circuit Type, Power Per Element (`W`) + common three | DigiKey: Resistor Networks, Arrays<br>LCSC: Resistor Networks, Arrays<br>Mouser: Resistor Networks & Arrays |
| Potentiometers | Resistance (`ohm`), Tolerance, Power (Watts) (`W`), Number of Turns, Taper, Adjustment Type + common three | DigiKey: Trimmer Potentiometers; Rotary Potentiometers, Rheostats; Slide Potentiometers<br>LCSC: Trimmer Potentiometers<br>Mouser: Trimmer Resistors - SMD; Trimmer Resistors - Through Hole; Potentiometers |
| Thermistors | Resistance (`ohm`), Tolerance, B25/50, B25/75, B25/85, B25/100, B Value Tolerance, Power (Watts) (`W`) + common three | DigiKey: NTC Thermistors; PTC Thermistors<br>LCSC: NTC Thermistors; PTC Thermistors<br>Mouser: NTC Thermistors; PTC Thermistors |

**Capacitors**

| Leaf | Templates | Supplier categories |
|---|---|---|
| MLCC | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), Temperature Coefficient + common three | DigiKey: Ceramic Capacitors<br>LCSC: Ceramic Capacitors<br>Mouser: Multilayer Ceramic Capacitors MLCC - SMD/SMT; Multilayer Ceramic Capacitors MLCC - Leaded |
| Electrolytic | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Ripple Current @ Low Frequency, Ripple Current @ High Frequency, Lifetime @ Temp., Impedance (`ohm`) + common three | DigiKey: Aluminum Electrolytic Capacitors<br>LCSC: Aluminum Electrolytic Capacitors<br>Mouser: Aluminum Electrolytic Capacitors - Radial Leaded; Aluminum Electrolytic Capacitors - SMD |
| Polymer | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Ripple Current @ High Frequency, Lifetime @ Temp. + common three | DigiKey: Aluminum - Polymer Capacitors; Tantalum - Polymer Capacitors<br>Mouser: Aluminum Organic Polymer Capacitors; Tantalum Capacitors - Polymer |
| Tantalum | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Type + common three | DigiKey: Tantalum Capacitors<br>LCSC: Tantalum Capacitors<br>Mouser: Tantalum Capacitors - Solid SMD |
| Film | Capacitance (`F`), Tolerance, Voltage Rating - AC (`V`), Voltage Rating - DC (`V`), Dielectric Material + common three | DigiKey: Film Capacitors<br>Mouser: Film Capacitors |
| Supercapacitors | Capacitance (`F`), Tolerance, Voltage - Rated (`V`), ESR (Equivalent Series Resistance) (`ohm`), Lifetime @ Temp., Size / Dimension + common three | DigiKey: Electric Double Layer Capacitors (EDLC), Supercapacitors<br>Mouser: Supercapacitors / Ultracapacitors |

**Inductors**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Power | Inductance (`H`), Tolerance, Current Rating (Amps) (`A`), Current - Saturation (Isat) (`A`), DC Resistance (DCR) (`ohm`), Shielding + common three | DigiKey: Fixed Inductors<br>LCSC: Fixed Inductors<br>Mouser: Fixed Inductors |
| Ferrite Beads | Impedance @ Frequency, Current Rating (Amps) (`A`), DC Resistance (DCR) (`ohm`), Number of Lines + common three | DigiKey: Ferrite Beads and Chips<br>LCSC: Ferrite Beads and Chips<br>Mouser: Ferrite Beads |
| Common Mode Chokes | Filter Type, Number of Lines, Inductance @ Frequency, Impedance @ Frequency, Current Rating (Amps) (`A`), DC Resistance (DCR) (`ohm`), Voltage Rating - DC (`V`) + common three | DigiKey: Common Mode Chokes<br>LCSC: Common Mode Chokes<br>Mouser: Common Mode Filters / Chokes |

**Timing**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Crystals | Frequency (`Hz`), Frequency Tolerance, Load Capacitance (`F`), ESR (Equivalent Series Resistance) (`ohm`) + common three | DigiKey: Crystals<br>LCSC: Crystals<br>Mouser: Crystals |
| Oscillators | Frequency (`Hz`), Frequency Stability, Voltage - Supply, Output, Type + common three | DigiKey: Oscillators<br>Mouser: Standard Clock Oscillators |

**Protection**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Fuses | Current Rating (Amps) (`A`), Voltage Rating - DC (`V`), Voltage Rating - AC (`V`), Response Time, Breaking Capacity @ Rated Voltage + common three | DigiKey: Fuses<br>Mouser: Surface Mount Fuses; Cartridge Fuses |
| Resettable Fuses (PTC) | Current - Hold (Ih) (Max) (`A`), Current - Trip (It) (`A`), Voltage - Max (`V`), Resistance - Initial (Ri) (Min) (`ohm`) + common three | DigiKey: PTC Resettable Fuses<br>LCSC: PTC Resettable Fuses<br>Mouser: Resettable Fuses - PPTC |
| Fuse Holders | Fuseholder Type, Fuse Type, Fuse Size, Current Rating (Amps) (`A`), Voltage - Rated (`V`), Number of Channels, Mounting Type | DigiKey: Fuseholders<br>LCSC: Fuseholders<br>Mouser: Fuse Holders |
| Varistors | Varistor Voltage (Typ) (`V`), Voltage Rating - AC (`V`), Voltage Rating - DC (`V`), Energy, Current - Surge (`A`), Capacitance @ Frequency, Voltage - Clamping (Max) @ Ipp + common three | DigiKey: TVS - Varistors, MOVs; Varistors, MOVs<br>LCSC: Varistors, MOVs<br>Mouser: Varistors |

**Diodes**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Rectifier | Voltage - DC Reverse (Vr) (Max) (`V`), Current - Average Rectified (Io) (`A`), Voltage - Forward (Vf) (Max) @ If, Reverse Recovery Time (trr), Technology + common three | DigiKey: Single Diodes; Diodes - Rectifiers - Single; Diode Arrays; Diodes - Rectifiers - Arrays<br>LCSC: Single Diodes<br>Mouser: Rectifiers |
| Schottky | Voltage - DC Reverse (Vr) (Max) (`V`), Current - Average Rectified (Io) (`A`), Voltage - Forward (Vf) (Max) @ If, Technology + common three | DigiKey: Single Diodes; Diodes - Rectifiers - Single; Diode Arrays; Diodes - Rectifiers - Arrays<br>LCSC: Single Diodes<br>Mouser: Schottky Diodes & Rectifiers |
| Zener | Voltage - Zener (Nom) (Vz) (`V`), Tolerance, Power (Watts) (`W`), Impedance (Max) (Zzt) (`ohm`) + common three | DigiKey: Single Zener Diodes; Diodes - Zener - Single<br>LCSC: Single Zener Diodes<br>Mouser: Zener Diodes |
| TVS-ESD | Voltage - Reverse Standoff (Typ) (`V`), Voltage - Breakdown (Min) (`V`), Voltage - Clamping (Max) @ Ipp, Current - Peak Pulse (10/1000µs) (`A`), Power - Peak Pulse (`W`), Type, Unidirectional Channels, Bidirectional Channels, Capacitance @ Frequency + common three | DigiKey: TVS Diodes; TVS - Diodes<br>LCSC: TVS Diodes<br>Mouser: ESD Suppressors / TVS Diodes; TVS Diodes / ESD Suppressors |
| LED | Color, Wavelength - Dominant, Voltage - Forward (Vf) (Typ) (`V`), Current - Test (`A`), Millicandela Rating, Lens Style + common three | DigiKey: LED Indication - Discrete<br>LCSC: LED Indication - Discrete<br>Mouser: Standard LEDs - SMD; Standard LEDs - Through Hole |

**Transistors**

| Leaf | Templates | Supplier categories |
|---|---|---|
| BJT | Transistor Type, Current - Collector (Ic) (Max) (`A`), Voltage - Collector Emitter Breakdown (Max) (`V`), DC Current Gain (hFE) (Min) @ Ic, Vce, Power (Watts) (`W`), Frequency - Transition (`Hz`) + common three | DigiKey: Single Bipolar Transistors; Transistors - Bipolar (BJT) - Single<br>LCSC: Single Bipolar Transistors<br>Mouser: Bipolar Transistors - BJT |
| MOSFET | FET Type, Drain to Source Voltage (Vdss) (`V`), Current - Continuous Drain (Id) @ 25°C (`A`), Rds On (Max) @ Id, Vgs, Vgs(th) (Max) @ Id, Gate Charge (Qg) (Max) @ Vgs, Power (Watts) (`W`) + common three | DigiKey: Single FETs, MOSFETs; Transistors - FETs, MOSFETs - Single<br>LCSC: Single FETs, MOSFETs<br>Mouser: MOSFET |
| IGBT-Other | IGBT Type, Voltage - Collector Emitter Breakdown (Max) (`V`), Current - Collector (Ic) (Max) (`A`), Vce(on) (Max) @ Vge, Ic, Power (Watts) (`W`), Voltage - Off State (`V`), Current - On State (It (RMS)) (Max) (`A`), Current - Gate Trigger (Igt) (Max) (`A`) + common three | DigiKey: Single IGBTs; TRIACs; SCRs<br>LCSC: Single IGBTs; TRIACs<br>Mouser: IGBT Transistors |

**ICs**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Microcontrollers | Core Processor, Core Size, Speed (`Hz`), Number of I/O, Voltage - Supply, Program Memory Size, RAM Size, Connectivity + common three | DigiKey: Microcontrollers; Embedded - Microcontrollers<br>LCSC: Microcontrollers<br>Mouser: ARM Microcontrollers - MCU; 8-bit Microcontrollers - MCU |
| Power - LDO | Output Type, Number of Regulators, Voltage - Input (Max) (`V`), Voltage - Output (Min/Fixed) (`V`), Current - Output (`A`), Voltage Dropout (Max) + common three | DigiKey: Voltage Regulators - Linear, Low Drop Out (LDO) Regulators; PMIC - Voltage Regulators - Linear<br>LCSC: Voltage Regulators - Linear, Low Drop Out (LDO) Regulators<br>Mouser: LDO Voltage Regulators |
| Power - DC-DC | Topology, Output Configuration, Voltage - Input (Min) (`V`), Voltage - Input (Max) (`V`), Voltage - Output (Min/Fixed) (`V`), Current - Output (`A`), Frequency - Switching (`Hz`) + common three | DigiKey: Voltage Regulators - DC DC Switching Regulators; PMIC - Voltage Regulators - DC DC Switching Regulators<br>LCSC: Voltage Regulators - DC DC Switching Regulators<br>Mouser: Switching Voltage Regulators |
| Power - Battery | Battery Chemistry, Function, Charge Current - Max (`A`), Voltage - Supply, Interface + common three | DigiKey: Battery Chargers<br>LCSC: Battery Management<br>Mouser: Battery Management |
| Power - Gate Drivers | Driven Configuration, Channel Type, Number of Drivers, Gate Type, Voltage - Supply, Current - Peak Output (Source, Sink) + common three | DigiKey: Gate Drivers<br>LCSC: Gate Drivers<br>Mouser: Gate Drivers |
| Motor Drivers | Motor Type - Stepper, Motor Type - AC, DC, Function, Output Configuration, Voltage - Supply, Current - Output (`A`), Interface + common three | DigiKey: Motor Drivers, Controllers<br>LCSC: Motor Drivers, Controllers<br>Mouser: Motor / Motion / Ignition Controllers & Drivers |
| Amplifiers | Amplifier Type, Number of Channels, Gain Bandwidth Product (`Hz`), Slew Rate, Voltage - Supply, Current - Input Bias + common three | DigiKey: Instrumentation, Op Amps, Buffer Amps; Linear - Amplifiers - Instrumentation, OP Amps, Buffer Amps<br>LCSC: Instrumentation, Op Amps, Buffer Amps<br>Mouser: Operational Amplifiers - Op Amps |
| Interface | Type, Protocol, Number of Drivers/Receivers, Data Rate, Voltage - Supply + common three | DigiKey: Drivers, Receivers, Transceivers; Controllers<br>LCSC: Controllers<br>Mouser: RS-485 Interface IC; CAN Interface IC; USB Interface IC |
| Logic | Logic Type, Number of Channels, Number of Inputs, Voltage - Supply, Logic Level - Low, Logic Level - High + common three | DigiKey: Gates and Inverters; Buffers, Drivers, Receivers, Transceivers; Flip Flops; Latches; Shift Registers; Signal Switches, Multiplexers, Decoders<br>LCSC: Gates and Inverters; Buffers, Drivers, Receivers, Transceivers; Flip Flops; Latches; Shift Registers; Signal Switches, Multiplexers, Decoders<br>Mouser: Logic Gates |
| Memory | Memory Type, Memory Format, Technology, Memory Size, Memory Interface, Clock Frequency (`Hz`) + common three | DigiKey: Memory<br>LCSC: Memory<br>Mouser: NOR Flash; EEPROM |
| ADC-DAC | Number of Bits, Sampling Rate (Per Second), Number of Inputs, Number of D/A Converters, Interface, Reference Type + common three | DigiKey: Analog to Digital Converters (ADC); Digital to Analog Converters (DAC); Data Acquisition - ADCs/DACs - ADCs; Data Acquisition - ADCs/DACs - DACs<br>LCSC: Analog to Digital Converters (ADC)<br>Mouser: Analog to Digital Converters - ADC; Digital to Analog Converters - DAC |
| Sensors | Sensor Type, Output Type, Interface, Voltage - Supply, Sensing Range + common three | DigiKey: Temperature Sensors - Analog and Digital Output; Pressure Sensors, Transducers; Humidity, Moisture Sensors; Accelerometers; Gyroscopes; Inertial Measurement Units (IMUs); Magnetic Sensors; Optical Sensors - Ambient Light, IR, UV<br>LCSC: Pressure Sensors, Transducers; Humidity, Moisture Sensors<br>Mouser: Board Mount Temperature Sensors |
| RF-Wireless | Frequency (`Hz`), Protocol, Modulation, Sensitivity, Power - Output, Voltage - Supply + common three | DigiKey: RF Transceiver ICs<br>Mouser: RF Transceiver |
| Clock-Timing | Type, PLL, Number of Channels, Frequency - Max (`Hz`), Voltage - Supply + common three | DigiKey: Real Time Clocks; Clock Generators, PLLs, Frequency Synthesizers<br>LCSC: Real Time Clocks<br>Mouser: Real Time Clock; Clock Generators & Support Products |
| Optocouplers-Isolators | Number of Channels, Voltage - Isolation, Output Type, Current Transfer Ratio (Min) + common three | DigiKey: Optoisolators - Transistor, Photovoltaic Output; Digital Isolators<br>LCSC: Transistor, Photovoltaic Output Optoisolators<br>Mouser: Transistor Output Optocouplers; Digital Isolators |
| Other | Type, Function, Applications, Interface, Voltage - Supply + common three | — |

**Connectors**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Headers-Sockets | Number of Positions, Pitch, Number of Rows, Gender, Contact Finish, Current Rating (Amps) (`A`), Mounting Type | DigiKey: Rectangular Connectors - Headers, Male Pins; Rectangular Connectors - Headers, Receptacles, Female Sockets; Headers, Male Pins; Headers, Receptacles, Female Sockets<br>LCSC: Headers, Male Pins<br>Mouser: Headers & Wire Housings |
| Wire-to-Board | Connector Type, Number of Positions, Pitch, Current Rating (Amps) (`A`), Contact Type, Mounting Type | DigiKey: Rectangular Connectors - Housings; Rectangular Connectors - Contacts; Housings; Contacts |
| USB | Connector Type, Specifications, Gender, Number of Positions, Current Rating (Amps) (`A`), Mounting Type | DigiKey: USB, DVI, HDMI Connectors; USB, DVI, HDMI Connector Assemblies<br>LCSC: USB, DVI, HDMI Connector Assemblies<br>Mouser: USB Connectors |
| Terminal Blocks | Number of Positions, Pitch, Wire Gauge, Current Rating (Amps) (`A`), Voltage - Rated (`V`), Mounting Type | DigiKey: Terminal Blocks - Wire to Board; Wire to Board<br>LCSC: Wire to Board<br>Mouser: Fixed Terminal Blocks; Pluggable Terminal Blocks |
| FFC-FPC | Number of Positions, Pitch, Contact Type, Locking Feature, Current Rating (Amps) (`A`), Mounting Type | DigiKey: FFC, FPC (Flat Flexible) Connectors; FFC, FPC (Flat Flexible) Connector Assemblies<br>LCSC: FFC, FPC (Flat Flexible) Connector Assemblies<br>Mouser: FFC & FPC Connectors |
| Board-to-Board | Connector Type, Number of Positions, Pitch, Number of Rows, Mated Stacking Heights, Contact Finish, Current Rating (Amps) (`A`), Mounting Type | DigiKey: Rectangular Connectors - Arrays, Edge Type, Mezzanine (Board to Board)<br>LCSC: Arrays, Edge Type, Mezzanine (Board to Board)<br>Mouser: Board to Board & Mezzanine Connectors |
| Power-Barrel | Connector Type, Industry Recognized Mating Diameter, Current Rating (Amps) (`A`), Voltage - Rated (`V`), Internal Switch(s), Mounting Type | DigiKey: Barrel - Power Connectors; Power Connectors - Barrel Connectors<br>LCSC: Power Connectors<br>Mouser: DC Power Connectors |

**Switches**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Tactile | Circuit, Actuator Height off PCB, Vertical, Operating Force, Contact Rating @ Voltage, Mounting Type | DigiKey: Tactile Switches; Switches - Tactile Switches<br>LCSC: Tactile Switches<br>Mouser: Tactile Switches |
| Slide-Toggle-Rocker | Circuit, Switch Function, Voltage Rating - DC (`V`), Current Rating (Amps) (`A`), Mounting Type | DigiKey: Slide Switches; Toggle Switches; Rocker Switches<br>LCSC: Slide Switches<br>Mouser: Slide Switches; Toggle Switches; Rocker Switches |

**Relays**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Signal-Power | Coil Voltage (`V`), Contact Form, Current Rating (Amps) (`A`), Switching Voltage, Coil Current (`A`), Mounting Type | DigiKey: Power Relays, Over 2 Amps; Signal Relays, Up to 2 Amps<br>LCSC: Power Relays, Over 2 Amps<br>Mouser: General Purpose Relays; Reed Relays |
| Solid State | Output Type, Voltage - Load, Current - Output (`A`), Voltage - Input, Mounting Type | DigiKey: Solid State Relays (SSR)<br>Mouser: Solid State Relays - PCB Mount |

**Electromechanical**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Buzzers-Speakers | Type, Driver Circuitry, Technology, Frequency (`Hz`), Frequency - Self Resonant (`Hz`), Voltage - Rated (`V`), Current - Supply (`A`), Sound Pressure Level (SPL), Impedance (`ohm`), Power - Rated (`W`), Size / Dimension, Mounting Type, Operating Temperature | DigiKey: Alarms, Buzzers, and Sirens; Buzzer Elements, Piezo Benders; Speakers<br>LCSC: Alarms, Buzzers, and Sirens; Speakers<br>Mouser: Piezo Buzzers & Audio Indicators; Speakers & Transducers |
| Fans | Fan Type, Voltage - Rated (`V`), Size / Dimension, Air Flow, Static Pressure, RPM, Noise, Bearing Type, Operating Temperature | DigiKey: DC Fans; AC Fans<br>Mouser: DC Fans; AC Fans; Blowers & Centrifugal Fans |

**Optoelectronics**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Displays | Display Type, Diagonal Screen Size, Resolution, Interface, Voltage - Supply | DigiKey: Display Modules - LCD, OLED, Graphic; Display Modules - LCD, OLED Character and Numeric<br>LCSC: LCD, OLED, Graphic<br>Mouser: OLED Displays & Accessories; LCD Character Display Modules & Accessories |
| Light Pipes-Lenses | Type, Configuration, Lens Style, Lens Size, Color, Mounting Type | DigiKey: Light Pipes<br>Mouser: LED Light Pipes |

**Modules**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Dev Boards | Main Purpose, Core Processor, Utilized IC / Part, Platform, Interface | DigiKey: Evaluation Boards - Embedded - MCU, DSP<br>Mouser: Development Boards & Kits - ARM |
| Wireless | Protocol, Frequency (`Hz`), Antenna Type, Interface | DigiKey: RF Transceiver Modules and Modems<br>LCSC: RF Transceiver Modules and Modems<br>Mouser: WiFi Modules - 802.11; Bluetooth Modules - 802.15.1 |
| Power | Voltage - Input (Min) (`V`), Voltage - Input (Max) (`V`), Voltage - Output (Min/Fixed) (`V`), Current - Output (`A`), Power (Watts) (`W`) | DigiKey: DC DC Converters<br>Mouser: Isolated DC/DC Converters; Non-Isolated DC/DC Converters |
| Sensor-Breakout | Sensor Type, Utilized IC / Part, Sensing Range, Interface, Voltage - Supply, Platform | DigiKey: Evaluation Boards - Sensors |

**Hardware**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Screws-Bolts | Thread Size, Length, Head Type, Drive Style, Material | DigiKey: Screws, Bolts<br>Mouser: Screws & Fasteners |
| Nuts-Washers | Type, Thread Size, Material, Plating, Thickness | DigiKey: Nuts; Washers |
| Standoffs-Spacers | Thread Size, Length, Type, Material | DigiKey: Board Spacers, Standoffs<br>Mouser: Standoffs & Spacers |
| Enclosures-Mounting | Container Type, Size / Dimension, Material, Color, Ratings | DigiKey: Boxes<br>Mouser: Enclosures, Boxes, & Cases |

**Cables**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Hook-up Wire | Wire Gauge, Number of Conductors, Color, Voltage - Rated (`V`), Length | DigiKey: Single Conductor Cables (Hook-Up Wire)<br>Mouser: Hook-up Wire |
| Multi-conductor | Number of Conductors, Wire Gauge, Conductor Strand, Jacket (Insulation) Material, Color, Voltage - Rated (`V`), Length | DigiKey: Multiple Conductor Cables<br>Mouser: Multi-Conductor Cables |
| Assemblies | 1st Connector, 2nd Connector, Length, Wire Gauge, Color | — |
| Heat Shrink-Sleeving | Inner Diameter - Supplied, Inner Diameter - Recovered, Shrinkage Ratio, Material, Color, Length | DigiKey: Heat Shrink Tubing<br>Mouser: Heat Shrink Tubing and Sleeves |

**PCBs**

| Leaf | Templates | Supplier categories |
|---|---|---|
| Bare Boards | Number of Layers, Board Thickness, Size / Dimension, Material, Color | — |
| Stencils-Panels | Type, Thickness, Size / Dimension, Material | — |

</details>

<details>
<summary>Starter aliases: supplier parameter names that fill a template</summary>

A name *in italics (for: ...)* fills the template only for parts the supplier files under those categories.

| Template | DigiKey | LCSC | Mouser |
|---|---|---|---|
| B Value Tolerance | — | B Constant Tolerance | — |
| B25/100 | — | B Constant (25℃/100℃) | — |
| B25/50 | — | B Constant (25℃/50℃) | — |
| B25/75 | — | B Constant (25℃/75℃) | — |
| B25/85 | — | B Constant (25℃/85℃) | — |
| Battery Chemistry | — | Type of Battery | — |
| Breaking Capacity @ Rated Voltage | Breaking Capacity | — | — |
| Color | Jacket Color | Illumination Color | Illumination Color |
| Composition | — | *Type (for: Chip Resistor - Surface Mount, Through Hole Resistors)* | — |
| Contact Finish | Contact Finish - Mating | Contact Plating | — |
| Contact Type | Connector/Contact Type | — | — |
| Core Processor | — | CPU Core | — |
| Current - Average Rectified (Io) | — | Current - Rectified | If - Forward Current |
| Current - Collector (Ic) (Max) | — | Current - Collector(Ic) | — |
| Current - Continuous Drain (Id) @ 25°C | — | Current - Continuous Drain(Id) | Id - Continuous Drain Current |
| Current - Gate Trigger (Igt) (Max) | — | Current - Gate Trigger(Igt) | — |
| Current - Hold (Ih) (Max) | — | Hold Current | Holding Current |
| Current - Input Bias | — | Ib - Input Bias Current | — |
| Current - On State (It (RMS)) (Max) | — | Current - On State(It(RMS)) | — |
| Current - Output | Current - Output (Max); Load Current | Output Current | Output Current |
| Current - Peak Pulse (10/1000µs) | — | Peak Pulse Current (Ipp) | — |
| Current - Saturation (Isat) | Current - Saturation | Current - Saturation(Isat) | — |
| Current - Supply | — | *Current Consumption (for: Alarms, Buzzers, and Sirens)* | — |
| Current - Test | — | Forward Current | — |
| Current - Trip (It) | — | Trip Current | — |
| Current Rating (Amps) | Current Rating (Max); Current; Contact Rating (Current) | Current Rating; Switching Current(Max) | Maximum DC Current |
| DC Current Gain (hFE) (Min) @ Ic, Vce | — | DC Current Gain | — |
| DC Resistance (DCR) | DC Resistance (DCR) (Max) | DC Resistance(DCR) | Maximum DC Resistance |
| Dielectric Material | — | — | *Dielectric (for: Film Capacitors)* |
| Drain to Source Voltage (Vdss) | — | Drain to Source Voltage | Vds - Drain-Source Breakdown Voltage |
| Drive Style | Drive Type | — | — |
| ESR (Equivalent Series Resistance) | — | Equivalent Series Resistance(ESR) | — |
| Frequency | — | Frequency Range; *Resonant Frequency (for: Alarms, Buzzers, and Sirens)* | — |
| Frequency - Self Resonant | — | *Resonant Frequency (for: Speakers)* | — |
| Frequency - Transition | — | Transition frequency(fT) | — |
| Frequency Tolerance | — | Normal temperature Frequency Tolerance | — |
| Gate Charge (Qg) (Max) @ Vgs | — | Gate Charge(Qg) | — |
| Head Type | Head Style | — | — |
| Impedance (Max) (Zzt) | — | Impedance(Zzt) | — |
| Interface | Data Interface; Serial Interfaces | — | — |
| Lifetime @ Temp. | — | Lifetime | — |
| Logic Level - High | — | Input Logic Level - High | — |
| Logic Level - Low | — | Input Logic Level - Low | — |
| Mated Stacking Heights | — | System Fit Height | — |
| Millicandela Rating | — | Luminous Intensity | — |
| Number of Channels | Number of Circuits | — | — |
| Number of Positions | Positions Per Level; Number of Contacts | Number of PINs; Number of Contacts | — |
| Number of Regulators | — | Number of Outputs | — |
| Operating Temperature | Operating Temperature - Junction | — | — |
| Package / Case | — | Package | Case Code - in |
| Pitch | Pitch - Mating | — | — |
| Power (Watts) | Power - Max; Power Dissipation (Max) | Power(Watts); Pd - Power Dissipation | Pd - Power Dissipation |
| Power - Output | — | Output Power | — |
| Power - Rated | — | *Rated Power (for: Speakers)* | — |
| Program Memory Size | — | Program Storage Size | — |
| Protocol | — | Wireless Standard | — |
| Rds On (Max) @ Id, Vgs | — | RDS(on) | Rds On - Drain-Source Resistance |
| Resistance | *Resistance in Ohms @ 25°C (for: NTC Thermistors, PTC Thermistors)*; *Resistance @ 25°C (for: NTC Thermistors, PTC Thermistors)* | *Resistance @ 25℃ (for: NTC Thermistors, PTC Thermistors)* | — |
| Resolution | Dot Pixels | Dot Pixels | — |
| Ripple Current @ Low Frequency | — | Ripple Current | Ripple Current |
| Sound Pressure Level (SPL) | — | Sound Pressure Level(SPL) | — |
| Speed | — | CPU Maximum Speed | — |
| Switching Voltage | — | Switching Voltage(Max) | — |
| Technology | Diode Type | — | — |
| Temperature Coefficient | — | — | *Dielectric (for: Multilayer Ceramic Capacitors MLCC - SMD/SMT, Multilayer Ceramic Capacitors MLCC - Leaded)* |
| Tolerance | *Resistance Tolerance (for: NTC Thermistors, PTC Thermistors)* | *Resistance Tolerance (for: NTC Thermistors, PTC Thermistors)* | — |
| Vce(on) (Max) @ Vge, Ic | — | Vce Saturation(VCE(sat)) | — |
| Vgs(th) (Max) @ Id | — | Gate Threshold Voltage (Vgs(th)) | — |
| Voltage - Breakdown (Min) | — | Voltage - Breakdown | — |
| Voltage - Clamping (Max) @ Ipp | — | Clamping Voltage | — |
| Voltage - Collector Emitter Breakdown (Max) | — | Collector - Emitter Voltage VCEO; Collector-Emitter Breakdown Voltage (Vces) | — |
| Voltage - DC Reverse (Vr) (Max) | — | — | Vr - Reverse Voltage |
| Voltage - Forward (Vf) (Max) @ If | — | Voltage - Forward(Vf@If) | — |
| Voltage - Forward (Vf) (Typ) | — | Voltage - Forward(Vf) | Vf - Forward Voltage |
| Voltage - Isolation | — | Isolation Voltage(Vrms) | — |
| Voltage - Off State | — | Peak off - state voltage(Vdrm) | — |
| Voltage - Output (Min/Fixed) | Voltage - Output; Voltage - Output 1 | Output Voltage | Output Voltage |
| Voltage - Rated | Voltage | Voltage Rating; Voltage Rating (Max) | — |
| Voltage - Reverse Standoff (Typ) | — | Reverse Stand-Off Voltage (Vrwm) | Vrwm - Reverse Standoff Voltage |
| Voltage - Supply | Voltage - Supply (Vcc/Vdd); Voltage - Supply, Single/Dual (±); Voltage - Supply (Max) | — | Supply Voltage - Max |
| Voltage - Zener (Nom) (Vz) | — | Zener Voltage(Nom) | Vz - Zener Voltage |
| Voltage Rating - AC | Maximum AC Volts | Maximum AC Volts | Voltage Rating AC |
| Voltage Rating - DC | Maximum DC Volts | Maximum DC Volts | Voltage Rating DC |
| Wavelength - Dominant | — | Wavelength | Wavelength/Color Temperature |
| Wire Gauge | — | Wire Gauge - AWG | — |

</details>

Template names are DigiKey's parameter names, so a receive fills them without any mapping. See [[Parameters]] for how values are stored.
