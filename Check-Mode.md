# Check Mode

Check mode uses the scan page for bags you already have in InvenTree. A toggle at the top of the **Receive** tab picks what a scan does:

| Mode | A scan... | Writes on Apply | Needs |
|---|---|---|---|
| **Receive** (default) | receives the bag, as before | the stock item and any missing records | see [[Permissions]] |
| **Stock check** | finds the bag's stock item so you can record what you counted | the counted quantity, through InvenTree's own stock count | `stock.change` |
| **Part check** | compares the bag's part with DigiKey: parameters and photo | only the rows you ticked | `part.change` |

The browser remembers the mode. Each card keeps the mode it was scanned in, with a badge, so switching the toggle never changes a card already on the page. The stock location bar is shown only in Receive mode, because a check never moves stock.

Nothing is written until you press **Record count** or **Apply ticked changes**. Each scan makes one DigiKey lookup, and each Apply one more, with the same caching and rate limits as Receive.

## Which part a bag is

The same rules as receiving ([[How Matching Works]]):

1. The DigiKey supplier part with the label's DigiKey part number names the part.
2. Otherwise the MPN and the manufacturer do. If the manufacturer or the part is unclear, the card asks, exactly as for Receive.

When the part is not certain, the card says why and offers nothing to apply. A bag whose part does not exist yet says so and offers **Switch this card to Receive**. If you pick another part than the one the label's supplier part names, the check is blocked: the label and InvenTree disagree, and BinGoblin does not guess which is right.

## Stock check

1. Switch to **Stock check** and scan the bag.
2. The stock item BinGoblin received **this bag** into is chosen. If BinGoblin did not receive it, or received it twice, every stock item of the part is listed (quantity, location, batch) and you pick the one you counted. Serialized stock is not listed.
3. Type the counted quantity. The field starts empty on purpose: the label says what the bag held when it shipped, not what is left. **Use label quantity (N)** fills it in one click when the bag is still full.
4. Press **Record count**.

BinGoblin records the count with InvenTree's own stock count, so the stock item's history gets a **Stock counted** entry (also when the count did not change) whose note says BinGoblin counted it, for whom, and the quantity before. The card shows before and after.

A count of 0 is refused for a stock item that InvenTree deletes when it runs out; remove it in InvenTree instead. A bag that BinGoblin received into a stock item of another part blocks the check.

## Part check

Part check is for fixing parts received before 0.4.1, whose parameter values had doubled units ("33 Ohms ohm"), and for filling parameters and photos that are missing.

1. Switch to **Part check** and scan the bag.
2. The card lists every DigiKey parameter that fills one of your templates, with the part's current value next to DigiKey's.
3. Tick what you want written, then press **Apply ticked changes**.

| Row | Meaning | Ticked at first |
|---|---|---|
| **missing** | The part has no value for this template; DigiKey has one. | Yes |
| **reformat** | Same value written another way, for example "33 Ohms" where BinGoblin now stores "33" (shown "33 ohm"). Writing changes only the text. | Yes |
| **different** | Another value. Tick it only if DigiKey is right. | No |
| **same** | Already DigiKey's value. Listed folded; nothing to do. | - |
| no value, no template | DigiKey's value cannot be stored for certain, or no template matches. Map a template on the card as for Receive. | - |

Reformat is ticked because the value does not change, only its spelling; untick it to keep the old text.

**Photo.** A part with no image is offered DigiKey's photo, ticked. A part with an image shows it and offers replacing it, unticked. The photo is downloaded with the same safety rules as on a receive (https from DigiKey's photo host only, size and time limits, re-encoded), after the parameters are saved; a photo problem is a notice and never undoes them. Replacing leaves the old file in InvenTree's media folder. Turning off **Add product photos to parts** also turns off the photo offer.

A ticked row is written only if the part still has the value you saw; if someone changed it meanwhile, the result lists it as not changed. Each parameter is saved on its own, so a value InvenTree refuses skips only that one. The result lists every parameter changed, with its old and new value.

## Retries

As for Receive: a check whose answer was lost is retried with the same id, and the server answers with what it already wrote instead of counting or writing twice.

## What check mode never does

- create a part, company, supplier part or stock item;
- move stock or change a stock item's other fields;
- overwrite a different value you did not tick;
- guess which part or stock item a bag is.

The API is documented in [docs/api/check.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/check.md). The same plan and apply code is meant to back a later part-page button and a bulk check.
