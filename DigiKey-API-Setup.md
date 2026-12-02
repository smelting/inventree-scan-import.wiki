# DigiKey API Setup

The plugin looks every DigiKey scan up in DigiKey's **Product Information v4** API. For that it needs your own DigiKey API app. The app is free.

The plugin uses client credentials (two-legged OAuth). There is no DigiKey login, no callback URL and no user consent step.

## Create the app

1. Sign in at [developer.digikey.com](https://developer.digikey.com/).
2. Open **My Organizations** and create an organization if you have none.
3. Under **Production Apps**, create an app and subscribe it to **Product Information v4**. Use a Production app: sandbox apps return test data.
4. Copy the app's **Client ID** and **Client Secret**.

## Enter the credentials in InvenTree

Open **Admin Center > Plugins > BinGoblin** and set:

![BinGoblin's plugin settings: DigiKey client ID and secret, the DigiKey supplier company, Add product photos to parts and Keep empty category parameters](images/plugin-settings.png)

| Setting | Key | Value |
|---|---|---|
| DigiKey client ID | `DIGIKEY_CLIENT_ID` | the app's Client ID |
| DigiKey client secret | `DIGIKEY_CLIENT_SECRET` | the app's Client Secret |
| DigiKey supplier company | `DIGIKEY_SUPPLIER_COMPANY` | optional, see below |
| Add product photos to parts | `DOWNLOAD_PART_PHOTOS` | on by default; see [[What Gets Created in InvenTree]] |
| Keep empty category parameters | `KEEP_EMPTY_CATEGORY_PARAMETERS` | off by default; see [[Parameters]] |

- Both credentials are **protected settings**. InvenTree shows them as `***` and never sends them back to the browser.
- Whitespace around them is ignored.
- A change applies at the next scan. No restart is needed. The plugin keeps one DigiKey client per server process and reuses its access token.
- Until both are set, every scan answers: "DigiKey API credentials are not set — add them in Admin Center > Plugins > BinGoblin".
- Error messages never contain the credentials or tokens.
- **Add product photos to parts**: when a receive creates a part, DigiKey's product photo becomes its part image, and [[Check Mode]] offers it for existing parts. Photos are downloaded only over https from `mm.digikey.com`. Turn it off if you do not want part images.

## The DigiKey supplier company

The plugin needs to know which InvenTree supplier company is DigiKey, so it can find and create DigiKey supplier parts.

- If **DigiKey supplier company** is set, that company is used.
- If it is empty, the plugin uses the only supplier whose name contains "digikey", ignoring case and punctuation.
- If several suppliers match, scans are blocked with "the DigiKey supplier company is unclear". Set the setting to fix it.
- If none match, the first receive creates a supplier company named **DigiKey** (website `https://www.digikey.com`) and sets the setting to it.

## What the lookups use

- Locale: DigiKey US, English, USD.
- No account ID, so public pricing. The prices are saved as supplier price breaks; see [[Pricing]].
- Each request times out after 10 seconds.
- DigiKey's daily request limit and the remaining count are shown on every card.

## When DigiKey has trouble

DigiKey problems never cause a server error. Each one is its own card outcome with a readable message:

| Outcome | Meaning | What to do |
|---|---|---|
| DigiKey refused the credentials | Wrong client ID or secret, or the app is not subscribed to Product Information v4 | Check the app and the settings |
| DigiKey's request limit is reached | Rate limited; the message includes DigiKey's wait time when it sends one | Wait, then **Retry** |
| DigiKey did not answer | Network error or timeout | **Retry** |
| DigiKey server error | DigiKey answered with a 5xx error | **Retry** |
| DigiKey rejected the request | DigiKey answered with another 4xx error | Report it as an issue |
| DigiKey answered with something unreadable | Nothing could be verified | Retry later; report it if it persists |
