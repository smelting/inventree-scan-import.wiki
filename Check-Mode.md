# Check Mode

*Version 0.5.0 and later.*

Check mode uses the scan page for bags you already have in InvenTree. Switch the toggle at the top of the **Scan** tab, then scan.

No bag at hand? The part check also runs from InvenTree's own part page: [[Part Page]] (0.17.0).

![The scan page with the Receive, Stock check and Part check toggle](images/scan-page-receive-mode.png)

| Mode | A scan... | Writes when you press | Needs |
|---|---|---|---|
| **Receive** (default) | receives the bag ([[Scanning and Receiving]]) | **Receive**: the stock item and any missing records | see [[Permissions]] |
| **Stock check** | finds the bag's stock item so you can record what you counted | **Record count**: the counted quantity, through InvenTree's own stock count | `stock.change` |
| **Part check** | compares the bag's part with DigiKey: parameters and photo | **Apply ticked changes**: only the rows you ticked | `part.change` |

Each card keeps the mode it was scanned in, shown as a badge, so switching the toggle never changes a card already on the page. The browser remembers the mode.

## Stock check

![A stock check card: the stock item this bag was received into is chosen, with the counted quantity typed in](images/stock-check-count.png)

1. Switch to **Stock check** and scan the bag.
2. The stock item BinGoblin received **this bag** into is chosen for you.
3. Type the quantity you counted. The field starts empty on purpose: the label says what the bag held when it shipped, not what is left. **Use label quantity** fills it in one click when the bag is still full.
4. Press **Record count**.

The card shows before and after:

![A counted card: was 4000, now 3650](images/stock-check-counted.png)

InvenTree's stock history gets a **Stock counted** entry that says BinGoblin counted it:

![InvenTree's history panel for the stock item, with a Stock counted entry](images/stock-check-inventree-history.png)

<details>
<summary>Stock check rules</summary>

- If BinGoblin did not receive this bag, or received it twice, every stock item of the part is listed (quantity, location, batch) and you pick the one you counted. Serialized stock is not listed.
- The count is recorded with InvenTree's own stock count, so the history gets a **Stock counted** entry even when the count did not change. Its note says BinGoblin counted it, for whom, and the quantity before.
- A count of 0 is refused for a stock item that InvenTree deletes when it runs out; remove it in InvenTree instead.
- A bag that BinGoblin received into a stock item of another part blocks the check.

</details>

## Part check

Use it to fix parts received before 0.4.1, whose values had doubled units ("33 Ohms ohm"), and to fill missing parameters and photos.

![A part check card: Capacitance to reformat, Tolerance different, Voltage Rating missing, three already the same, and DigiKey's photo offered](images/part-check-preview.png)

1. Switch to **Part check** and scan the bag.
2. Each DigiKey parameter that fills one of your templates is listed with the part's current value next to DigiKey's.
3. Tick what you want written and press **Apply ticked changes**.

Below the parameters, **Parameters of <category>** lists the templates of the part's category that still have no value, as on a receive ([[Parameters]]): fill them in, or tick **Leave the rest empty**. **Apply** waits until you do one of the two. In the screenshot, ESR is left empty.

| Row | Meaning | Ticked at first |
|---|---|---|
| **missing** | The part has no value; DigiKey has one. | Yes |
| **reformat** | Same value written another way, for example "33 Ohms" where BinGoblin now stores "33" (shown "33 ohm"). Only the text changes. | Yes |
| **different** | Another value. Tick it only if DigiKey is right. | No |
| **already the same** | Folded; nothing to do. | - |
| **not offered** | No template matches, or DigiKey's value cannot be stored for certain. Map a template on the card as for Receive ([[Parameters]]). | - |

The result lists every parameter changed, with its old and new value:

![A checked card: Capacitance reformatted, Voltage Rating filled, ESR left empty, photo added](images/part-check-applied.png)

<details>
<summary>Photo rules</summary>

- A part with no image is offered DigiKey's photo, ticked. A part with an image shows it and offers replacing it, unticked.
- The photo is downloaded with the same safety rules as on a receive: https from DigiKey's photo host only, size and time limits, re-encoded.
- It is fetched after the parameters are saved. A photo problem is a notice and never undoes them.
- Replacing leaves the old file in InvenTree's media folder.
- Turning off the **Add product photos to parts** setting also turns off the photo offer.

</details>

<details>
<summary>How a ticked change is written</summary>

- A ticked row is written only if the part still has the value you saw. If someone changed it meanwhile, the result lists it as not changed.
- Each parameter is saved on its own, so a value InvenTree refuses skips only that one.
- Reformat is ticked because the value does not change, only its spelling. Untick it to keep the old text.

</details>

## A bag whose part is not in InvenTree

There is nothing to check, so the card offers to receive it instead:

![A part check card for a part InvenTree does not have, with Switch this card to Receive](images/part-check-part-not-found.png)

<details>
<summary>Which part a bag is</summary>

The same rules as receiving ([[How Matching Works]]):

1. The DigiKey supplier part with the label's DigiKey part number names the part.
2. Otherwise the MPN and the manufacturer do. If the manufacturer or the part is unclear, the card asks, exactly as for Receive.

When the part is not certain, the card says why and offers nothing to apply. If you pick another part than the one the label's supplier part names, the check is blocked: the label and InvenTree disagree, and BinGoblin does not guess which is right.

</details>

<details>
<summary>Lookups, retries and what check mode never does</summary>

Each scan makes one DigiKey lookup, and each Apply one more, with the same caching and rate limits as Receive. The stock location bar is hidden in check mode, because a check never moves stock.

A check whose answer was lost is retried with the same id, and the server answers with what it already wrote instead of counting or writing twice.

Check mode never:

- creates a part, company, supplier part or stock item;
- moves stock or changes a stock item's other fields;
- overwrites a different value you did not tick;
- guesses which part or stock item a bag is.

The API is documented in [docs/api/check.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/check.md). The same plan and apply code backs the "Fill from supplier" panel on the part page ([[Part Page]]) and is meant to back a later bulk check.

</details>
