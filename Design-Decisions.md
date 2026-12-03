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
8. **No parameter is dropped silently.** Every parameter template of the new part's category is accounted for: filled by the supplier, a category default, DigiKey as a fallback, or the user, or left empty because the user ticked "Leave the rest empty". (0.13.0)
9. **One template per quantity.** A part gets each quantity (package, rated voltage, ...) once, however many suppliers name it. Different supplier names map into one InvenTree template; the category's own templates are matched first. See [[Parameters]].

## DigiKey lookup

| Situation | Rule |
|---|---|
| When the lookup runs | Automatically after every good scan. A garbled scan is never looked up. |
| DigiKey does not know the label's part number (for example an old number that DigiKey renamed) | Search by the label's MPN. If there is no MPN or no exact match, ask the user to type the MPN. |
| An MPN search finds several exact matches | Up to 5: show them and let the user pick. More: "too many matches", and the user narrows by manufacturer name. Nothing is picked automatically. |
| The label's MPN differs from DigiKey's, or its DigiKey part number is not one of the product's variants | Block, showing both values. Each difference is a row; the user picks the label's or DigiKey's value per row (or types the MPN). Nothing is preselected. An MPN difference also needs "I checked the bag". A DigiKey part number that differs only in its packaging code (`-1-ND` Cut Tape, `-2-ND` Tape & Reel, `-6-ND` Digi-Reel; same base, same MPN) is explained as a packaging variant. The server re-checks every choice against a fresh lookup, and the choices are recorded in the stock item metadata and tracking note. |
| Region, language, currency | US, English, USD. The prices are saved in USD ([[Pricing]]). |
| DigiKey account ID | Not set. Lookups use public pricing. |
| Credentials | Protected plugin settings in the Admin Center. |

## LCSC lookup

