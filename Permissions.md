# Permissions

## Who can use the plugin

- **Installing and configuring** the plugin (activating it, entering the DigiKey credentials, setting the DigiKey supplier company) is done in the Admin Center, by an InvenTree administrator.
- **Scanning, looking up and matching** need only a signed-in InvenTree user. Identification never writes anything.
- **Receiving** needs the InvenTree roles below.

## Roles needed to receive

The server checks these before writing. If any are missing, nothing is written and the card lists the missing permissions by name.

| Permission | Needed when | Allows |
|---|---|---|
| `stock.add` | Always | Adding the stock item |
| `part.add` | A part, manufacturer part or supplier part is created | Adding part records |
| `part.change` | Filling a new part's parameters | Writing part parameters. Missing it skips the parameters but does not stop the receive. InvenTree grants it with `part.add`. |
| `purchase_order.add` | A company is created: a new manufacturer, or the DigiKey supplier company | Adding companies |
| `purchase_order.add` and `purchase_order.delete` | Saving the supplier's price breaks on the supplier part ([[Pricing]]) | InvenTree's own rule for supplier price breaks. Missing either skips the prices but does not stop the receive or check. |

InvenTree has no separate company role. Any user with `purchase_order.add`, `sales_order.add` or `return_order.add` may add companies; any one of them is enough. The card reports the missing one as `purchase_order.add`.

Superusers have every permission.

A typical setup: give the people who receive parts `stock.add` and `part.add`, and `purchase_order.add` if they may create new manufacturers.

## Roles needed to check

| Permission | Needed for |
|---|---|
| `stock.change` | **Stock check**: recording a count |
| `part.change` | **Part check**: writing parameters and the photo |
| `part.view` | **Fill from supplier** on the part page ([[Part Page]]): seeing the panel and previewing; Apply needs `part.change` |

Without it, the card still shows the plan, lists the missing permission and refuses Apply. See [[Check Mode]].

## Roles needed for pricing

**Refresh now** on Settings › Pricing needs a **staff** account. Anyone signed in can see the tab. The scheduled refresh runs as InvenTree's background worker.

## Roles needed for starter categories

Creating the [[Starter Categories]] tree needs a superuser, or **both** a **staff** account (InvenTree lets only staff create parameter templates) and the **`part_category.add`** role (categories and category parameters). Anyone signed in can see the tab and what a Create would do.

## Remembered choices

Any signed-in user can see the **Remembered manufacturers**, **Remembered categories** and **Parameter mapping** tabs under **Settings**, and can forget an entry there. The plugin does not restrict this to a role.

## Pickers

The category and location pickers list every part category and stock location in InvenTree, for any signed-in user. The parameter template picker lists every enabled template for parts.

## Credentials

The DigiKey client ID and secret are protected plugin settings. InvenTree shows them as `***` and never sends them to the browser. Error messages never contain them.
