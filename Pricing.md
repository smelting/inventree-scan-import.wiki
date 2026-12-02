# Pricing

From **version 0.18.0** BinGoblin keeps the quantity price breaks of your DigiKey, Mouser and LCSC supplier parts in InvenTree. They are InvenTree's own **supplier price breaks**, so InvenTree's part pricing, purchase orders and BOM costing use them. BinGoblin keeps no prices of its own.

```mermaid
flowchart LR
    A["Receive or check a bag"] -->|"the bag's SKU"| P[("Supplier price breaks<br/>in InvenTree")]
    S["Scheduled refresh<br/>(off by default)"] -->|"exact SKU only"| P
    P --> I["InvenTree pricing,<br/>BOM costing"]
    S -->|"obsolete / not listed"| F["Flag + supplier part Note<br/>Settings › Pricing"]
```

| When | What happens to the prices |
|---|---|
| A bag is scanned | The card shows the supplier's price table. Nothing is written. |
| You press **Receive**, **Record count** or **Apply** | The supplier part's price breaks become the supplier's. |
| The refresh runs | The same, for every supplier part that is due, a few at a time. |
| The supplier answers without prices, with an error or not at all | The old prices stay. |

## On the card

![A DigiKey capacitor's card: DigiKey's price per unit in USD at 1+, 10+, 100+, 500+, 1,000+ and 4,000+, and "and 1 larger break, saved with the others"](images/pricing-card-price-table.png)

The table is the price list of the very part number on the label (cut tape here), in the supplier's currency. It shows the first six breaks; the rest are saved too.

After the receive, the card says what was saved:

![The received card with the line "Saved 7 price breaks (USD) on 399-C0805C152K5RACTUCT-ND"](images/pricing-received-card.png)

They are on the supplier part's **Supplier Pricing** panel in InvenTree:

![InvenTree's supplier part page, Supplier Pricing panel: seven price breaks from 1 at $0.10 to 8000 at $0.0108](images/pricing-inventree-price-breaks.png)

Saving prices needs the InvenTree permissions `purchase_order.add` and `purchase_order.delete` (InvenTree's own rule for supplier price breaks). Without them the receive still happens and the card says the prices were not saved. See [[Permissions]].

## Each supplier's prices

| Supplier | Prices come from | Currency |
|---|---|---|
| DigiKey | The price list of the variation whose number is the SKU (cut tape, reel and Digi-Reel each have their own) | DigiKey's site currency: USD |
| Mouser | Mouser's price breaks for the Mouser part number | The currency Mouser states on each break |
| LCSC | LCSC's ladder prices for the C number | USD |

Prices are stored in the supplier's currency, never converted. InvenTree converts them when it prices a part, using its exchange rates. A currency InvenTree has not enabled (**Admin Center › Pricing**) is not stored, and the card says so.

## The periodic refresh

Turn it on in **Admin Center › Plugins › BinGoblin**:

| Setting | Default | |
|---|---|---|
| **Refresh supplier prices** | Off | Nothing is asked while it is off. |
| **Price refresh interval** | Daily | Daily, weekly or monthly: how old a part's prices may get. |
| **Refresh DigiKey / Mouser / LCSC prices** | On | Leave a supplier out. |

It also needs InvenTree's **Enable schedule integration** (Admin Center › Plugin settings) and a running InvenTree background worker.

```mermaid
flowchart TD
    W["Every 30 minutes"] --> D{"Refresh on?"}
    D -->|no| X["Nothing"]
    D -->|yes| L["Due supplier parts,<br/>never asked first, then oldest"]
    L --> Q{"Quota left?"}
    Q -->|no| N["Wait for the next run"]
    Q -->|yes| R["Ask the supplier for the exact SKU"]
    R --> P["Replace the price breaks,<br/>record the time, set or clear the flag"]
    P --> Q
```

**Which supplier parts.** Active supplier parts of your DigiKey, Mouser and LCSC supplier companies whose SKU names one product. The product is always looked up by the SKU, never by the MPN. A supplier part whose SKU the supplier no longer lists is flagged, not re-identified.

**Quota.** The refresh shares the supplier's daily limit with your scanning, so it stays well inside it:

| Supplier | Per run | Per minute | Per day |
|---|---|---|---|
| DigiKey | 50 | 60 | 900, and stops when DigiKey reports 100 or fewer requests left today |
| Mouser | 25 | 25 (Mouser allows 30) | 900 (Mouser allows 1,000) |
| LCSC | 25 | 25 | 900 |

A run stops after 45 seconds. Parts left over are taken by the next run, so a big catalog is refreshed over several runs. At 900 a day per supplier, a daily interval keeps up to 900 supplier parts of each supplier fresh, a weekly one up to 6,300.

## Settings › Pricing

![The Pricing tab: Refreshing daily; Last run just now, Next run any moment, nothing due; the last run's counts (1 refreshed, 2 flagged); two flagged DigiKey supplier parts, one not found and one obsolete that DigiKey now sells as a reel](images/pricing-tab.png)

| Part of the tab | Shows |
|---|---|
| State | Refreshing, or why not (off, no schedule integration, no supplier can be asked). |
| **Last run**, **Next run** | When. A next run an hour late means no InvenTree worker is running. |
| **Due for a refresh** | Supplier parts waiting, per supplier. |
| **What the last run did** | Counts per supplier: refreshed, unchanged, without prices, failed, flagged, left for later. |
| **Refresh now** | Staff only. Runs one batch at once, inside the same quota. |
| **Flagged supplier parts** | Parts the supplier reports obsolete, discontinued, end of life or no longer listed, with a link to each. |

### Flags

| Flag | When | What stays |
|---|---|---|
| **Obsolete** | The supplier says obsolete, discontinued or end of life | The old prices |
| **Not found** | The supplier does not know the SKU any more, or answers with a product that no longer lists it | The old prices; the SKU is never changed |

A flagged supplier part's **Note** in InvenTree reads `BinGoblin: <reason>`, so it shows in InvenTree's own tables. BinGoblin writes the Note only when it is empty or still holds BinGoblin's text; a note you typed is never touched. The flag and the Note clear when the supplier lists the part as active again.

## Good to know

- Each run's summary is in InvenTree's log: `bingoblin: price refresh (schedule): 12 refreshed, ...`.
- The last attempt, the last refresh, the outcome and the flag are in the supplier part's metadata under `bingoblin_pricing`.
- API: [docs/api/pricing.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/pricing.md).