| Topic | Rule |
|---|---|
| Source | LCSC's public product data, by C-number only. No account, no search by MPN. |
| Identity | LCSC's answer must be for the scanned C-number, and its MPN must equal the label's `pm` exactly; otherwise the card is blocked. |
| Failures | Off, rate limited, unreachable, server error, unreadable answer, not found: each blocks with its reason. Nothing is guessed from the label alone. |
| Shared code | LCSC answers are mapped onto the same product model as DigiKey's, so matching, plans, receiving and check mode are one code path with a supplier profile. |
| Memory | Remembered manufacturers, categories and parameter mappings are per supplier: supplier ids are not comparable. |
| Politeness | A User-Agent naming BinGoblin only, 10 s timeout, 30 lookups a minute, 15-minute cache. |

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
| Part image | A new part gets DigiKey's product photo as its image, downloaded after the receive has committed, so the download never holds the lock and a failed receive leaves no file. Only https from DigiKey's photo host, at most about 10 s and 5 MB, decoded and re-encoded so only a clean JPEG or PNG is stored. A photo problem is a notice, never a failed receive. A receive never changes an existing part; [[Check Mode]] can. A setting turns it off. |
| Part parameters | A new part's DigiKey parameters fill existing templates only (enabled, model type Part or none); templates are never created. Same name (trimmed, any case) fills; any other DigiKey parameter can be mapped on the card to a template or to "skip always", remembered by DigiKey's ParameterId on a committed receive, listed and forgettable. Values with units only when certain (one number, a known unit, every equivalent form agreeing); text templates take DigiKey's text. Category parameters are added as InvenTree does and updated, never duplicated. Each parameter has its own savepoint: a refused value is a notice, any other error undoes the receive. A receive never changes an existing part ([[Check Mode]] can), and parameters never affect matching. See [[Parameters]]. |
| Every category parameter (0.13.0) | Each template of the picked category has exactly one source: supplier, category default, DigiKey fallback, typed, left empty, or missing. A missing one is an input on the card (a select for choices, Yes/No for a checkbox, a value checked against the template's units, otherwise text), and Receive waits until it is filled or "Leave the rest empty" is ticked. The server re-checks every typed value and refuses with one error per row; nothing is written then. What filled each template is recorded in the receipt metadata. |
| DigiKey fallback (0.13.0) | Only for an LCSC or Mouser bag, only for templates still empty, and only with DigiKey credentials and at least 100 requests of DigiKey's daily quota left for DigiKey bags. One keyword search for the exact MPN; a product counts only when its MPN is letter for letter the same and its manufacturer is the same InvenTree company. Packaging variants must agree on a value. It fills parameters only: no DigiKey supplier part, name or identity comes from it. The values are labelled "from DigiKey" and the stock note names them; the search is cached for an hour; when it cannot run, the card says why in one line and the receive goes ahead. |
| One template per quantity (0.15.0) | Matching order: the category's templates (by alias or merged name, exact name, the one template of the same quantity, a remembered mapping), then templates outside the category only if nothing in it matched. An alias of a category template never fills another template by exact name. No template and no quantity is filled twice; the supplier's value beats the DigiKey fallback. Before a category is picked the matches are provisional and are matched again. Part check uses the same rules. |
| Duplicate templates (0.15.0) | Settings > Duplicate parameters merges a duplicate ("Package") into its canonical template ("Package / Case"). The preview ticks nothing; a conflict is never merged (the part keeps both). Merging needs `part.change`, moving category links `part_category.change`; each merge is recorded with who and when, and the name fills the canonical template in later scans until the record is forgotten. A merge never deletes a template: deleting is a separate, typed confirmation, for staff, only once nothing uses it. |
| Out of scope for now | Undo. The datasheet is attached to a new part as a link. |

## Check mode

See [[Check Mode]].

| Topic | Rule |
|---|---|
| Identity | The same as receiving: the DigiKey supplier part, else MPN + manufacturer. Anything uncertain is refused with a reason, never guessed. A part that does not exist is offered Receive. Picking another part than the label's supplier part names blocks. |
| Stock item | The one BinGoblin received this exact bag into (receipt metadata). Otherwise the user picks from the part's countable stock items. A receipt of this bag on another part blocks. |
| Count | Typed by the user; the field starts empty, with a one-click "use label quantity". Written with InvenTree's stocktake, so a "Stock counted" history entry names the plugin and the user. 0 is refused where InvenTree would delete the item. |
| Parameters | Previewed; nothing is written until Apply. The category's templates the part has no value for are offered like a receive's, and Apply waits until they are filled or left empty. Missing and reformat (same value, other text) are ticked; different values are shown side by side and unticked. A ticked row is written only while its value is still what the user saw. One savepoint per parameter. |
| Photo | Add is ticked for a part without an image; replace is unticked. The same download rules as receiving. |
| Retries | A client id per submission; a retry answers what was written and writes nothing. |

## Mouser (0.12.0)

- **Exact MPN only.** Mouser's Search API is asked with the option Exact, and only a part whose MPN equals the label's 1P, letter for letter, counts. Several Mouser part numbers for one MPN are listed for the user to pick.
- **The label's 1V and Mouser's manufacturer must be one company.** Mouser prints short names ("TI"). The two names count as one company only when both lead to the same InvenTree manufacturer by exact name or a remembered pick. Otherwise the user confirms Mouser's company once, and the pick is remembered for both names. Names are never matched by similarity.
- **Ids from names.** Mouser sends no ids for manufacturers, categories or attributes, while remembered choices are keyed by id. BinGoblin derives an id from the exact name (the first 48 bits of its SHA-256), so only exactly the same name shares a remembered choice.
- **Receipt key = sales order + order line + MPN** (`11K`, `14K`, `1P`). One Mouser bag holds one line of one sales order: a reprinted label gives the same key, and a second line of the same part is another bag. The label has no bag id, unlike LCSC's `pdi`.
- **Request limits.** Mouser allows 30 searches a minute and 1,000 a day per key; BinGoblin counts its own requests against both and refuses beyond them without asking Mouser. Answers are kept for an hour; failures are not kept.

## TI 2D labels (0.19.0)

| Rule | Why |
|---|---|
| A TI label is found at DigiKey by its exact `1P` with manufacturer named exactly **Texas Instruments**, and received as a DigiKey part. | The label names no supplier part; DigiKey gives the supplier part, parameters, photo and prices. Mouser and LCSC are not asked; there is no TI API. |
| `1P` is kept letter for letter, suffix included; letter case aside it must equal DigiKey's MPN. | `TL082IDR` and `TL082ID` are different orderable parts. |
| `P` is never the MPN. | On a TI label `P` is the customer's own number. |
| The DigiKey packaging is always picked by the user. | The label does not say whether the bag is Cut Tape, Tape & Reel or Digi-Reel. |
| No exact match blocks the card; nothing is received. | Nothing is guessed. The lot, date code and ship trace code stay visible. |
| A TI lookup is refused while fewer than 100 DigiKey requests are left today. | The same reserve as the DigiKey parameter fallback keeps requests for DigiKey bags. |
| Receipt key = `1P` + `1T` + `31T` (**provisional**). | `1T` is TI's ship trace code, one per shipping container. Six real labels from different orders each had their own `1T`; whether one order's bags share a `1T` is still open. |
| `7K` and `N` are accepted but not used (0.19.1); any other unknown identifier still marks the scan garbled. | Real TI-store labels end with an empty `7K` and `N00`. TI's specification does not explain them, so they get no meaning. |
| `23L` alpha-3 is converted with an explicit table; an unknown code is kept. | No guessing of countries. |

## MPN search (0.16.0)

| Rule | Why |
|---|---|
| Only an exact MPN counts, case and surrounding spaces aside | `#PBF`, `-TR` and similar suffixes are different parts. Near misses are never shown. |
| Grouped by manufacturer; several are picked by the user, nothing preselected | The same MPN can belong to two manufacturers. |
| One manufacturer is taken without asking only when every supplier answered completely | A failed supplier or a cut-short list might hide a second manufacturer. |
| An unknown manufacturer spelt two ways stays two groups | Names are never merged by similarity. |
| No supplier part unless ticked | The bag did not come from a supplier; a supplier part would claim it did. |
| No receipt key, no "already received" warning | Nothing on a typed MPN names the bag. |
| A typed manufacturer only when no supplier lists the MPN, and never remembered | It has no supplier id to remember it by. |
| LCSC is not searched | LCSC searches by MPN only through its keyed partner API; BinGoblin uses only LCSC's public data. |

## Fill from supplier on the part page (0.17.0)

| Rule | Why |
|---|---|
| The panel only reuses Part check: the part's own supplier or manufacturer part stands in for the label, and identify, the matcher and the apply code are the scan's | One identity rule everywhere; the part page cannot identify a product a scan would not. |
| The server turns the picked source into the lookup; the browser sends only which of the part's sources (a key) and its ticks | The browser is not trusted with a part number or a part id. A key that is no longer the part's is refused. |
| Default: the one DigiKey supplier part, else the one Mouser, else the one LCSC, else the one manufacturer part (by MPN) | DigiKey's data is the richest; a supplier part number is more specific than an MPN search. |
| Two of the first kind present means no default, and the user picks | Cut tape and reel, or two MPNs, are not guessed between. |
| The product must be this very part, identified for certain; otherwise nothing is offered | A supplier part pointing at another part's product is a data error to fix in InvenTree, not to fill from. |
| An MPN source searches only under the part's own InvenTree manufacturer | The part already says who makes it; another manufacturer's product with the same MPN is another part. |
| Preview is refused when DigiKey's daily requests are down to the reserve; Apply is not | The reserve is for scanning; an Apply after a preview finishes what the user started, and DigiKey's answer is cached for an hour. |
| No automatic page reload after Apply; a button does it | Reloading the part remounts the panel, which would hide the list of what changed. |
| The record is Part check's, plus `filled_on_part_page` and the source | One history shape for both ways of checking a part. |

## Pricing (0.18.0)

```mermaid
flowchart LR
    S["Supplier answer"] -->|"prices"| R["Replace all breaks"]
    S -->|"no prices / error / no answer"| K["Keep the old breaks"]
    S -->|"obsolete / SKU not listed"| F["Flag, keep the old breaks"]
```

| Rule | Why |
|---|---|
| Prices are InvenTree's own supplier price breaks; no parallel store | InvenTree's part pricing, purchase orders and BOM costing then use them, with InvenTree's currency handling. |
| The supplier's own currency, never converted | A conversion would bake in one day's exchange rate; InvenTree converts when it prices. |
| A currency InvenTree has not enabled is not stored | InvenTree could not convert it. |
| Replace, never merge; keep the old prices on no answer, an error or no prices | A merged list would mix two days' prices; an empty answer is no reason to forget the last known ones. |
| Only the exact SKU's price list; the refresh never looks up by MPN | The SKU is the supplier part's identity. A product that no longer lists it is flagged for a person to look at, never re-identified. |
| Nothing but the price breaks, the metadata and a flagged Note change | Identity fields (SKU, part, supplier, manufacturer part, packaging, pack quantity) are never touched. |
| The Note is written only when empty or still BinGoblin's | A note someone typed is theirs. |
| Prices on receive and check need `purchase_order.add` and `purchase_order.delete`, and are skipped without them | InvenTree's own rule for price breaks; a missing price permission must not stop a receive. |
| Prices are saved on Receive, Record count or Apply, never on a scan | Nothing is written before the user confirms. |
| The refresh is off by default | It spends the supplier's daily quota. |
| Every 30 minutes a small batch: 50 DigiKey, 25 Mouser, 25 LCSC; at most 900 per supplier per day; a run stops after 45 seconds | Spread over the day, it never starves scanning of quota and never holds a worker long (InvenTree's worker timeout is 90 seconds). |
| DigiKey stops when DigiKey itself reports 100 or fewer requests left today | Its count includes the bag lookups, which BinGoblin cannot see otherwise; the 100 are kept for scanning. |
| Never-asked parts first, then the oldest last attempt; a failed attempt waits a full interval | Every part gets its turn; a part that always fails cannot block the others. |
| Inactive supplier parts are skipped | They are not bought any more. |
| One run at a time, with a lock that a killed worker's run gives up after 5 minutes | Refresh now and the schedule must not ask twice. |

## Later

- Checking out stock from a rescan on the scan page is planned for later; stock counts are done in [[Check Mode]]. A bulk part check may reuse the same code as the [[Part Page]] panel.
