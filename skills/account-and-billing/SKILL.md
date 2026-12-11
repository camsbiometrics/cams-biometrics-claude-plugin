---
name: account-and-billing
description: Use when the user asks about their Cams Biometrics account summary, invoices or proformas, payment pages, services that are expiring or need renewal, renewal prices, or who receives Cams notification e-mails.
---

# Account, invoices, renewals and notifications

Follow the core rules in the `cams-biometrics` skill.

## Account at a glance

`get_account_overview` gives the account name and type, number of terminals, expired
and soon-expiring services with the next expiry date, and connector flows. Show
dates as readable dates. Report raw status codes as given.

## Invoices

`list_invoices` lists invoices and proformas for the last `days` (default 30),
newest first, with amount, due date and payment page. Partner accounts also see their
direct customers. This tool cannot pay: point the user to the payment page. Report
`status_code` and `type_code` exactly as given; never guess their meaning.

## Renewals

1. `view_renewals` with `what=due` lists terminals whose service ends within
   `within_days` (default 60) or has expired, soonest first.
2. For a price, `view_renewals` with `what=quote`, the `devices` (all of one
   customer) and `tenure` (1m, 1y, 2y, 3y, 5y or life). Use only the figures in the
   reply; never estimate a price.
3. To renew: `renew_service` with `confirm=false` first. It returns the quote and
   changes nothing. Show the terminals, new end dates and total, and get an explicit
   yes. Then call again with `confirm=true` and a fresh `request_id`.
4. Relay the payment page the tool returns: the user opens it, signs in and pays there. The service is
   extended once paid. Never pay, and never ask for card or bank details.

## Notification e-mails

- `view_notification_settings` shows each notification (invoices, renewals, terminal
  offline/online, expiry and more) with its `event` code, the addresses that get it,
  what happens when none is set, and whether every mail is copied to the registered
  e-mail.
- `change_notification_settings`:
  - `add_email` / `remove_email` with an `event` code and `email`.
  - `set_cc` with `enabled` true or false, to copy every mail to the registered e-mail.
- Take `event` codes only from `view_notification_settings`; never invent one.
  Confirm each change with the user (the event in plain words and the address). One
  event per call; for "all events", call once per event the user agreed to.
