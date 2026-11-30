# Roadmap

| Milestone | Scope | Status |
|---|---|---|
| 1 | Scan & Receive page, DigiKey label decoding (picked and prepacked), manual entry, scan queue, garbled-scan detection, scanner setup tab with a NETUM C750 profile | Done |
| 2 | DigiKey API lookup and matching to InvenTree: manufacturer + MPN first, then supplier part number, no fuzzy merging; remembered manufacturer choices | Done |
| 3 | Receive: atomic creation of manufacturer, part, manufacturer part, supplier part and stock item, or stock added to an existing part; remembered categories; sticky stock location; duplicate bag detection | Done in 0.3.0 |
| 4 | Mouser and LCSC labels | Planned |
| Later | Adjust or check out stock from a rescan, directly on the scan page | Planned |

## Not planned yet

These are out of scope for now. They may come later:

- pricing;
- part parameters and part images;
- undo of a receive from the plugin;
- an override for a label that disagrees with DigiKey.

Ideas and requests are welcome as [issues](https://github.com/smelting/inventree-scan-import/issues).
