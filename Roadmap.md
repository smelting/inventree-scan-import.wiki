# Roadmap

| Milestone | Scope | Status |
|---|---|---|
| 1 | Scan & Receive page, DigiKey label decoding (picked and prepacked), manual entry, scan queue, garbled-scan detection, scanner setup tab with a NETUM C750 profile | Done |
| 2 | DigiKey API lookup and matching to InvenTree: manufacturer + MPN first, then supplier part number, no fuzzy merging; remembered manufacturer choices | Done |
| 3 | Receive: atomic creation of manufacturer, part, manufacturer part, supplier part and stock item, or stock added to an existing part; remembered categories; sticky stock location; duplicate bag detection | Done in 0.3.0 |
| 4 | LCSC labels ([[LCSC]]) | Done in 0.6.0 |
| 4 | Mouser labels ([[Mouser]]) | Done in 0.12.0 |
| 5 | [[Check Mode]]: stock check and part check on the scan page | Done in 0.5.0 |
| 8 | [[MPN Search]]: bags with no supplier label | Done in 0.16.0 |
| 9 | [[Part Page]]: fill a part from its supplier on InvenTree's part page | Done in 0.17.0 |
| 10 | [[Pricing]]: supplier price breaks on receive and check, and a periodic refresh | Done in 0.18.0 |
| 11 | [[TI Labels]]: TI 2D labels, received as DigiKey parts | Done in 0.19.0 |
| Later | Bulk part check, check out stock from a rescan | Planned |

## Not planned yet

These are out of scope for now. They may come later:

- undo of a receive from the plugin;
- an override for a label that disagrees with DigiKey.

Ideas and requests are welcome as [issues](https://github.com/smelting/inventree-bingoblin/issues).
