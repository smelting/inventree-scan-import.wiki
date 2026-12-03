# Scanning and Receiving

Open **BinGoblin** in the top navigation bar. It opens on the **Scan** tab. Pick a stock location, keep the toggle on **Receive**, and scan a bag. The scanner types into the scan box.

![The Scan tab: the mode toggle, the stock location and the scan box](images/scan-page-receive-mode.png)

## 1. Scan

Each scan becomes a card, newest first. BinGoblin decodes the label, looks it up at DigiKey and matches it to your InvenTree data. Scans are queued in order and none are dropped, even when you scan faster than the server answers. Lookups run one at a time, oldest first, and each answer lands only on the card of its own scan.

No stock location chosen yet? A notice says so and every **Receive** button stays disabled. The location picker is searchable, structural locations cannot be picked, and the choice is kept in this browser.

## 2. Check the plan

The card says what **Receive** will create and what it will reuse, with the part parameters DigiKey fills, the category and the quantity:

![A New part card: the receive plan with the parameters from DigiKey, the category, the quantity and the product photo](images/receive-plan-new-part.png)

- **Add stock to an existing part** (green): InvenTree already has a part with this manufacturer and MPN.
- **New part** (blue): Receive creates it. Pick a category; a remembered pick for the same DigiKey category is preselected. The card then lists the category's parameters the supplier did not fill: type them in or tick **Leave the rest empty** ([[Parameters]]).
- **Yellow**: a question. Answer it on the card.
- **Red**: blocked. Fix the cause and rescan.

