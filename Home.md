# BinGoblin for InvenTree

Scan the bags from your component orders with a USB barcode scanner. BinGoblin looks each one up at DigiKey, Mouser or LCSC, matches it to your InvenTree parts and receives it into stock. There is no purchase order and no typing.

![The BinGoblin page (Scan tab) after scanning a DigiKey bag: the card shows what Receive will create, the part parameters from DigiKey, the category and the quantity](images/hero-scan-page-with-receive-plan.png)

## Three modes, one scan page

A toggle at the top of the **Scan** tab in **BinGoblin** picks what a scan does.

| Mode | A scan... | Read more |
|---|---|---|
| **Receive** | creates the part if needed and adds the bag as a new stock item | [[Scanning and Receiving]] |
| **Stock check** | finds the bag's stock item so you can record what you counted | [[Check Mode]] |
| **Part check** | compares the part's parameters and photo with the supplier's and fixes what you tick | [[Check Mode]] |

Stock check and part check need **version 0.5.0** or later.

No supplier label on the bag? Type its manufacturer part number: [[MPN Search]] (0.16.0).

No bag at all? Fill a part from its supplier on InvenTree's own part page: [[Part Page]] (0.17.0).

## The working principle

- **Identity first.** Getting the component right matters more than anything else.
- **The MPN is canonical.** The manufacturer part number, together with the manufacturer, identifies a part. Supplier part numbers come second.
- **Nothing is guessed.** Values are compared exactly. A similar name is a suggestion, never a match.
- **You decide when the plugin is not sure.** It asks on the scan card, and it writes nothing until you press **Receive**, **Record count** or **Apply ticked changes**.

## Start here

1. [[Installation]]
2. [[DigiKey API Setup]] (LCSC needs no setup: [[LCSC]]; Mouser needs a free key: [[Mouser]]; TI's own labels use DigiKey: [[TI Labels]])
3. [[Scanner Setup]]: set up the scanner, with a guided wizard for the NETUM C750.
4. [[Starter Categories]]: create a ready-made category tree with its parameter templates in one click.
5. [[Parameters]]: create the parameter templates DigiKey's values fill, or adjust the starter ones.
6. [[Scanning and Receiving]]
7. [[Check Mode]]

Something wrong? See [[FAQ and Troubleshooting]].

## Status

| Supplier | Decode labels | Look up and match | Receive | Check |
|---|---|---|---|---|
| DigiKey | Yes | Yes | Yes | Yes (0.5.0) |
| Mouser | Yes (0.12.0) | Yes (0.12.0) | Yes (0.12.0) | Yes (0.12.0) |
| LCSC | Yes (0.6.0) | Yes (0.6.0) | Yes (0.6.0) | Yes (0.6.0) |
| TI 2D label (as DigiKey) | Yes (0.19.0) | Yes (0.19.0) | Yes (0.19.0) | Not yet |

See [[Roadmap]].

## Reference

- [[How Matching Works]]: how a scan is tied to a manufacturer, part and supplier part.
- [[What Gets Created in InvenTree]]: every record and field the plugin writes.
- [[Permissions]]: which InvenTree roles a user needs.
- [[Starter Categories]]: the starter tree, its rules and every leaf's templates.
- [[Supported Labels]]: the label formats and fields the plugin reads.
- [[LCSC]]: LCSC bags, the lookup and its settings.
- [[Mouser]]: Mouser bags, the Search API key, the lookup and its settings.
- [[TI Labels]]: Texas Instruments' own 2D labels, received as DigiKey parts.
- [[Design Decisions]]: the rules the plugin follows, and why.
- [[Development]]: running the tests, the dev server and the wiki screenshots.
