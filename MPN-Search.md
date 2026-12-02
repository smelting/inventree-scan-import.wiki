# MPN Search

Some bags have no supplier label: a loose reel, a sample, a part from a drawer. From **version 0.16.0** you can type the **manufacturer part number** instead. BinGoblin searches DigiKey and Mouser for it and receives the part with no supplier part, unless you ask for one.

![The manual entry with "Manufacturer part number" picked and BGX7001-Q1 typed](images/mpn-search-entry.png)

In the **Supplier** box below the scanner field, pick **Manufacturer part number**, type the MPN from the bag and press **Look up**. It works in Receive, Stock check and Part check.

## At a glance

| Step | What BinGoblin does |
|---|---|
| 1. Search | Asks DigiKey and Mouser at the same time, each only when it is set up. A supplier that fails is shown on the card and never stops the other. |
| 2. Exact MPN only | Keeps only products whose MPN is the typed one letter for letter. Case and spaces around it do not matter. |
| 3. Group | Puts what it found under each manufacturer. |
| 4. Decide | One manufacturer: used. Several: you pick. None: you type it. |
| 5. Fill | Fills the card from one supplier's product (DigiKey by default; you can switch). |
| 6. Receive | You type the quantity and press **Receive**. No supplier part unless you tick one. |

## Which suppliers are searched

| Supplier | Searched? | Badge on the card |
|---|---|---|
| DigiKey | Yes, when the DigiKey API is set up ([[DigiKey API Setup]]) | **DigiKey: found (n)**, **no exact match**, **not set up** or **failed** |
| Mouser | Yes, when a Mouser Search API key is set ([[Mouser]]) | the same |
| LCSC | **No** | **LCSC: cannot search by MPN** |

> **Why not LCSC?** LCSC offers search by manufacturer part number only through its partner API, which needs an approved key. BinGoblin uses only LCSC's public product data, which is looked up by C-number. For an LCSC part, type its C-number with **LCSC** picked instead.

Searches go through the same limits and caches as a scanned bag: DigiKey's answers are kept for an hour, and Mouser's 30 a minute and 1,000 a day limits count the search.

## Exact means exact

| Typed | Supplier lists | Counts? |
|---|---|---|
| `BGX7001-Q1` | `bgx7001-q1` | Yes: case does not matter |
| `BGX7001-Q1` | `BGX7001-Q1-TR` | No: a different part (tape and reel) |
| `BG7001IDE#PBF` | `BG7001IDE` | No: a different part (lead-free suffix) |

A near miss is never shown, so it cannot be picked by accident.

## One manufacturer

![BGX7001-Q1 found at DigiKey and Mouser, both from Acme Semiconductor: the card shows "the only one", the data source picker and three unticked "Also add" options, with the Mouser one ticked](images/mpn-search-receive-plan.png)

- **The only one.** Every supplier that answered agrees on one manufacturer, so it is used without asking. If a supplier failed or cut its list short, you are asked instead: there might be another manufacturer.
- **Fill the card from.** Pick which product's description, photo, category and parameters fill the new part. DigiKey's is picked by default, else Mouser's. Parameters missing from it are filled or asked for as usual ([[Parameters]]), with **Leave the rest empty**.
- **Also add … as a supplier part.** One unticked box per supplier part number. The bag did not come from that supplier, so nothing is added unless you tick it. Ticking one adds the supplier part to the part (and the supplier company, if InvenTree has none). A box whose part number belongs to another part is blocked.
- **Quantity** is typed: there is no label to read it from.

## Several manufacturers

![BGX7002 is made by Acme Semiconductor (DigiKey) and Globex Devices (Mouser): the card asks "Which manufacturer is on the bag?" with nothing preselected](images/mpn-search-pick-manufacturer.png)

The same MPN can belong to different manufacturers. Read the bag and press **This manufacturer** on the right one. Nothing is preselected. After the pick the card says **your pick** and offers **Use … instead** for the others.

## No supplier lists it

![BGX9999: DigiKey and Mouser have no exact match, so the card asks for the manufacturer on the bag, or offers retrying with a supplier part number](images/mpn-search-no-match.png)

- **Type the manufacturer** on the bag and press **Use this manufacturer**. The part is created by hand: you pick the category and fill its parameters. If no InvenTree manufacturer has exactly that name, you are asked which one it is, or to create it.
- **Retry with a supplier part number instead** switches the manual entry back to DigiKey with the cursor in the part number box.

## An existing part

When InvenTree already has a part with this manufacturer and MPN, the card offers **Add stock**, with the same hint about the stock you already have as for a scanned bag. A part only InvenTree knows (no supplier lists it) is found too.

## What gets written

![Received: 100 x BGX7001-Q1 into Shelf A; the part, manufacturer part, the ticked Mouser supplier part and the Mouser supplier company were created](images/mpn-search-received-card.png)

| | Scanned bag | MPN search |
|---|---|---|
| Supplier part on the stock item | the bag's | none |
| Supplier parts on the part | the bag's | only the ones you ticked |
| Quantity | from the label | typed |
| "Already received" warning | yes | no: nothing names the bag |
| Stock note | `DigiKey <sku>, lot …` | `identified by manufacturer part number search for "BGX7001-Q1" (data from DigiKey BGX7001-Q1-ND / …)` |

The stock item's metadata records the typed MPN, the data source, what every supplier answered and the supplier parts added.

API: [docs/api/identify.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/identify.md#manufacturer-part-number-search), [receive.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/receive.md#manufacturer-part-number-search).
