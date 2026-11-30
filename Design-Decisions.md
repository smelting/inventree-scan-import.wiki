# Design Decisions

These are the rules the plugin follows. They put correct component identity above everything else.

## Principles

1. **Identity first.** A wrong part in stock costs more than a slow receive.
2. **The MPN is canonical.** The manufacturer plus the manufacturer part number identifies a component. The supplier part number outranks nothing.
3. **Exact comparison.** Values are compared exactly. There is no fuzzy merging.
4. **Nothing is guessed.** An uncertain field stays blank, with a warning.
5. **The user decides** whenever the plugin is not certain, on the card. Nothing is preselected.
6. **Nothing is written until the user presses Receive.**
7. **The server trusts nothing from the browser.** It decodes, looks up and matches again on every request.

## DigiKey lookup

| Situation | Rule |
|---|---|
| When the lookup runs | Automatically after every good scan. A garbled scan is never looked up. |
| DigiKey does not know the label's part number (for example an old number that DigiKey renamed) | Search by the label's MPN. If there is no MPN or no exact match, ask the user to type the MPN. |
| An MPN search finds several exact matches | Up to 5: show them and let the user pick. More: "too many matches", and the user narrows by manufacturer name. Nothing is picked automatically. |
| The label's MPN differs from DigiKey's, or its DigiKey part number is not one of the product's variants | Block, showing both values. |
| Region, language, currency | US, English, USD. Pricing is out of scope for now. |
| DigiKey account ID | Not set. Lookups use public pricing. |
| Credentials | Protected plugin settings in the Admin Center. |

## Matching to existing InvenTree data

| Situation | Rule |
|---|---|
| Manufacturer | An exact name match is used. Otherwise, list the existing manufacturers, similar names first, and let the user pick one or create a new one. A similar name is only a suggestion. |
| A part with this manufacturer and MPN exists | Add stock to it. If several exist, the user picks. |
| A DigiKey supplier part with this number names another manufacturer or MPN | Block with a conflict. Manufacturer and MPN outrank the supplier part number. |
| Nothing matches | New part. |

## Remembered manufacturers

When the user picks an existing manufacturer for a DigiKey manufacturer whose name did not match exactly, the pick is remembered.

- It is keyed by **DigiKey's manufacturer ID**, not the name. Names change and vary; the ID does not.
- It records the DigiKey name as seen, who picked it and when. It is durable and can be deleted.
- Later scans with that ID use the company automatically, and the card says so.
- An exact name match still comes first.
- If several companies have the exact name, the user picks every time and nothing is remembered.
- If the remembered company no longer exists or is no longer a manufacturer, the choice is dropped and the user is asked again.
- A manufacturer created by a receive is remembered for its DigiKey ID.

## Receiving

| Topic | Rule |
|---|---|
| New part name | The MPN exactly as DigiKey has it. Description = DigiKey's product description. |
| New part category | The user picks it. The pick is remembered per DigiKey category ID (the deepest category DigiKey reports) and preselected next time, labelled "your earlier choice". Remembered categories can be listed and forgotten. Structural categories cannot be picked. |
| Stock location | Chosen once at the top of the page and kept per browser until changed. Each card can override it. Structural locations cannot be picked. Nothing is received without a location. |
| Confirmation | Nothing is written until the user clicks **Receive**. The quantity is prefilled from the label and editable (a whole number above zero). |
| Stock per bag | Every bag becomes its own new stock item, never merged, so lot and date code stay traceable per bag. |
| Recorded on the stock item | Quantity, location, supplier part, batch = the label's lot. Date code, country of origin, sales order, invoice, prepack license plate and the raw scan go to metadata. The stock history entry names the plugin and the user. InvenTree has no stock item fields for date code or country of origin, and country of origin belongs to the lot, not the part. |
| Duplicate bag | A bag already received is detected: by the license plate for a prepacked bag; by DigiKey part number, sales order, lot and quantity for a picked one. The card links to the earlier stock items, where the user can adjust or check out stock. Receiving again needs an explicit "receive again anyway". |
| New manufacturer | A company with DigiKey's manufacturer name, marked as a manufacturer. Its DigiKey ID is remembered. |
| Supplier part | Reused when one exists for the label's DigiKey part number. Otherwise created with that number, DigiKey's packaging name, the product link and the description. If the label's number was unknown to DigiKey, the user picks which variant the bag is. If InvenTree has no DigiKey supplier company, the first receive creates one named "DigiKey". |
| Atomicity | Everything for one bag is written in one transaction, or nothing is. Concurrent receives are serialised so nothing is created twice. |
| Part image | A new part gets DigiKey's product photo as its image, downloaded after the receive has committed, so the download never holds the lock and a failed receive leaves no file. Only https from DigiKey's photo host, at most about 10 s and 5 MB, decoded and re-encoded so only a clean JPEG or PNG is stored. A photo problem is a notice, never a failed receive. Existing parts are never changed. A setting turns it off. |
| Part parameters | A new part's DigiKey parameters fill existing templates only (enabled, model type Part or none); templates are never created. Same name (trimmed, any case) fills; any other DigiKey parameter can be mapped on the card to a template or to "skip always", remembered by DigiKey's ParameterId on a committed receive, listed and forgettable. Values with units only when certain (one number, a known unit, every equivalent form agreeing); text templates take DigiKey's text. Category parameters are added as InvenTree does and updated, never duplicated. Each parameter has its own savepoint: a refused value is a notice, any other error undoes the receive. Existing parts are never changed, and parameters never affect matching. See [[Parameters]]. |
| Out of scope for now | Pricing and undo. The datasheet is attached to a new part as a link. |

## Later

- Adjusting or checking out stock from a rescan on the scan page itself is planned for a later milestone. Until then, the duplicate card links to the stock item in InvenTree.
- Mouser and LCSC labels are milestone 4.
- An override for a label that disagrees with DigiKey may come later.
