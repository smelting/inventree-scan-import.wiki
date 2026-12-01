# FAQ and Troubleshooting

## Garbled scans

![A red Garbled scan card: the quantity could not be located because the tail of the scan is missing](images/garbled-scan-card.png)

Characters were dropped or changed between the scanner and the browser. Rescan the label. If it keeps happening:

- Connect the scanner with its **USB cable**, not the 2.4 GHz dongle or Bluetooth.
- Set the scanner to its **fastest keyboard speed**.
- Make sure the scanner never types **Alt codes**. On Windows an Alt+Numpad code can leave Shift or Alt stuck.
- Check that the scanner's **keyboard layout** matches the computer's.
- On a NETUM C750, run **Check my scanner** under **Settings > Scanner setup**.

<details>
<summary>How a garbled scan is recognised</summary>

Keyboard-wedge scanners sometimes lose characters on the way in. Typical damage:

- a shifted header (`{)>` instead of `[)>`), which is repaired automatically;
- dropped, repeated or reordered characters;
- a truncated tail.

The plugin checks each field against its character rules. A scan that breaks them is shown as a red **Garbled scan — rescan this label** card. Its fields appear only struck through, under an "unreliable, not used" disclosure, and it is never looked up or received. Rescan the label.

</details>

## Scanning

**Labels arrive slowly, in chunks.**
The keyboard speed is too slow. On a C750, run step 1 of the setup again. Never scan `%KB#SP?`: despite the manual, it sets the slowest speed.

**Every scan has a "separators lost" warning.**
The scanner drops the GS separators. Fields are recovered from the label structure, but some, such as the sales order, may stay blank. Set the scanner to type GS as a backtick. See [[Scanner Setup]].

**A scan starts with `{)>` instead of `[)>`.**
Shift was held while the scanner typed the header. The plugin repairs this automatically.

**Browser shortcuts fire while scanning.**
The scanner is typing Alt codes or Ctrl chords and a key got stuck. Switch the scanner to backtick separators with no control characters.

**I scanned into a text box by mistake.**
A scanner-speed burst in an answer, quantity or search box is moved to the scan input. What you typed by hand stays.

**Can I scan Mouser or LCSC bags?**
Yes. LCSC bags need nothing to set up ([[LCSC]]). Mouser bags need a free Mouser Search API key ([[Mouser]]).

## Lookup

**"DigiKey API credentials are not set".**
Enter the client ID and secret in **Admin Center > Plugins > BinGoblin**. See [[DigiKey API Setup]].

**"DigiKey refused the credentials".**
Check that the app is a **Production** app subscribed to **Product Information v4**, and that the ID and secret were copied whole.

**"DigiKey part number not found".**
DigiKey no longer knows the number on the label and no exact MPN match was found. Type the MPN from the bag.

**"Blocked: the label and DigiKey disagree".**
The label's MPN or DigiKey part number does not match DigiKey's data. The plugin will not guess which is right, so the card lists each difference and you choose per row.

![A blocked card: the label's DigiKey part number 296-15799-1-ND is Cut Tape, DigiKey lists only 296-15799-2-ND Tape & Reel; two radio choices and a disabled Use these choices button](images/label-digikey-conflict-blocked.png)

- **Other packaging**: the numbers differ only in the packaging code (Cut Tape `-1-ND`, Tape & Reel `-2-ND`, Digi-Reel `-6-ND`) and the MPN is the same. Usually the label's number is right: it is what was bought.
- **MPN differs**: these may be different components. Read the MPN printed on the bag, pick or type it, and tick "I checked the bag".
- Press **Use these choices**. The card continues as usual and shows your choices, which are recorded on the stock item. **Choose again** reopens them.
- **Enter this part manually instead** fills the manual entry with the label's DigiKey part number and keeps its quantity.

![The same card after choosing the label's number: a new part with DigiKey supplier part 296-15799-1-ND Cut Tape and a summary of the choices](images/label-digikey-conflict-resolved.png)

**"Blocked: an InvenTree supplier part disagrees with DigiKey".**
A DigiKey supplier part in your InvenTree has this part number but a different MPN or manufacturer, or no manufacturer part. Correct that supplier part in InvenTree, then rescan.

**"Blocked: the DigiKey supplier company is unclear".**
Several of your suppliers are named like DigiKey. Set **DigiKey supplier company** in the plugin settings.

**How many DigiKey requests does a scan use?**
At least one per lookup, more when the plugin has to search by MPN. Pressing **Receive** looks the part up again. Each card shows the requests left today.

## Receiving

**The Receive button is disabled.**
The reasons are listed under it. Usually no stock location or category is chosen yet.

**"You lack InvenTree permissions".**
The card lists the missing permissions. See [[Permissions]].

**"The data changed since this card was shown".**
Someone, or another card, changed the matching data (for example, created the part). The card now shows the new result. Check it and press **Receive** again.

**"This bag was already received".**
The bag matches an earlier receipt. Open the linked stock item to adjust or check out stock. Use **Receive again anyway** only if it really is a different bag. See [What Gets Created in InvenTree](What-Gets-Created-in-InvenTree#duplicate-bag-detection).

**"InvenTree refused to save it".**
InvenTree's validation, or another plugin's, rejected a record. Nothing was written. The message names the error.

**Can I undo a receive?**
Not from the plugin. Delete or adjust the created records in InvenTree. The stock item's metadata lists which records that receive created.

**Why does every bag become its own stock item?**
So that each bag's lot and date code stay traceable. InvenTree can merge stock items later. See [[Design Decisions]].

**Where are the date code and country of origin?**
In the stock item's metadata, under `bingoblin`, and in its stock history note. See [[What Gets Created in InvenTree]].

## Check mode

**"This bag cannot be checked": InvenTree has no part for it yet.**
Press **Switch this card to Receive** to receive it instead. See [[Check Mode]].

**The stock check lists several stock items.**
BinGoblin did not receive this bag, or received it twice. Pick the stock item you counted.

**A count of 0 is refused.**
InvenTree deletes that stock item when it runs out. Remove it in InvenTree instead.

## Install

**The page says "Failed to load module … ReceivePage.js".**
Run `invoke static`. See [[Installation]].

**There is no BinGoblin item in the navigation bar.**
Enable URL integration and interface integration in **Admin Center > Plugin settings**, and activate the plugin.
