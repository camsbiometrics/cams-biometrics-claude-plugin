---
name: buy-cams-products
description: Use when the user asks what Cams Biometrics products they can buy, what they cost, which device to choose, whether their existing machine works with Cams, wants a quote from Cams sales, or wants to see or change their Cams shop cart or place an order.
---

# Buying Cams products

Follow the core rules in the `cams-biometrics` skill. Nothing here charges money:
orders become a proforma invoice that the user pays themselves on a payment page.

## Products and prices

`browse_cams_products`:
- `what=products`: Cams products with this customer's price (before tax) where the
  shop gives one, otherwise "ask for a quote". Optional `search` (name, code or
  feature, e.g. "face") and `group` (device, accessory or integration).
- `what=terminal_types`: other brands' machines, software and cameras Cams can take
  punches from, with status available, beta or planned.
- `what=check_machine` with `brand` (and `model` if known): whether the customer's
  existing machine works with Cams. Relay the answer and message.

Never state a price that is not in a tool reply. When the user asks which device to
choose, compare the options from the products list against their needs (for example
face or fingerprint, number of users, connectivity) and describe only what the reply
contains. For integrations, use `list_connector_catalogue`.

## Quote from Cams sales

`request_quote` sends a quote request for ONE product (its `code`) to Cams sales, or
to the customer's partner. Ask the user for their name, e-mail, phone and country
(never invent them), optional company and message. Show the request and get their OK
before sending. Nothing is ordered or charged.

## Cart and order

1. `view_cart` shows the cart (shared with the Cams console): lines, items Cams adds
   automatically (such as WiFi module, API activation and licence, shipping),
   subtotal, estimated tax, total, licence lengths on offer, and any `problems` that
   stop ordering (`can_order`).
2. `change_cart` with a product code: `add` (`qty`, default 1), `set_qty` (0 removes
   the line), or `set_tenure` (a licence length code from the cart, e.g. 1y, 3y,
   life). Confirm each change with the user first.
3. `place_order` with `confirm=false` first. It only prices the order for the
   shipping address (`ship_to` with name, phone, address, city, country, state, zip;
   omit it to ship to the billing address). Show the lines, tax and total and get an
   explicit yes.
4. Then call `place_order` with `confirm=true` and a fresh `request_id`. Relay the
   proforma total and payment page: the user opens it, signs in and pays there.

Never pay, and never ask for card or bank details.
