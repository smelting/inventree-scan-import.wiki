# LCSC

BinGoblin identifies, checks and receives LCSC bags by their LCSC part number (the C-number), from **version 0.6.0**. It needs no account or API key: it reads LCSC's public product data.

![An LCSC bag on the scan card: the receive plan with LCSC as the supplier, the part parameters from LCSC, the category and the quantity](images/lcsc-receive-plan.png)

## What happens when you scan an LCSC bag

| Step | What BinGoblin does |
|---|---|
| 1. Decode | Reads the QR code `{pc:C17168,pm:0402WGF0000TCE,qty:10000,...}`. See [[Supported Labels]]. |
| 2. Look up | Asks LCSC for the C-number. LCSC's answer gives the manufacturer, MPN, description, datasheet, category, parameters and photo. |
| 3. Verify | The label's MPN (`pm`) must be LCSC's MPN, letter for letter. Otherwise the card waits until you choose which value is right. |
| 4. Match | The LCSC supplier part with this C-number first, then the manufacturer + MPN, exactly as for DigiKey ([[How Matching Works]]). |
| 5. Receive | You pick the manufacturer and category when BinGoblin is not certain, then press **Receive**. |

LCSC cards use the same card as DigiKey ones; only the wording names LCSC.

![The LCSC bag verified by LCSC: UNI-ROYAL is not an InvenTree manufacturer yet, so the card asks which manufacturer it is](images/lcsc-verified-choose-manufacturer.png)

## What gets written

![The received LCSC bag: manufacturer, part, manufacturer part, LCSC supplier part and the LCSC supplier company were created; three parameters were filled from LCSC](images/lcsc-received-card.png)

- **Supplier company.** The **LCSC supplier company** setting names it. When it is empty, BinGoblin uses the only supplier whose name contains "lcsc", or creates **LCSC** (`https://www.lcsc.com`) on the first receive and sets the setting.
- **Supplier part.** SKU = the C-number, with a link to the LCSC product page.
- **Part, manufacturer and manufacturer part**, from LCSC, as for DigiKey ([[What Gets Created in InvenTree]]).
- **Parameters.** LCSC's parameters fill the templates of the same name. Map the others on the card; the pick is remembered for LCSC ([[Parameters]]). LCSC's package (`0402`) fills a Package or Package / Case template. The category's templates LCSC leaves empty are filled from DigiKey when DigiKey has the exact same part, or asked on the card; see [[Parameters#every-parameter-of-the-category-is-filled-or-left-empty-on-purpose]].
- **Photo.** LCSC's product photo (host `assets.lcsc.com`) becomes the new part's image, when **Add product photos to parts** is on.
- **Stock item.** Quantity = the label's `qty`. An LCSC label has no lot, so there is no batch. The sales order (`on`), pick batch (`pbn`), bag id (`pdi`) and the label's other fields are kept in the stock item's metadata.

Remembered manufacturers, categories and parameter mappings are kept per supplier, because LCSC's ids are not DigiKey's. The Settings tabs show which supplier each row belongs to.

![The Remembered categories tab: DigiKey's "Capacitors" and LCSC's "Chip Resistor - Surface Mount", each with its supplier id](images/tab-remembered-categories.png)

## The same bag twice

Every LCSC bag label carries its own bag id (`pdi`). One order and pick often holds several bags, even of the same part, and each has its own `pdi`. So a bag is the same bag only when its `pdi` is the same; the card then warns that this bag was already received, as for DigiKey.

Older labels have no `pdi`. For those, a bag is the same bag when the C-number and label quantity are the same, and the sales order and pick batch do not differ (at least one of them must be on both scans). Two such bags of the same part and quantity from one pick therefore get the warning; press **Receive again anyway** for the second.

## When the label and LCSC disagree

![A label whose MPN is 0402WGF1000TCE while LCSC says C17168 is 0402WGF0000TCE: the card waits for a choice](images/lcsc-identity-conflict.png)

A label whose MPN is not LCSC's MPN for that C-number waits for your choice, as for DigiKey (see "Blocked: the label and DigiKey disagree" in [[FAQ and Troubleshooting]]). BinGoblin does not guess: these may be different components, so read the MPN printed on the bag, choose the label's value, LCSC's or type it, and tick "I checked the bag". The choice is recorded on the stock item (`label and LCSC disagreed, chosen: …`). LCSC part numbers have no packaging codes, so the "other packaging" rule is DigiKey's only.

## When LCSC does not answer

| Card | Meaning | Retry |
|---|---|---|
| **LCSC lookups are switched off** | The **Look up LCSC parts** setting is off. | No |
| **LCSC did not answer** | Network error or timeout (10 s). | Yes |
| **LCSC server error** | LCSC's server failed. | Yes |
| **BinGoblin's LCSC request limit is reached** | More than 30 lookups in a minute, or LCSC asked BinGoblin to slow down. | Yes |
| **LCSC answered with something unreadable** | LCSC answered something BinGoblin cannot verify. | No |
| **LCSC part number not found** | LCSC has no part with this C-number. | No |

Every one of them blocks the card. Nothing is written.

## Check mode

[[Check Mode]] works for LCSC bags: a stock check finds the stock item this bag was received into; a part check compares the part with LCSC's parameters and photo.

## Settings

![The plugin settings: Look up LCSC parts is on; LCSC supplier company is LCSC](images/plugin-settings.png)

| Setting | Default | What it does |
|---|---|---|
| **Look up LCSC parts** (`LCSC_LOOKUPS`) | On | Off: LCSC bags are decoded but never looked up. |
| **LCSC supplier company** (`LCSC_SUPPLIER_COMPANY`) | Empty | The InvenTree supplier company that is LCSC. |

## How BinGoblin asks LCSC

- `GET https://wmsc.lcsc.com/ftps/wm/product/detail?productCode=<C-number>`: the product data LCSC's own product page uses.
- The request names BinGoblin (`User-Agent: BinGoblin/<version> (InvenTree plugin)`) and nothing about you or your InvenTree.
- At most 30 lookups a minute per server process. Each answer, including "no such part", is kept for 15 minutes, so rescanning the same bag does not ask again.
- LCSC cannot be searched by MPN, so a typed C-number is checked (`C` followed by digits) and looked up; there is no search. An [[MPN Search]] therefore shows LCSC as "cannot search by MPN".
