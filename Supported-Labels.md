# Supported Labels

| Supplier | Label | Status |
|---|---|---|
| DigiKey | Picked bag: 2D DataMatrix, `11Z` = `PICK` | Supported |
| DigiKey | Prepacked bag: 2D DataMatrix, `11Z` = `PREPACK` | Supported |
| DigiKey | 1D barcode with only the DigiKey part number (`…-ND`) | Supported |
| Mouser | Bag: 2D DataMatrix, ISO/IEC 15434 with `1P`, `Q` and `11K` | Supported (0.12.0) |
| LCSC | QR code on the bag `{pc:C…,pm:…,qty:…}` | Supported (0.6.0) |
| Texas Instruments | TI 2D label: DataMatrix, ISO/IEC 15434 with `V0033317` and `1P` | Supported (0.19.0), received as a DigiKey part |

Mouser bags are looked up with Mouser's Search API, which needs a free key: see [[Mouser]].

## DigiKey 2D labels

DigiKey's DataMatrix follows ISO/IEC 15434, format `06` (ANSI MH10.8.2 data identifiers, as used on ECIA labels). The message starts with `[)>`, then RS, `06`, and fields separated by GS. Each field starts with its data identifier.

| Identifier | Meaning | Used for |
|---|---|---|
| `P` | Customer part number, or the DigiKey part number when the order has none | Fallback for the DigiKey part number, only when it is in `-ND` form |
| `30P` | DigiKey part number | Supplier part SKU, DigiKey lookup |
| `1P` | Manufacturer part number (MPN) | Identity check, part name |
| `Q` | Quantity | Prefilled receive quantity |
| `1T` | Lot code | Stock item batch |
| `9D` / `10D` | Date code | Stock item metadata |
| `4L` | Country of origin | Stock item metadata |
| `K` | Customer purchase order | Stock item metadata |
| `1K` | DigiKey sales order | Duplicate detection, metadata |
| `10K` | DigiKey invoice | Metadata |
| `11K` | Line item | Read, not used |
| `11Z` | `PICK` or `PREPACK` | Label type |
| `12Z`, `13Z`, `20Z` | DigiKey internal | Read, not used |
| `J` | License plate, unique per prepacked bag | Duplicate detection, metadata |
| `14Z`, `15Z` | Label version (prepacked bags) | Read, not used |
| `1V` | Manufacturer name, when present | Decoded, not used for matching (DigiKey's manufacturer is used) |

Prepacked labels carry `J`, `14Z` and `15Z`, and have no `30P`, `K`, `1K` or `10K`.

### Field identity rules

- `P` and `1P` are never confused.
- Uncertain fields are left blank with a warning, never guessed. For example, a `P` that is not in `-ND` form, with no `30P`, is reported as the customer part number, and the DigiKey part number stays blank.
- Each field is checked against its character rules. A scan whose fields break them is flagged as garbled, and nothing from it is used.
- DigiKey part numbers may contain `_` (Panjit, for example `3757-P4SMAJ70A_R1_00001CT-ND`). Since a scanner whose Shift is out of sync could also produce `_` from `-`, a `_` that the label's MPN does not explain gives a soft warning; the scan is not marked garbled.
- Texas Instruments date codes in `YYWW+N` form (for example `2325+5`) are accepted.
- `9D` and `1T` are optional. A label without a date code or lot is read normally, also when its separators are lost.

### Scans with their separators lost

Some scanners drop the GS separators. For picked labels, the plugin then recovers the fields from DigiKey's label structure and shows a warning. Some fields, such as the sales order, may stay blank. A scanner set up to type GS as a backtick avoids this; see [[Scanner Setup]].

## DigiKey 1D part number barcode

A scan that is only a DigiKey part number (it ends in `-ND`) is accepted. It has no MPN, quantity or lot, so the quantity must be typed and duplicates cannot be detected.

## Mouser 2D labels

A Mouser bag's DataMatrix is ISO/IEC 15434 format `06`, like DigiKey's, with fields separated by GS. A scan is read as Mouser when it has `1P` and `11K` and none of DigiKey's own fields (`11Z`, `30P`, `1K`, `10K`, or a `-ND` part number).

| Identifier | Meaning | Used for |
|---|---|---|
| `K` | Your purchase order number | Metadata |
| `14K` | The line of your purchase order | Duplicate detection, metadata, tracking note |
| `1P` | Manufacturer part number (MPN). Required. | Mouser lookup (exact), matching |
| `P` | Your own part number, or the Mouser part number (`595-TCAN332DR`) when the order has one | The Mouser part number only when it has Mouser's form; otherwise kept as your part number |
| `Q` | Quantity. Required. | Stock quantity |
| `11K` | Mouser's sales order | Duplicate detection, metadata |
| `4L` | Country of origin | Metadata |
| `1V` | Manufacturer's name as Mouser prints it, often short ("TI") | Checked against Mouser's manufacturer name |
| `10D` or `9D` | Date code (some labels) | Metadata |
| `1T` | Lot (some labels) | Batch code |

A field with another identifier, one identifier with two different values, or a missing `Q` marks the scan garbled. A Mouser scan whose GS separators were lost is refused: Mouser's fields have no fixed lengths, so they cannot be split again. Set the scanner to send GS ([[Scanner Setup]]).

See [[Mouser]] for the lookup and what gets received.

## TI 2D labels

Texas Instruments' own label is ISO/IEC 15434 format `06` too, with TI's supplier id `V0033317`. `1P` is the TI part number (the MPN, suffix kept), `1T` the ship trace code, `31T` the lot. See [[TI Labels]] for every field and how the bag is received as a DigiKey part.

## LCSC QR labels

An LCSC bag's QR code is a list of `key:value` pairs, separated by commas and wrapped in braces:

```
{pbn:PICK0000000001,on:SO00000000001,pc:C17168,pm:0402WGF0000TCE,qty:10000,mc:,cc:1,pdi:10000001}
```

(The order and pick numbers here are dummies.)

| Key | Meaning | Used for |
|---|---|---|
| `pc` | LCSC part number (`C` + digits). Required. | Supplier part SKU, LCSC lookup |
| `pm` | Manufacturer part number (MPN) | Identity check: must equal LCSC's MPN |
| `qty` | Quantity, in pieces | Prefilled receive quantity |
| `on` | LCSC sales order: `SO` (older labels) or `GB` (newer), then 10 or 11 digits | Duplicate detection (labels without `pdi`), metadata |
| `pbn` | Pick batch: `PICK` + 10 digits | Duplicate detection (labels without `pdi`), metadata |
| `pdi` | Bag id, digits, unique per bag; many bags share one `on` and `pbn` | Duplicate detection, metadata |
| `mc`, `cc`, `hp`, `wc` | Meaning not known. Seen so far: `mc` empty, `cc` `1`, `hp` absent on older labels, else `0`, `11`, `12` or the word `null`, `wc` `ZH` | Kept verbatim in metadata, not used |

An unknown key is kept with a warning. A label without `pc` is not an LCSC label BinGoblin can use.

### Rules

- Pairs are split only at a comma followed by a key and a colon, so an MPN with a comma in it survives.
- `pc`, `pm`, `qty`, `on` and `pbn` are each checked against their character rules. A value that breaks them marks the scan garbled; values are never repaired.
- A scanner whose Shift is out of step changes the structure characters. Only the unambiguous ones are put back, with a warning: `[` `]` for the braces, `;` for a colon. A key in capitals or a `<` in place of a comma means Shift was held while the scanner typed, which may have changed the values too, so the scan is marked garbled.

See [[LCSC]] for the lookup and what gets received.

### Reel codes and other short barcodes

LCSC reels and some warehouse stickers carry a short 1D barcode such as `X10000001` (`X` + 8 digits) or `AL100001` (`AL` + 6 digits). These are not supplier labels and are never read as a part number. The card says "Not a supplier label" with a button **Type the LCSC part number**, which selects LCSC in the manual entry and puts the cursor there. Any other short code of letters, digits and `-` (a Mouser part number, say) gets the same card, with **Type the part number**. A DigiKey `…-ND` part number is still read as before.

## Manual entry

Choose a supplier and type the supplier part number. A DigiKey part number that does not end in `-ND` gets a warning. An LCSC part number must be `C` followed by digits, and is looked up like a scanned one. A Mouser part number (like `595-TCAN332DR`) is looked up with Mouser's Search API; it has no format check.
