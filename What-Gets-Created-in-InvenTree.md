# What Gets Created in InvenTree

Nothing is written until you press **Receive**. Identification (the scan card) only reads.

When you press **Receive**, the server decodes the scan again, looks it up at DigiKey again and matches it against the current database. It writes only if the result is still **New part** or **Add stock** and every check passes. Everything is written in **one database transaction**: all or nothing. Any failure writes nothing and comes back as a readable message on the card, never a server error.

## Records

Only what is missing is created. Existing records are reused.

| Record | When | Fields |
|---|---|---|
| **Supplier company "DigiKey"** | Only if InvenTree has no DigiKey supplier company yet | Name `DigiKey`, website `https://www.digikey.com`, supplier. The **DigiKey supplier company** plugin setting is set to it. |
| **Manufacturer company** | When you chose **New manufacturer** | DigiKey's manufacturer name, manufacturer (not supplier). It is remembered under DigiKey's manufacturer ID for later scans. |
| **Part** | For a new part | Name = the MPN exactly as DigiKey has it. Description = DigiKey's product description (up to 250 characters). Purchaseable, component, active. In the category you picked. Created by you. |
| **Datasheet attachment** | For a new part, when DigiKey has a datasheet | A link attachment on the part (the file is not downloaded). An invalid link is skipped, with a notice. |
| **Part image** | For a new part, when the **Add product photos to parts** setting is on (the default) and DigiKey has a product photo | DigiKey's product photo, downloaded once and set as the part image, with InvenTree's thumbnail and preview. See below. |
| **Part parameters** | For a new part | First the templates of the part's category and its parent categories, as InvenTree adds them to a new part (while **Copy Category Parameter Templates** is on). Then DigiKey's parameters, in the templates with the same name or the one you mapped them to, only when the value is certain. A category parameter is filled, never duplicated. See [[Parameters]]. |
| **Manufacturer part** | For a new part | The manufacturer and MPN, linked to the part. |
| **DigiKey supplier part** | Unless one is reused | SKU = the DigiKey part number, DigiKey's packaging name, the DigiKey product page link and the description, linked to the manufacturer part. |
| **Stock item** | Always, one per bag | See below. |
| **Supplier price breaks** | When the supplier gave prices for the bag's SKU and you have `purchase_order.add` and `purchase_order.delete` | The supplier part's price breaks become the supplier's, in its currency. See [[Pricing]]. |

Not created: parameter templates. A receive never changes an existing part's image or parameters; a part check in [[Check Mode]] writes only what you tick.

## Part parameters

Parameters are written inside the receive's transaction, each in its own savepoint. If InvenTree's validation refuses one value (for example a unique template whose value another part already has), only that parameter is skipped and the received card shows a notice. Any other error undoes the whole receive. What was filled and skipped is recorded in the stock item's metadata under `part_parameters`. Without `part.change` no parameter is written, and the bag is still received. Rules for values and mapping: [[Parameters]].

## The part image

The photo is downloaded only after the receive's transaction has committed. The part, its stock and everything else are already saved by then. A photo problem never blocks or undoes a receive: the part stays without an image and the card shows a short notice saying why, for example the download timed out, the file was too large or not an image.

- Only `https` links on DigiKey's photo host (`mm.digikey.com`) are downloaded. A redirect to another host is refused.
- The download stops after about 10 seconds or 5 MB.
- The file must be a JPEG, PNG, WebP or GIF image (only the first frame of a GIF is kept). It is decoded and saved again, which drops metadata such as EXIF, and shrunk to at most 2048 pixels per side. JPEG stays JPEG; everything else becomes PNG.
- The file is named after the MPN, under InvenTree's `part_images/`.
- A retried submission does not download again.
- Turn it off with the **Add product photos to parts** plugin setting.

## The stock item

Every bag becomes its **own new stock item**. Bags are never merged into an existing stock item, so lot and date code stay traceable per bag. InvenTree can merge stock items later if you want.

| Field | Value |
|---|---|
| Part, supplier part | As matched or created |
| Location | The location on the card |
| Quantity | The quantity on the card, in pieces. It is not multiplied by the supplier part's pack quantity. |
| Batch | The label's lot code (`1T`) |
| Packaging | The supplier part's packaging |

### Metadata

The rest of the label goes into the stock item's metadata, under the key `bingoblin`. It is visible through InvenTree's metadata API.

| Key | Content |
|---|---|
| `supplier` | `DigiKey` |
| `digikey_product_number` | The DigiKey part number on the label |
| `manufacturer_part_number` | The verified MPN |
| `label_quantity` | The quantity printed on the label |
| `lot_code`, `date_code`, `country_of_origin` | From the label |
| `sales_order`, `invoice`, `customer_purchase_order` | From the label, when present |
| `prepack_license_plate` | The `J` field of a prepacked bag |
| `raw_barcode` | The scan as received |
| `receipt_key` | A name for this bag, used for duplicate detection (below) |
| `received_at`, `received_by_username` | When and by whom |
| `plugin_version` | The plugin version that wrote it |
| `part_parameters` | The parameters filled (`filled`) and skipped with why (`skipped`), for a new part |
| `receive_id`, `created_record_ids` | Used to answer a retried submission with what it wrote, instead of writing again |

### Stock history

The stock item's creation entry in InvenTree's stock history names you as the user. Its note reads like:

```text
Received by the BinGoblin plugin (bingoblin) for <user>: DigiKey <part number>, lot <lot>, date code <date code>, country of origin <country>, sales order <order>, invoice <invoice>
```

Fields that the label lacks are left out. InvenTree caps history notes at 512 characters. If InvenTree's audit log is turned off, no history entry is written.

## Duplicate bag detection

Before writing, the plugin looks for stock items it received earlier from the same bag, using the metadata above:

- A **prepacked** bag matches on its license plate (`J`), which is unique per bag.
- A **picked** bag matches on the DigiKey part number, lot and label quantity, and on the sales order unless one of the two scans lacks it. (A scan whose separators were dropped can lose the sales order.)

The `receipt_key` names the bag: `digikey:prepack:<license plate>`, or `digikey:picked:<part number>|<sales order>|<lot>|<quantity>`. It is empty when the label has no part number, lot or quantity, for example a manual entry. Then no duplicate can be detected.

When a duplicate is found, the card says **This bag was already received** and links to the earlier stock items. Receiving it again needs **Receive again anyway**.

## Concurrency and retries

- Two receives running at the same time are serialised. The second sees what the first created. A double submit cannot create the same part or company twice: the second becomes a duplicate, or adds stock to the part the first created.
- A retry of the same submission (for example after a network error) is answered with the stock item the first attempt wrote, if it wrote one.

## Checks, in order

The first check that fails answers, and nothing is written:

1. The scan is still receivable (the data has not changed since the card was shown).
2. You have the needed permissions. See [[Permissions]].
3. The DigiKey variant is chosen, when needed.
4. A category is chosen for a new part, and it is not structural.
5. The location exists and is not structural.
6. The quantity is a whole number above zero.
7. The bag was not received before, or you chose **Receive again anyway**.

InvenTree's own validation also runs on every record. If InvenTree, or another validation plugin, refuses to save a record, nothing is written and the card names the error.

## Remembered choices

On a successful receive, the category you picked for a new part is remembered for its DigiKey category, and each parameter you mapped on the card is remembered for its DigiKey parameter. On any other outcome nothing is written, not even a remembered choice. See [[How Matching Works]].
