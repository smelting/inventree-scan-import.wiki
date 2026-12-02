# Part Page

No bag at hand? From **version 0.17.0** you can fill a part straight from InvenTree's own part page. Open the part and pick **Fill from supplier** under *Plugin Provided* in the panel list. It is the same [[Check Mode]] part check a scanned bag gets, without the bag.

## At a glance

| Step | What you do | What BinGoblin does |
|---|---|---|
| 1. Pick | Nothing, usually | Preselects the part's own supplier part to fill from, and says why |
| 2. Preview | Press **Preview** | Identifies the product exactly as a scan would and shows the matched product and the ticks |
| 3. Tick | Tick or untick rows | Empty values are ticked, differing values unticked, the photo offered when the part has none |
| 4. Apply | Press **Apply ticked changes** | Writes only what is ticked and records it in the part's metadata |

Nothing is written before Apply.

## 1. Pick what to fill from

![The Fill from supplier panel on a part page, with the source list open: the part's DigiKey supplier part (default), its Mouser supplier part and its manufacturer part number](images/part-page-fill-sources.png)

The list holds the part's own records only:

- its **DigiKey**, **Mouser** and **LCSC** supplier parts, looked up by their part number as if a bag's label named it;
- its **manufacturer parts**, searched by MPN at DigiKey and Mouser ([[MPN Search]]), with the manufacturer fixed to the one the manufacturer part already has in InvenTree.

The default is chosen in this order, and only when there is exactly one of that kind:

| Order | Default | When |
|---|---|---|
| 1 | The DigiKey supplier part | The part has one |
| 2 | The Mouser supplier part | No DigiKey supplier part, one Mouser |
| 3 | The LCSC supplier part | No DigiKey or Mouser, one LCSC |
| 4 | The manufacturer part number and manufacturer | No supplier part, one manufacturer part |

Two DigiKey supplier parts (cut tape and reel, say), or two manufacturer parts, leave the list empty and say why: **you pick**. BinGoblin never chooses between them. The line under the list always says why the shown source is the default, or that you picked it.

## 2. Preview: the matched product

![The preview: the matched KEMET capacitor and why, then the part check with a differing tolerance unticked, missing values ticked, a category parameter to fill or leave empty and the photo](images/part-page-fill-preview.png)

The blue box names the product the supplier answered with (manufacturer and MPN, linked to the supplier's page, with the supplier's part number) and why it is this part:

- *DigiKey part number ... is KEMET C0805C152K5RACTU*: what the supplier says the part number is.
- *The supplier part number names this part in InvenTree*, or *The manufacturer part number and manufacturer are this part's manufacturer part*: how it was tied to the part on the page.

Below it is the same check a part check card shows ([[Check Mode]]):

| Row | Ticked? |
|---|---|
| **Missing** in InvenTree | Yes |
| **Reformat**: the same value, other text | Yes |
| **Different** value | No, but you may tick it |
| A category parameter no supplier filled | Type it, or tick *Leave the rest empty* |
| The supplier's photo, when the part has no image | Yes |
| Replacing an existing image | No |

A template pick previews again at once and keeps your ticks. For an MPN, picking another supplier to take the data from previews again too.

### When nothing is offered

The panel shows an orange box, writes nothing and offers no Apply when:

| Box | Why |
|---|---|
| Pick what to fill from | Several of a kind; pick one |
| Not identified for certain | The supplier's answer leaves a question (several products, a manufacturer to pick, the supplier's MPN differs from InvenTree's) |
| That is another part | The product is another InvenTree part, or not this part's manufacturer part |
| No supplier lists this part | No supplier lists the MPN under the part's manufacturer |
| DigiKey is saved for scanning today | Fewer DigiKey requests are left today than the reserve kept for scanning; pick the Mouser or LCSC supplier part, or try tomorrow |

## 3. Apply

![After Apply: the changed parameters, the category parameter left empty, the photo added, and a button to show the changes on the page](images/part-page-fill-applied.png)

**Apply ticked changes** writes only the ticked rows, each only while its value is still what you saw, and lists what changed. Press **Show the changes on this page** to reload the part page. A retried Apply never writes twice.

What was applied is recorded in the part's metadata (`bingoblin_part_checks`) like a part check from a scan, with `filled_on_part_page: true` and the source it was filled from.

## Who can use it

| Permission | Allows |
|---|---|
| `part.view` | Seeing the panel and pressing Preview |
| `part.change` | Apply |

The panel is shown on purchaseable parts and on any part that has a supplier or manufacturer part.

API: [docs/api/part-fill.md](https://github.com/smelting/inventree-bingoblin/blob/main/docs/api/part-fill.md).
