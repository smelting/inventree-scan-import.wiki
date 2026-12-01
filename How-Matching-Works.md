# How Matching Works

Every scan goes through the same pipeline: **decode**, **look up at DigiKey**, **match to InvenTree**. It runs again in full on every request, including the final **Receive**. The server never trusts product data sent by the browser.

## Identity rules

- The **manufacturer plus the MPN** identifies a component. The supplier part number comes second.
- Values are compared **exactly**. There is no fuzzy merging.
- **Uncertain fields are left blank** with a warning, never guessed.
- A **similar name** is only a suggestion. It orders a list; it never selects a record.
- When the plugin is **not certain, the user decides** on the card.

## 1. Decode

The label is decoded on the server (see [[Supported Labels]]). A garbled scan stops here: it is never looked up.

## 2. Look up at DigiKey

1. The label's DigiKey part number is looked up in DigiKey's Product Information v4 API.
2. If DigiKey no longer knows that number (for example an old number that DigiKey has since renamed), DigiKey is searched by the label's MPN instead.
3. If the label has no MPN, or the search finds no exact match, the card asks you to type the MPN from the bag.
4. If an MPN search finds:
   - one exact match: it is used;
   - up to 5 exact matches: they are shown and you pick one;
   - more than 5: "too many matches" until you narrow it by manufacturer name.

   Nothing is picked automatically.
5. The label is checked against DigiKey's answer. If the label's MPN differs from DigiKey's, or the label's DigiKey part number is not one of the product's variants, the scan is **blocked** and both values are shown. A typed MPN must also match the label's MPN, when the label has one.

Only a verified identity goes on to matching.

## 3. Match the manufacturer

1. **Exact name match.** An InvenTree manufacturer whose name equals DigiKey's (trimmed, case-sensitive) is used.
2. **Remembered choice.** Otherwise, if you picked a manufacturer for this DigiKey manufacturer before, that pick is used and the card says **matched by your earlier choice**.
3. **Ask.** Otherwise the card lists the existing manufacturers, similar names first, plus **New manufacturer**.

If several InvenTree companies have exactly DigiKey's name, you pick one of them every time. **New manufacturer** is not offered then, and nothing is remembered.

### How "similar" is scored

Names are case-folded, punctuation is removed, and legal-form words (Inc, Ltd, GmbH, Co and so on) are dropped. The score is the larger of a character-sequence ratio and the share of shared words. Scores of 0.6 and above are flagged as similar. The score only orders the list.

### Remembered manufacturers

- A pick is remembered under **DigiKey's manufacturer ID**, not its name, together with the DigiKey name as seen, who picked it and when.
- It is stored once the scan reaches a receivable result or the part question. It is not stored when the scan ends in a conflict.
- Choosing **New manufacturer** remembers the new company when the receive creates it.
- An exact name match always wins over a remembered choice.
- While a choice is remembered, a different pick is rejected. Forget it first to change it.
- If the remembered company was deleted, or is no longer a manufacturer, the choice is dropped at the next scan, a notice says so, and you are asked again.
- The list is under **Settings > Remembered manufacturers**, where each entry can be forgotten.

## 4. Match the part

- One InvenTree part with this manufacturer and MPN: **Add stock** to it.
- Several: you pick which one.
- None: **New part**.

Parts with the same MPN under *other* manufacturers are shown for information, but never matched.

## 5. Check the DigiKey supplier parts

InvenTree's DigiKey supplier parts whose SKU is the label's DigiKey part number, or any of the product's DigiKey part numbers, are checked. If one names another MPN or manufacturer, or has no manufacturer part, the scan is **blocked**. Manufacturer and MPN outrank the supplier part number.

If there is no DigiKey supplier company in InvenTree yet, this check is skipped and a notice says so.

## 6. Choose the supplier part to receive against

The first rule that applies:

1. An InvenTree DigiKey supplier part whose SKU is exactly the label's DigiKey part number is reused. This includes an old number DigiKey no longer knows.
2. If DigiKey confirmed the label's number as one of the product's variants, that SKU is used: reused if a supplier part has it, otherwise created with the variant's packaging name.
3. Otherwise you pick which DigiKey variant the bag is.

A reusable supplier part must belong to the part the stock goes to. If it belongs to another part, the receive is blocked rather than silently changing the part.

## 7. Choose the category (new parts)

You pick the InvenTree category for a new part. Structural categories cannot be picked.

- The pick is remembered under **DigiKey's category ID** (the deepest category DigiKey reports) when the receive succeeds.
- Next time a part from that DigiKey category is new, the pick is preselected and labelled **your earlier choice**. You can change it, and the new pick replaces the old one.
- A remembered category that was deleted or became structural is dropped, and you are asked again.
- The list is under **Settings > Remembered categories**.

## Where remembered choices are stored

Both lists live in the plugin's own configuration row in InvenTree (plugin metadata). They survive restarts and plugin reloads. They are removed with the plugin's configuration. InvenTree's admin pages hide plugin metadata, so those two settings tabs are the way to see them.
