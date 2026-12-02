# Reship

**Turn a returned-to-sender package into a free replacement order in one click.**

> **Status:** Reship is in private testing and is not yet listed in the Shopify App Store. Questions or interest: team@justcuzrobotics.com.

## The problem

When a package is delivered to the wrong address and comes back to you, re-sending it in Shopify is a manual chore: duplicate the order, fix the address, discount it 100%, then fight with shipping because Shopify won't let you discount a shipping rate, so you set a free one and pick another later. Reship does all of that from the order page.

## What it does

Open any order, choose **More actions → Reship order**, and Reship:

1. Pre-fills the original shipping address so you can correct it.
2. Lets you choose which items and quantities to send again.
3. Creates a new **$0.00 order** with the items discounted 100%, shipping at $0.00 under the original shipping method's name, and no tax.
4. Links the new order to the customer and tags both orders so you can find and audit every reship.
5. Optionally puts the returned units back into stock (see below).

Then you buy a label and fulfill the new order exactly as you normally would.

## Features

- **Address correction:** edit name, company, address, city, state, ZIP, country and phone before sending.
- **Partial reships:** set any item to 0 to leave it out, or lower its quantity.
- **Clean $0 order:** 100% discount on items, $0.00 shipping, tax exempt, same currency as the original.
- **Original shipping method kept:** the shipping line keeps the original method's name so your label and fulfillment flow still make sense.
- **Customer kept:** the new order uses the original order's email, so it attaches to the same customer.
- **Tags and note:** the new order is tagged `reship` and `reship-of-<number>` with a note linking the original. The original order is tagged `reshipped` and `reshipped-as-<number>`.
- **Duplicate warning:** opening Reship on an order that was already reshipped shows which order(s) it became.
- **Optional stock add-back:** one checkbox keeps your inventory accurate (explained below).
- **Nothing stored:** Reship has no server or database. It works inside your Shopify admin and keeps no customer data.

## Inventory: stock drops once, not twice

A reship order reserves inventory like any other order. But the original shipment already reduced your stock, and the package came back to the shelf. Without a correction, Shopify counts that shipment twice.

With **Add returned items back to stock** ticked (the default), Reship adds the reshipped units back to on-hand stock at the time of the reship. The reship order then reserves them, and they are deducted again when the reship order is fulfilled.

Example: you have 10 on hand and ship one, so Shopify shows 9. The package returns and one unit is physically back on your shelf, but Shopify still shows 9.

| | On hand | Available |
|---|---|---|
| After the original shipment | 9 | 9 |
| Reship, add-back ticked | 10 | 9 (1 reserved) |
| Reship order fulfilled | 9 | 9 |
| Reship without add-back, once fulfilled | 8 | 8 (shelf holds 9) |

Untick the box if the returned items are damaged or not back on the shelf yet. If a product has several locations, you choose which one receives the stock. Products that don't track inventory are skipped.

## Permissions Reship asks for

| Permission | Why |
|---|---|
| `read_orders` | Read the order you are reshipping |
| `read_products` | Read each line item's variant so the reship keeps product links |
| `read_inventory` | Find which location holds each item (for the stock add-back) |
| `write_inventory` | Add returned units back to stock (only if the box is ticked) |
| `read_locations` | Show location names when choosing where stock goes back |
| `write_draft_orders` | Build the replacement order |
| `write_orders` | Turn the draft into a real order and tag the original |

Reship does not request customer-record permissions.

## Privacy

Reship reads the customer's name, email, phone and shipping address from the order only to copy them into the replacement order. It does not store, share, sell or send that data anywhere. Full details are in the [Privacy Policy](privacy.md).

## Limitations

- Reship does not buy shipping labels, send emails or refund anything. You handle labels, fulfillment and any customer messaging.
- The first 100 line items of an order are considered.
- Custom (non-product) line items are recreated from their title and price and don't touch inventory.
- Bundles, subscriptions and other special line item types have not been tested.
- The original order is only changed by adding tags.

## Pricing and support

Planned pricing is a one-time $10 USD, billed through Shopify (see the [Terms of Service](terms.md)). Support: team@justcuzrobotics.com. We aim to reply within 3 business days.

## Legal

- [Privacy Policy](privacy.md)
- [Terms of Service](terms.md)

Reship is made by Just 'Cuz Robotics, LLC.
