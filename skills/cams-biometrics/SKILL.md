---
name: cams-biometrics
description: Use whenever the user asks about their Cams Biometrics account through the Cams Biometrics connector - attendance or access-control terminals, device users, attendance punches, device health, connectors (integrations), support tickets, invoices, renewals, buying Cams products, or door control. Covers sign-in, naming devices, privacy, confirmations, and which tool answers which question.
---

# Cams Biometrics: core rules

Cams Biometrics makes biometric attendance and access-control terminals and runs a
cloud portal. The Cams Biometrics connector acts only
on the devices and data of the Cams Biometrics account the user signed in with.
Partner accounts also see their customers' terminals.

## Signing in

- The connector uses OAuth. The first time it is used, Claude Code opens the Cams
  sign-in page in the browser and the user signs in there.
- An authentication error means the user should reconnect the Cams Biometrics
  connector and sign in again. Never ask the
  user to paste a password, token, API key or card details into the chat.
- A "contact Cams" error means MCP access is not enabled for the account, or the
  connection is read-only and cannot make changes. Reconnecting will not help; the
  user should contact Cams support or the account owner.
- `ping_connection` checks that the server is reachable and which account is signed
  in. Use it first when something looks wrong.

## Naming devices

- Device tools take a `device` value: the device's label (for example "Reception"),
  its serial number, or its service tag. Pass the user's words as given; never ask
  which form it is.
- If a name matches several devices, the tool returns the choices. Show them and ask
  which one; never guess.
- Leaving `device` out (or `ALL`) means every device on the account, where the tool
  allows it.

## Privacy

- User lists show only WHICH credentials exist (for example card: yes,
  fingerprints: 2), not their values. Set `reveal_credentials=true` only when the
  user explicitly asks to see actual values; when they do ask, return them.
- To show a user's photo, ask `find_device_user` to include the photo for one
  employee. The photo reference it returns expires in 3 hours. Give it to the user as
  returned; never open it or print image data.
- Times returned as Unix seconds should be shown as readable local dates and times.
- Raw `status_code` / `type_code` values (invoices, account overview) are reported as
  given; never guess what they mean.

## Changes: confirm, call once, relay

Any tool that changes something (devices, doors, users, connectors, tickets,
notification e-mails, cart, orders, renewals, sandbox) follows the same rules:

1. Say exactly what will happen, to what, and get a clear yes first.
2. Call once. Never retry automatically; a retry can send a duplicate. Where a tool
   takes a `request_id`, pass a fresh one so a repeat cannot act twice.
3. Relay the `message` the tool returns, in plain words. A "pending" status (device
   offline or reconnecting) is not a failure; it is delivered when the device is back.

**Two-step confirm.** `device_command` (reboot, clear_logs, delete_user) returns a
`confirm_token`; `manage_terminal_sandbox` end, `manage_terminal_connectors` remove,
`place_order` and `renew_service` first run with `confirm=false`. That first call
changes nothing and returns a summary. Show it, get the user's yes, then call again
with the token or `confirm=true`. Never confirm on the user's behalf, and never reuse
a token for a different device or user.

`open_door`: if the user names no device, ask which one. Open every door only after
the user explicitly asks for all doors and confirms. Door 1 is the default; use 2-4
only when the user names that door.

## Which tool for which question

**Account and devices**

| Question | Tool |
|---|---|
| Is the connection working? Which account? | `ping_connection` |
| Account at a glance (terminals, expiring services, connector flows) | `get_account_overview` |
| What devices do I have? | `fetch_device_inventory` |
| Model, firmware, capacity, user and punch counts of one device | `get_device_information` |
| Online/offline, license, queue status | `check_device_health` |
| Today's counts, last contact, push details | `analyze_device_activity` |
| "Punches are not arriving", "is my machine working?" | `diagnose_terminal` (start here) |
| Recent device API operations and result codes | `view_api_log` |
| Firmware / server move status | `migration_status` |

**Attendance**

| Question | Tool |
|---|---|
| Raw punches (today, or up to 31 days) | `get_attendance_log` |
| Per-employee totals (up to 366 days; default this month) | `get_attendance_summary` |
| Ask a device to upload punches again for a date range | `device_command` action `resend_punch_logs` |

**Users on devices**

| Question | Tool |
|---|---|
| Find a person by ID or name | `find_device_user` |
| Everyone on a device | `list_device_users` |
| Which devices is a person on? | `list_user_devices` |
| New user, or user details supplied as values | `add_device_user` |
| Existing user onto another device, or copy a device | `copy_device_users` |
| Person will scan finger/face, swipe card or type PIN at the device | `enroll_device_user` |
| Block, unblock or remove a user on a device | `device_command` (`disable_user`, `enable_user`, `delete_user`) |
| Users enrolled on the device are missing from lists | `request_device_user_resend` |

**Device actions**

| Question | Tool |
|---|---|
| Open a door | `open_door` |
| Reboot a device, or clear all punch records stored on it | `device_command` (`reboot`, `clear_logs`) |
| Punches stopped reaching the customer's own server | `reset_device_queue` |

**Connectors (integrations) and testing**

| Question | Tool |
|---|---|
| Which integrations does Cams support? | `list_connector_catalogue` (always; never from memory) |
| Which connectors are on my terminals, and what is failing? | `list_terminal_connectors` |
| One terminal's connectors, licences, or employee ID mappings | `view_terminal_connectors` |
| Attach, switch on/off, test or remove a connector | `manage_terminal_connectors` |
| Map terminal user IDs to HR/payroll IDs | `manage_employee_id_mapping` |
| A terminal's trial / demo / sandbox set-up | `view_terminal_sandbox` |
| Create a demo or trial terminal, start/end a sandbox, set the callback endpoint, test punch | `manage_terminal_sandbox` |

**Support, billing and buying**

| Question | Tool |
|---|---|
| My support tickets, or one ticket's conversation | `view_support_tickets` |
| Raise, reply to, close or reopen a ticket | `manage_support_ticket` |
| Invoices and proformas, with payment pages | `list_invoices` |
| Who gets which notification e-mail | `view_notification_settings` |
| Change notification e-mail recipients | `change_notification_settings` |
| Services due for renewal, or a renewal price | `view_renewals` |
| Create a renewal proforma | `renew_service` |
| Products, prices, compatible machines | `browse_cams_products` |
| Ask Cams sales for a quote | `request_quote` |
| See or change the shop cart | `view_cart`, `change_cart` |
| Turn the cart into a proforma invoice | `place_order` |

Never pay, and never ask for card or bank details: orders and renewals create a
proforma with a payment page that the user opens and pays on themselves.
