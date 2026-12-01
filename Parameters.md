# Parameters

A new part gets DigiKey's parameters (resistance, tolerance, package, ...) as InvenTree part parameters, so you can sort and filter parts by value. A receive only **fills templates that exist**; it never creates one. An existing part's parameters are never touched: only a receive that creates the part writes them.

![A New part card listing the part parameters DigiKey fills, with the DigiKey parameters not filled below them](images/receive-plan-new-part.png)

## Every parameter of the category is filled or left empty on purpose

From **version 0.13.0**, no parameter of the new part's category is dropped silently. Once you pick the category, the card lists the templates of that category that the supplier did not fill, under **Parameters of <category>**:

![An LCSC MLCC bag in Capacitors/MLCC: LCSC filled 4 of 7 parameters; DigiKey filled Mounting and Temp Coefficient, marked FROM DIGIKEY; Operating Temperature is empty, so Receive waits with "Fill in Operating Temperature, or tick leave the rest empty"](images/category-parameters-asked.png)

| Where a value comes from | On the card |
|---|---|
| The supplier (DigiKey, LCSC, Mouser) | Listed under **Part parameters from ...**, not asked again |
| The category's default value | Filled in, marked **CATEGORY DEFAULT** |
| DigiKey, for an LCSC or Mouser bag | Filled in, marked **FROM DIGIKEY** (see below) |
| You | Type it in. A template with choices is a list, a checkbox is Yes/No, a template with units takes a number such as `4.7k` |
| Nobody | Empty. **Receive** waits until you fill it in or tick **Leave the rest empty** |

Type the missing value, and **Receive** is ready:

![The same card with -55°C ~ 125°C typed into Operating Temperature; Receive is enabled](images/category-parameters-typed.png)

The received card says where each value that did not come from the supplier came from. The stock item's history note names the DigiKey values, and the receipt metadata (`bingoblin.category_parameters`) records the source of every template.

![The received card: Mounting: Surface Mount, MLCC (from DigiKey); Operating Temperature: -55°C ~ 125°C (typed); Temp Coefficient: X7R (from DigiKey)](images/category-parameters-received.png)

The server checks every typed value again. A value the template cannot take (`sixteen` in a template in V) is refused with the reason next to its input, and nothing is written. A template left empty is removed from the part again, as described below, unless **Keep empty category parameters** is on.

<details>
<summary>DigiKey fills the gaps of an LCSC or Mouser bag</summary>

When an LCSC or Mouser bag leaves a category template empty, BinGoblin asks DigiKey for the same part, if DigiKey API credentials are set. It is careful about identity:

- One search for the exact MPN. Only a product whose MPN is letter for letter the label's counts, and only when its manufacturer is the same InvenTree company.
- When DigiKey lists the part several times (cut tape, reel), every listing must give the same value, or the template stays empty.
- Only parameter values are taken. No DigiKey supplier part is created, and nothing about the part's identity comes from DigiKey.
- DigiKey's parameters find their templates as on a DigiKey bag: same name, or your remembered mappings. In the screenshot, Mounting and Temp Coefficient are filled through the mappings picked earlier on a DigiKey capacitor's card.
- The search is kept for an hour, so scanning the bag again does not ask twice. At least 100 of DigiKey's daily requests are kept for DigiKey bags.

When DigiKey cannot help (no credentials, no exact match, a low daily quota, an error), the card says why in one line and you fill in the rest yourself. It never blocks the receive.

</details>

## Set up templates

**The quick way:** [[Starter Categories]] creates a category tree with the templates already on its leaves, named and with units as below. Use the steps here to add or adjust templates by hand.

1. Open **Admin Center > Parameters** and add a template per value you want.
2. Set **Model Type** to **Part**, or leave it empty (a template with no model type applies to every model). Templates for other models, and disabled templates, are never used.
3. Give numeric templates **units**, so InvenTree can compare values: `ohm`, `F`, `H`, `A`, `V`, `W`. Leave units empty for text values.
4. Optionally attach templates to part categories (**Admin Center > Part Categories**, category parameters), so every new part of that category gets them.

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

<details>
<summary>Templates per part type</summary>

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

</details>

<details>
<summary>Category parameters, parent categories and empty ones</summary>

**Category parameters include parent categories.** When a part is created, InvenTree adds the templates attached to its category **and to every parent category** (InvenTree's `copy_category_parameters` walks the category's ancestors). So attach Package and Mounting once to a top category such as "Electronics", and Capacitance and Voltage Rating to "Capacitors" if your ceramic, electrolytic and tantalum categories sit under it. A template attached at two levels is added once. Templates marked unique are not copied. BinGoblin does this exactly as InvenTree's part form does, and only while the **Copy Category Parameter Templates** setting (`PART_CATEGORY_PARAMETERS`) is on, the default. A category parameter is filled from DigiKey when one of DigiKey's parameters matches it; otherwise it keeps its default value. It is never added twice.

