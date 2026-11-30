# Scan & Import for InvenTree

Scan & Import is an InvenTree plugin. You scan the bags from your component orders with a USB barcode scanner, and it receives them into InvenTree stock. There is no purchase order and no typing.

It is for people who build many boards and order many loose components. Today it reads DigiKey labels. Mouser and LCSC are planned.

## The working principle

- **Identity first.** Getting the component right matters more than anything else.
- **The MPN is canonical.** The manufacturer part number, together with the manufacturer, identifies a part. Supplier part numbers come second.
- **Nothing is guessed.** Values are compared exactly. A similar name is a suggestion, never a match.
- **You decide when the plugin is not sure.** It asks on the scan card, and it never writes anything until you press **Receive**.

## Status

| Supplier | Decode labels | Look up and match | Receive |
|---|---|---|---|
| DigiKey | Yes | Yes | Yes |
| Mouser | Planned | Planned | Planned |
| LCSC | Planned | Planned | Planned |

Version 0.3.0 completes milestone 3 (receiving). See [[Roadmap]].

## Start here

1. [[Installation]]
2. [[DigiKey API Setup]]
3. [[Scanner Setup]]
4. [[Scanning and Receiving]]

## Reference

- [[How Matching Works]]: how a scan is tied to a manufacturer, part and supplier part.
- [[What Gets Created in InvenTree]]: every record and field the plugin writes.
- [[Permissions]]: which InvenTree roles a user needs.
- [[Supported Labels]]: the label formats and fields the plugin reads.
- [[FAQ and Troubleshooting]]
- [[Design Decisions]]: the rules the plugin follows, and why.
- [[Development]]: running the tests and the dev server.
