# Supported Labels

| Supplier | Label | Status |
|---|---|---|
| DigiKey | Picked bag: 2D DataMatrix, `11Z` = `PICK` | Supported |
| DigiKey | Prepacked bag: 2D DataMatrix, `11Z` = `PREPACK` | Supported |
| DigiKey | 1D barcode with only the DigiKey part number (`…-ND`) | Supported |
| Mouser | 2D label | Planned (milestone 4) |
| LCSC | 2D label | Planned (milestone 4) |

Scanning a Mouser or LCSC label today shows an error and asks for manual entry. A Mouser or LCSC part number typed by hand is accepted but not looked up, so it cannot be received yet.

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

### Scans with their separators lost

Some scanners drop the GS separators. For picked labels, the plugin then recovers the fields from DigiKey's label structure and shows a warning. Some fields, such as the sales order, may stay blank. A scanner set up to type GS as a backtick avoids this; see [[Scanner Setup]].

## DigiKey 1D part number barcode

A scan that is only a DigiKey part number (it ends in `-ND`) is accepted. It has no MPN, quantity or lot, so the quantity must be typed and duplicates cannot be detected.

## Manual entry

Choose a supplier and type the supplier part number. A DigiKey part number that does not end in `-ND` gets a warning. No format check is made for Mouser and LCSC.