**Empty category parameters are left out.** A category parameter with no default value that nobody filled, because you ticked **Leave the rest empty** (an electrolytic's ESR or Ripple Current on a ceramic, when both sit in one category), is removed from the new part again, and the received card lists it under "Left out empty category parameters". A parameter with a value, from DigiKey or from a category default, always stays. To keep the empty ones, as InvenTree's part form does, turn on the plugin setting **Keep empty category parameters** (`KEEP_EMPTY_CATEGORY_PARAMETERS`, off by default).

The received card lists what was left out:

![A received card with the line: Left out empty category parameter DigiKey has no value for: ESR](images/receive-received-card.png)

</details>

## How a supplier parameter finds its template

**One template per quantity.** Each quantity (package, rated voltage, ...) fills one template, never two. The category's own templates come first.

![The reported LCSC MLCC card: LCSC's Package and Voltage Rating fill the category's Package / Case and Voltage - Rated; DigiKey fills only the two left](images/one-template-per-quantity-card.png)

| Order | Rule | Example |
|---|---|---|
| 1 | **Alias or merged name**, in the category | LCSC "Package" fills "Package / Case", even where a "Package" template exists |
| 2 | **Same name**, in the category | "Capacitance" fills "Capacitance" |
| 3 | **Same quantity**: the category's only template of it | DigiKey "Voltage - Rated" fills a category's "Voltage Rating" |
| 4 | **Remembered** pick, in the category | |
| 5 | Only if nothing in the category matched: alias, same name, remembered, **outside the category** | the card says "outside the category" |

- **Before a category is picked** the matches are **provisional**; they are matched again once you pick one.
- **Your pick on the card** wins over an alias. Only a same-name template of the category cannot be remapped.
- **No template is filled twice.** The supplier's own value wins over the DigiKey fallback, which then fills only what is still empty.
- **Part check** follows the same rules. A value for a quantity the part already holds in another template is offered but not ticked.

### Mapped on the card, remembered

![The Parameter mapping tab: each remembered DigiKey parameter, the template it fills, who picked it and when, with Forget](images/tab-parameter-mapping.png)

A parameter that matched nothing is listed under **N parameters not filled** with a picker: **Map to** a template, or **Skip always**. The pick is remembered when you press **Receive**, keyed by the supplier's parameter ID. **Settings > Parameter mapping** lists the picks; **Forget** removes one.

## Duplicate parameters

Templates made before 0.15.0 may hold one quantity twice, such as LCSC's "Package" beside "Package / Case". **Settings > Duplicate parameters** lists each duplicate with its canonical template and how many parts use it.

![Settings > Duplicate parameters: the list, and the merge preview of Package into Package / Case with nothing ticked](images/duplicate-parameters-merge-preview.png)

| Row | Merge does | Tickable |
|---|---|---|
| **move** | moves the value into the canonical template | yes |
| **same value** | removes the duplicate's value | yes |
| **empty** | removes the empty value | yes |
| **conflict** | nothing: the part keeps both | no |
| **cannot be stored** | nothing | no |

- Nothing is ticked at first. Merging needs `part.change`; moving category links needs `part_category.change`.
- The merge **never deletes** the template. It is recorded (who, when, counts), and later scans fill the canonical template for that name. **Forget** drops the record.
- **Delete template** appears only when nothing uses the duplicate, only for staff, and only after you type its exact name.

## Which values are stored

A wrong number is never stored. When in doubt, the parameter is skipped and the card says why.

<details>
<summary>The storage rules, with examples</summary>

- **Template without units:** DigiKey's text, trimmed, as DigiKey writes it (up to 500 characters).
- **Template with units:** only one certain number with a known unit: Ohms/Ω, F, H, A/Amps, V, W, Hz, with an SI prefix (p, n, µ, m, k, M, G). It must convert to the template's units: "10 V" is not stored in a template in ohm.
- **How a number is stored.** InvenTree shows a parameter as its value followed by the template's units, so BinGoblin stores what you would type into InvenTree yourself: the number with at most an SI prefix, no unit symbol. DigiKey's number and prefix are kept, never rescaled.

  | DigiKey | Template units | Stored | InvenTree shows |
  |---|---|---|---|
  | 1500 pF | `F` | `1500p` | 1500p F |
  | 0.1 µF | `F` | `0.1u` | 0.1u F |
  | 100V | `V` | `100` | 100 V |
  | 51 Ohms | `ohm` | `51` | 51 ohm |
  | 4.7 kOhms | `ohm` | `4.7k` | 4.7k ohm |
  | 10 mOhm | `ohm` | `10m` | 10m ohm |
  | 2 Amps | `A` | `2` | 2 A |
  | 500 mA | `A` | `500m` | 500m A |
  | 0.125W, 1/8W | `W` | `0.125` | 0.125 W |
  | 1500 pF | `pF` | `1500` | 1500 pF |

  `10m` in an ohm template is 10 milliohm, not 10 metres, and `1M` is a megaohm: InvenTree reads the value together with the template's units. Every stored value is read back with InvenTree's own unit conversion first and must give exactly DigiKey's number; otherwise the parameter is skipped and the card says why. A template whose units carry a prefix (`pF`) only takes values with that same prefix: "1.5 nF" is skipped there rather than rescaled. Give such templates plain units (`F`) to take every value.
- **Equivalent forms** such as "0.125W, 1/8W" are stored (as `0.125`) only when every form is the same value.
- **Skipped into a template with units:** values with a test condition (`@`), a tolerance (`±`), a range ("-55°C ~ 155°C", "1 to 2"), "Variable", a number without a unit, or a unit BinGoblin does not read for certain.
- **Always skipped:** empty values, "-", "Not Applicable", "N/A".
- **Checkbox templates** take only Yes or No (stored as True/False). **Templates with choices** take only a value that is exactly one of the choices.

If InvenTree itself refuses a value when it is saved (for example a template marked unique, whose value another part already has), only that parameter is skipped and the received card shows a notice; the rest of the receive goes through. Any other error undoes the whole receive.

</details>

## Permission

Filling parameters needs `part.change`. Without it, the parameters are skipped (each says so) and the bag is still received. InvenTree grants `part.change` together with `part.add`, so anyone who may create a part may fill its parameters. See [[Permissions]].
