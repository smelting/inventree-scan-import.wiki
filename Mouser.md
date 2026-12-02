# Mouser

BinGoblin identifies, checks and receives Mouser bags from **version 0.12.0**. It reads the 2D DataMatrix on the bag label and looks the part up with Mouser's **Search API**, which needs a free API key from Mouser.

![A Mouser bag on the scan card: the receive plan with the Mouser part number 595-TCAN332DR as the supplier part, Mouser's parameters, the category picked for Mouser's category and the quantity](images/mouser-receive-plan.png)

## Get a Mouser Search API key

1. Sign in on [mouser.com](https://www.mouser.com) (create an account if you have none).
2. Open **My Account**, then **APIs** (Mouser's API hub, [mouser.com/api-hub](https://www.mouser.com/api-hub/)).
3. Under **Search API**, choose **Sign up** (or **Manage** if you already have one) and accept the terms.
4. Mouser emails you the Search API key, a long id like `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`. The Search API key is the one BinGoblin needs, not the Cart or Order API key.
5. In InvenTree, open **Admin Center > Plugins > BinGoblin** and paste it into **Mouser Search API key**. Save.

The key is a protected setting: InvenTree does not show it again once saved, and BinGoblin never prints it, logs it or sends it anywhere but Mouser.

Mouser allows 30 searches a minute and 1,000 a day per key. BinGoblin stays below both on its own (see [How BinGoblin asks Mouser](#how-bingoblin-asks-mouser)).

With a key set, Mouser is also searched for a typed manufacturer part number; see [[MPN Search]].

## What happens when you scan a Mouser bag

| Step | What BinGoblin does |
|---|---|
| 1. Decode | Reads the DataMatrix: 1P the MPN, Q the quantity, 1V the manufacturer, 11K Mouser's sales order, K and 14K your purchase order and its line, 4L the country, and sometimes 10D a date code and 1T a lot. See [[Supported Labels]]. |
| 2. Look up | Asks Mouser for exactly the label's MPN. Mouser's answer gives the Mouser part number, manufacturer, description, datasheet, category, attributes and photo. |
| 3. Verify | Only a part whose MPN equals the label's MPN, letter for letter, counts. Nothing similar is ever taken instead. |
| 4. Manufacturer | The label's 1V must be the same company as Mouser's manufacturer name (see below). |
| 5. Match | The Mouser supplier part with this Mouser part number first, then manufacturer + MPN, exactly as for DigiKey ([[How Matching Works]]). |
| 6. Receive | You pick the manufacturer and category when BinGoblin is not certain, then press **Receive**. |

Mouser cards use the same card as DigiKey ones; only the wording names Mouser.

When Mouser sells one MPN under several Mouser part numbers (different packaging, for example), the card lists them and you pick the one on the bag. When Mouser has no part with exactly this MPN, the card asks you to type the MPN printed on the bag.

## The label's manufacturer and Mouser's

Mouser labels often print a short manufacturer name in 1V ("TI") while Mouser's answer has the full name ("Texas Instruments"). BinGoblin never decides that two different names are one company by similarity. It accepts them as one only when both names lead to the same InvenTree manufacturer, by exact name or by a pick you made before.

The first time the names differ, the card asks you to confirm the one manufacturer Mouser names. There is no "new manufacturer" choice here: a label and Mouser naming two different companies is a reason to look at the bag, not to create one.

![The label says "TI", Mouser says "Texas Instruments": the card asks to confirm Texas Instruments, and explains that the confirmation is remembered for both names](images/mouser-confirm-manufacturer.png)

Confirming is remembered for both names, so the next bag with "TI" goes through without asking. You can forget the choice in the Settings tab, **Remembered manufacturers**, where it is listed under Mouser.

## What gets written

![The received Mouser bag: the part, manufacturer part, Mouser supplier part and the Mouser supplier company were created, and Mouser's photo was added](images/mouser-received-card.png)

- **Supplier company.** The **Mouser supplier company** setting names it. When it is empty, BinGoblin uses the only supplier whose name contains "mouser", or creates **Mouser** (`https://www.mouser.com`) on the first receive and sets the setting.
- **Supplier part.** SKU = the Mouser part number (like `595-TCAN332DR`), with a link to the Mouser product page and Mouser's packaging.
- **Part, manufacturer and manufacturer part**, from Mouser, as for DigiKey ([[What Gets Created in InvenTree]]).
- **Parameters.** Mouser's product attributes fill the templates of the same name; the case code ("Case Code - in", like 0402) fills the starter template **Package / Case**. Map the others on the card; the pick is remembered for Mouser. A template of the category that Mouser leaves empty is filled from DigiKey when it can be (labelled "from DigiKey"), or asked on the card, as for LCSC ([[Parameters]]).
- **Category.** The pick is remembered for Mouser's category name, so the next bag from that Mouser category is placed the same way ([[Starter Categories]] suggests categories for Mouser names too).
- **Photo.** Mouser's product photo (host `www.mouser.com`) becomes the new part's image, when **Add product photos to parts** is on.
- **Stock item.** Quantity = the label's Q; the lot (1T), when the label has one, is the batch. The sales order (11K), your purchase order (K) and its line (14K), the date code, the country and the raw scan are kept in the stock item's metadata, and the tracking note names the Mouser part number and order line.

Mouser sends no ids for manufacturers, categories or attributes, so BinGoblin remembers them by their exact names. Remembered choices for Mouser are kept apart from DigiKey's and LCSC's.

## The same bag twice

One Mouser bag holds one line of one Mouser sales order. So a bag is the same bag when its **sales order (11K)**, **order line (14K)** and **MPN (1P)** are the same. A reprinted label of the same bag is therefore recognised, while a second line of the same part in one order is a different bag.

Scanning a bag that was already received shows the earlier receipt on the card, as for DigiKey. Press **Receive again anyway** if it really is another bag.

![A Mouser bag scanned again: the card says this bag was already received and lists the earlier receipt](images/mouser-already-received.png)

A Mouser part number typed by hand has no sales order or line, so BinGoblin cannot tell whether it was received before.

## When Mouser does not answer

| Card | Meaning | Retry |
|---|---|---|
| **Mouser lookups are switched off** | The **Look up Mouser parts** setting is off. | No |
| **The Mouser Search API key is not set** | Add the key in the plugin settings (see above). | No |
| **Mouser refused the API key** | The key is wrong, or it is not a Search API key. | No |
| **Mouser's request limit is reached** | 30 lookups in a minute or 1,000 in a day, or Mouser reported its limit. | Yes, later |
| **Mouser did not answer** | Network error or timeout (15 s). | Yes |
| **Mouser server error** | Mouser's server failed. | Yes |
| **Mouser rejected the search** | Mouser reported another error. | No |
| **Mouser answered with something unreadable** | BinGoblin cannot verify the answer. | No |
| **Mouser has no part with this MPN** | Type the MPN printed on the bag; it is searched exactly. | - |

Every one of them blocks the card. Nothing is written.

When the label and Mouser disagree (a label's Mouser part number belongs to another MPN), the card waits for your choice, exactly as for DigiKey (see "Blocked: the label and DigiKey disagree" in [[FAQ and Troubleshooting]]).

## Check mode

[[Check Mode]] works for Mouser bags: a stock check finds the stock item this bag was received into; a part check compares the part with Mouser's attributes and photo.

## Settings

![The plugin settings, with the three Mouser settings](images/plugin-settings.png)

| Setting | Default | What it does |
|---|---|---|
| **Look up Mouser parts** (`MOUSER_LOOKUPS`) | On | Off: Mouser bags are decoded but never looked up. |
| **Mouser Search API key** (`MOUSER_SEARCH_API_KEY`) | Empty | Your Mouser Search API key. Protected: not shown once saved. |
| **Mouser supplier company** (`MOUSER_SUPPLIER_COMPANY`) | Empty | The InvenTree supplier company that is Mouser. |

## How BinGoblin asks Mouser

- `POST https://api.mouser.com/api/v1/search/partnumber` with the MPN and the search option **Exact**. The key goes in the request's query string and nowhere else.
- The request names BinGoblin (`User-Agent: BinGoblin/<version> (InvenTree plugin)`) and nothing about you or your InvenTree.
- At most 30 lookups a minute and 1,000 a day per server process. Each answer is kept for an hour, so stepping through one bag's questions or rescanning it asks Mouser once. Failures are not kept.
