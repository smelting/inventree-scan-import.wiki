# TI Labels

BinGoblin reads the **TI 2D label**, Texas Instruments' own label on reels, tubes, trays and bags bought from TI, from **version 0.19.0**. A TI label names no supplier part, so BinGoblin finds the part at **DigiKey** by the TI part number and receives the bag as that DigiKey part. It needs the DigiKey API set up ([[DigiKey API Setup]]); Mouser and LCSC are not asked.

![A TI label scanned: the card asks which DigiKey packaging the bag is, shows the TI explanation, the label's lot, date code, country and TI ship trace code](images/ti-label-packaging-pick.png)

## What happens when you scan a TI label

| Step | What BinGoblin does |
|---|---|
| 1. Recognise | A DataMatrix with `V0033317` (TI's supplier id), `1P`, and at least one field only TI prints (`31T`, `4W`, `20L` to `23L`, `E`, `3Z`). DigiKey and Mouser labels are recognised first, exactly as before. |
| 2. Decode | `1P` is the MPN, letter for letter with its suffix (`R`, `T`, `/NOPB`), and a pre-production `P` prefix (`PTPS…`) is kept too. `P` is your own part number and is never taken as the MPN. |
| 3. Look up | DigiKey is searched for exactly the `1P`. Only a product with the same MPN (letter case aside) **and** DigiKey's manufacturer named exactly **Texas Instruments** counts. Nothing similar is ever taken. |
| 4. Pick the packaging | The label does not say which DigiKey packaging the bag is (Cut Tape, Tape & Reel, Digi-Reel), so you pick it. BinGoblin never guesses. |
| 5. Receive | As a DigiKey bag: DigiKey supplier part, parameters, photo and price breaks. |

![The plan after picking Cut Tape: DigiKey supplier part 296-00000-1-ND, category Operational amplifiers, quantity 2500 and the lot as batch](images/ti-label-receive-plan.png)

![The received TI bag](images/ti-label-received-card.png)

## The fields BinGoblin reads

| Field | TI meaning | Used for |
|---|---|---|
| `1P` | TI orderable part number, with its packing suffix | MPN: DigiKey lookup (exact), matching |
| `P` | Your own part number (usually empty) | Shown as the customer part number, never the MPN |
| `Q` | Quantity in the container. Required. | Stock quantity |
| `V` | TI's supplier id, always `0033317` | Recognising the label |
| `1T` | Ship trace code, one per shipping container (not the lot) | Duplicate detection, metadata, tracking note |
| `31T` | Lot | Stock item batch, duplicate detection |
| `D` | Date code, `YYWW`, often `+N` extra shelf-life years (`+5` on most real labels) | Metadata |
| `23L` | Assembly country, ISO alpha-3 (`MEX`) | Country of origin, converted to alpha-2 (`MX`); an unknown code is kept as printed |
| `2P` | Revision, such as `A`, `B2`, `A0` | Kept with the raw scan only |
| `E` | Environmental category, `EG4` or `EX4` seen | Kept with the raw scan only |
| `3Z` | MSL / peak temperature / floor life `;//;` seal date `MMDDYY` | Kept with the raw scan only |
| `L` | Four digits | Kept with the raw scan only |
| `7K`, `N` | Printed last on real TI-store labels: `7K` empty, `N` = `00`. TI's specification does not explain them. | Accepted (0.19.1), not used |
| `4W`, `6P`, `20L` to `22L`, other `nT` | Finish state, other TI codes | Kept with the raw scan only |

An unknown field or a missing `Q` marks the scan garbled ([[Garbled scans]]). A TI scan whose GS separators were lost is refused: its fields have no fixed lengths to split them again. A scanner that types a backtick for GS works ([[Scanner Setup]]).

## When DigiKey has no exact match

![DigiKey has no exact match for the TI part number: the card is red, nothing can be received, and the lot, date code and TI ship trace code are shown as printed](images/ti-label-no-digikey-match.png)

Nothing is received. The card names any other manufacturer DigiKey lists the same number by. This is the only warning a TI label shows.

## What gets written

| Record | Value |
|---|---|
| Supplier part | The DigiKey part number you picked, on the DigiKey supplier company |
| Manufacturer | Texas Instruments |
| Stock item | Quantity `Q`, batch `31T` |
| Stock item metadata | `digikey_product_number`, `ti_ship_trace_code`, date code, country, raw scan, receipt key |
| Tracking note | The DigiKey part number and "TI label, ship trace code ..." |

## The same bag twice

The receipt key is `ti:trace:<1P>|<1T>|<31T>`: the TI part number, the ship trace code and the lot. Scanning a bag with the same key again shows the earlier receipt on the card, as for DigiKey. Press **Receive again anyway** if it really is another bag.

> **Checked against real TI-store labels (0.19.1).** Six real labels confirmed the field order (P, 1P, 6P, 2P, Q, V, 1T, 4W, D, 31T, 20L to 23L, E, 3Z, L, 7K, N), the alpha-3 countries (CHN, MEX, MYS, PHL, THA, TWN) and a scanner sending GS as a backtick with RS dropped. Before 0.19.1, `7K` and `N` made every real TI label read as garbled.
>
> **Still provisional:** the receipt key. Each of the six labels, from different orders, had its own `1T`; whether bags of one order share a `1T` is not known yet.

## DigiKey requests

A TI lookup is one DigiKey keyword search, kept for an hour. When fewer than 100 DigiKey requests are left today, BinGoblin does not search for a TI label, so the rest stay for DigiKey bags.
