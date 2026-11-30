# Parameters

A new part gets DigiKey's parameters (resistance, tolerance, package, ...) as InvenTree part parameters, so you can sort and filter parts by value. BinGoblin only **fills templates you made**; it never creates a template. An existing part's parameters are never touched: only a receive that creates the part writes them.

## Set up templates

1. Open **Admin Center > Parameters** and add a template per value you want.
2. Set **Model Type** to **Part**, or leave it empty (a template with no model type applies to every model). Templates for other models, and disabled templates, are never used.
3. Give numeric templates **units**, so InvenTree can compare values: `ohm`, `F`, `H`, `A`, `V`, `W`. Leave units empty for text values.
4. Optionally attach templates to part categories (**Admin Center > Part Categories**, category parameters), so every new part of that category gets them.

### Starter set

| Template | Units |
|---|---|
| Resistance, ESR, DC Resistance | `ohm` |
| Power | `W` |
| Capacitance | `F` |
| Voltage Rating, Zener Voltage | `V` |
| Inductance | `H` |
| Current Rating, Saturation Current | `A` |
| Package, Mounting, Tolerance, Temp Coefficient, Impedance, Forward Voltage, Diode Type, Color, Shielding | none (text) |

Tolerance, Temp Coefficient, Impedance and Forward Voltage stay text on purpose: DigiKey writes them as "±1%", "±100ppm/°C" or with a test condition ("600 Ohms @ 100 MHz", "1.1 V @ 1 A"), which is not one number in one unit.

### Per part type

| Part type | Templates |
|---|---|
| Resistors | Resistance, Tolerance, Power, Temp Coefficient, Package, Mounting |
| Capacitors: ceramic | Capacitance, Voltage Rating, Tolerance, Temp Coefficient, Package, Mounting |
| Capacitors: electrolytic | Capacitance, Voltage Rating, Tolerance, ESR, Package, Mounting |
| Capacitors: tantalum | Capacitance, Voltage Rating, Tolerance, ESR, Package, Mounting |
| Inductors | Inductance, Current Rating, Saturation Current, DC Resistance, Tolerance, Shielding, Package, Mounting |
| Ferrite beads | Impedance, Current Rating, DC Resistance, Package, Mounting |
| Diodes: rectifier and Schottky | Diode Type, Voltage Rating, Current Rating, Forward Voltage, Package, Mounting |
| Diodes: Zener | Zener Voltage, Power, Tolerance, Package, Mounting |
| Diodes: LEDs | Color, Forward Voltage, Current Rating, Package, Mounting |

**Category parameters include parent categories.** When a part is created, InvenTree adds the templates attached to its category **and to every parent category** (InvenTree's `copy_category_parameters` walks the category's ancestors). So attach Package and Mounting once to a top category such as "Electronics", and Capacitance and Voltage Rating to "Capacitors" if your ceramic, electrolytic and tantalum categories sit under it. A template attached at two levels is added once. Templates marked unique are not copied. BinGoblin does this exactly as InvenTree's part form does, and only while the **Copy Category Parameter Templates** setting (`PART_CATEGORY_PARAMETERS`) is on, the default. A category parameter is filled from DigiKey when one of DigiKey's parameters matches it; otherwise it keeps its default value. It is never added twice.

## How a DigiKey parameter finds its template

1. **Same name.** A template whose name equals DigiKey's parameter name (trimmed, ignoring case) is filled. DigiKey's "Resistance" and "Tolerance" fill templates of those names. A name match always wins and cannot be remapped.
2. **Mapped on the card.** Any other DigiKey parameter is listed under **N DigiKey parameters not filled** on the new part's card, collapsed below the parameters that will be filled. Each has a picker: **Map to** a template, or **Skip always**. For example, map DigiKey's "Package / Case" to Package and "Power (Watts)" to Power. The card updates at once to show the value that will be stored.
3. **Remembered.** The pick is remembered when you press **Receive** and the part is created, keyed by DigiKey's parameter ID, so it applies to every later new part with that DigiKey parameter. A pick on a card you never receive is not remembered.

The **Parameter mapping** tab lists every remembered mapping with who picked it and when, and **Forget** removes one. A mapping whose template was deleted, disabled or set to another model type is dropped the next time it would be used.

If two DigiKey parameters land on the same template, the first with a usable value fills it and the other says so.

## Which values are stored

A wrong number is never stored. When in doubt, the parameter is skipped and the card says why.

- **Template without units:** DigiKey's text, trimmed, as DigiKey writes it (up to 500 characters).
- **Template with units:** only one certain number with a known unit: Ohms/Ω, F, H, A/Amps, V, W, Hz, with an SI prefix (p, n, µ, m, k, M, G). "51 Ohms" becomes "51 ohm", "4.7 kOhms" "4.7 kohm", "0.1 µF" "0.1 uF", "2 Amps" "2 A". It must convert to the template's units: "10 V" is not stored in a template in ohm.
- **Equivalent forms** such as "0.125W, 1/8W" are stored (as "0.125 W") only when every form is the same value.
- **Skipped into a template with units:** values with a test condition (`@`), a tolerance (`±`), a range ("-55°C ~ 155°C", "1 to 2"), "Variable", a number without a unit, or a unit BinGoblin does not read for certain.
- **Always skipped:** empty values, "-", "Not Applicable", "N/A".
- **Checkbox templates** take only Yes or No (stored as True/False). **Templates with choices** take only a value that is exactly one of the choices.

If InvenTree itself refuses a value when it is saved (for example a template marked unique, whose value another part already has), only that parameter is skipped and the received card shows a notice; the rest of the receive goes through. Any other error undoes the whole receive.

## Permission

Filling parameters needs `part.change`. Without it, the parameters are skipped (each says so) and the bag is still received. InvenTree grants `part.change` together with `part.add`, so anyone who may create a part may fill its parameters. See [[Permissions]].