When the part already has stock, an **Already in stock** box on the card says where it is, with each location opening in a new tab. If the bag's location is none of those, the box says so, and **Receive into** changes this card's location only (not the page's). The box needs the InvenTree permission to view stock, and a new part shows nothing.

![The Already in stock box on an Add stock card: 3650 on Shelf A and 400 in Drawer 3, a notice that the bag goes to the receiving bench, and a Receive into button for each location](images/receive-existing-stock-hint.png)

## 3. Receive

Press **Receive**. Nothing is written before that. The card turns green and folds to one line:

![A received card: 4000 pieces into Shelf A, the records created, 7 parameters filled, the empty ESR category parameter left out, and the photo added](images/receive-received-card.png)

What exactly is written: [[What Gets Created in InvenTree]].

## Details

<details>
<summary>The receive panel</summary>

| Card | Meaning |
|---|---|
| **Add stock to an existing part** (green) | InvenTree already has a part with this manufacturer and MPN. The card names it, with its IPN. |
| **New part** (blue) | No InvenTree part has this manufacturer and MPN. Receiving creates it. |

Both show a **receive panel** and stay open until received. The panel lists what will be created and what will be reused: manufacturer, part, manufacturer part, DigiKey supplier part, and the DigiKey supplier company. It also has:

- a **category** picker for a new part: searchable, structural categories disabled. A remembered pick for the same DigiKey category is preselected and labelled **your earlier choice**. You can change it.
- a **variant** picker when DigiKey did not know the label's own part number, so you say which DigiKey variant (cut tape, reel, and so on) the bag is;
- the **quantity**, prefilled from the label. It must be a whole number above zero, in pieces;
- a per-card **location** override;
- for a new part, **Part parameters from DigiKey**: the InvenTree parameters that will be filled, with the value each gets. Below it, collapsed, **N DigiKey parameters not filled**, each with the reason and a picker to **Map to** a template or **Skip always**. See [[Parameters]].
- for a new part, a line with a small thumbnail saying DigiKey's product photo will be added to the part as its image (unless the **Add product photos to parts** setting is off).

**Receive** is disabled while anything is missing, and the reasons are listed under it.

</details>

<details>
<summary>Questions (yellow cards)</summary>

| Card | What to do |
|---|---|
| **DigiKey part number not found** | Type the MPN from the bag. DigiKey is then searched by MPN. |
| **Pick the DigiKey product on the bag** | Up to 5 DigiKey products have exactly this MPN. Pick the one on the bag. If the card says the list may be incomplete, rescan or type the MPN instead. |
| **Too many matches** | More than 5 products have this MPN. Type part of the manufacturer's name to narrow the list. |
| **Pick the manufacturer** | No InvenTree manufacturer has DigiKey's name exactly. Pick one (similar names are listed first, with a filter for long lists) or choose **New manufacturer**. |
| **Pick the InvenTree part** | Several InvenTree parts have this manufacturer and MPN. Pick the one to add stock to. |

Answers accumulate and are re-sent with the scan. Nothing is preselected.

</details>

<details>
<summary>Blocked (red cards)</summary>

Blocked cards never lead to receiving. Fix the cause, then rescan.

| Card | Meaning |
|---|---|
| **Garbled scan — rescan this label** | Characters were lost on the way in. Nothing was looked up. See [Garbled scans](FAQ-and-Troubleshooting#garbled-scans). |
| **Blocked: the label and DigiKey disagree** | The label's MPN differs from DigiKey's, or its DigiKey part number is not one of the product's variants. Both values are shown. |
| **Blocked: an InvenTree supplier part disagrees with DigiKey** | A DigiKey supplier part in InvenTree with this part number names another MPN or manufacturer, or has no manufacturer part. Fix that record in InvenTree. Both sides are shown. |
| **Blocked: the DigiKey supplier company is unclear** | Several suppliers look like DigiKey. Set **DigiKey supplier company** in the plugin settings. |
| **Nothing to look up** | The label has neither a DigiKey part number nor an MPN. |
| **Supplier not supported yet** | A label from a supplier BinGoblin does not look up. DigiKey, Mouser and LCSC labels never get it. |
| **DigiKey API credentials are not set** | See [[DigiKey API Setup]]. |
| DigiKey errors | Refused credentials, rate limit, no answer, server error, rejected request, unreadable answer. A timeout, server error or rate limit offers **Retry**. |

</details>

<details>
<summary>Cards and the session summary</summary>

- A card's one-line summary shows its status (Queued, Looking up, or the outcome) and the part with its quantity.
- Finished cards fold to that line, so a run of bags stays short. The newest scan and scans waiting for you stay open. Click any card to open or fold it.
- A one-line session summary counts received, waiting and blocked scans.

Every card shows:

- the DigiKey identity: verified or not, the part numbers, and links;
- lifecycle notices (for example, DigiKey lists the part as obsolete) and other notices;
- any earlier answer the server no longer accepted;
- the number of DigiKey requests left today;
- the decoded label: supplier part number, MPN, quantity, lot, date code, country, warnings, and the raw scan as typed. Control characters are shown as GS, RS and EOT; a backtick stays a backtick.

**Remembered choices.** A manufacturer applied from an earlier pick is labelled **matched by your earlier choice**, with a **Forget this choice** button. Forgetting it looks the scan up again.

</details>

<details>
<summary>Manual entry, and typing next to a scanner</summary>

If a label will not scan, choose the supplier and type the supplier part number. A DigiKey part number that does not end in `-ND` gets a warning. Mouser and LCSC part numbers are looked up like scanned ones.

Text boxes on the page (answers, quantity, picker searches) are for typing by hand. If a burst of keys at scanner speed lands in one of them, or a Ctrl chord or Alt code that only a scanner sends, it is moved to the scan input. The box keeps what you typed by hand.

After you click, tick or pick something on a card, the scan input gets the focus back so the next scan lands there, but the page stays where you are. Only **Receive** takes you back to the top, to the scan input (from 0.19.2).

</details>

<details>
<summary>Receiving: rechecks, permissions and retries</summary>

Nothing is written until you press **Receive**.

- A pressed card is frozen until the answer arrives. It cannot be sent twice.
- On success the card turns green and folds to one line, "Received N × MPN → location", with links to the stock item and the part (opened in a new tab). Its details say whether DigiKey's photo was added to a new part, and how many part parameters were filled. If it was not (for example, the download timed out), a notice says why; the part and stock are received anyway.
- The server checks everything again before writing. If the data changed since the card was shown (for example, someone else created the part meanwhile), the card shows the new identification and says so. Nothing is written.
- A missing category, location, variant or quantity, or a missing InvenTree permission, is explained on the card. Missing permissions are listed by name. See [[Permissions]].
- A network or HTTP error keeps the card so you can press **Receive** again. A retry of the same submission never writes a second stock item: if the first attempt did write, the retry is answered with that stock item.

What exactly is written: [[What Gets Created in InvenTree]].

</details>

<details>
<summary>A bag already received</summary>

If the bag was received before, the card leads with **This bag was already received**. Each earlier receipt shows its quantity, location, date and user, with **Open stock item to adjust or check out** (opened in a new tab). Do the adjustment there, in InvenTree.

If it really is another bag with identical label data, press **Receive again anyway**, a secondary button below.

How bags are recognised: [Duplicate bag detection](What-Gets-Created-in-InvenTree#duplicate-bag-detection).

Adjusting or checking out stock directly from a rescan on this page is planned. See [[Roadmap]].

</details>

## The remembered lists under Settings

![The Remembered categories tab: the InvenTree category picked for each DigiKey category, with Forget](images/tab-remembered-categories.png)

- **Settings > Remembered manufacturers** lists each remembered manufacturer pick, with **Forget**.
- **Settings > Remembered categories** lists the category picked for each DigiKey category, with **Forget**.
- **Settings > Parameter mapping** lists the template (or "skipped always") picked for each DigiKey parameter, with **Forget**.

After forgetting, you are asked again on the next scan. See [[How Matching Works]].
