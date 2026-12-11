---
name: support-tickets
description: Use when the user asks about their Cams Biometrics support tickets, wants to raise a ticket with Cams support, reply to one, or close or reopen a support case.
---

# Support tickets

Follow the core rules in the `cams-biometrics` skill.

## Reading tickets

- `view_support_tickets` without `ticket_id` lists tickets: number, subject, status,
  whether Cams or the customer replies next, and unread replies. Use `status` open or
  closed to filter.
- With `ticket_id`, it returns that ticket's full conversation. Summarise it and say
  clearly if Cams is waiting for the customer.

## Raising a ticket

1. Find out which terminal it is about. A ticket needs a `device`.
2. Check the terminal first, so support can act quickly: `diagnose_terminal`, and if
   relevant `view_terminal_connectors` or `view_api_log`.
3. Draft a short `subject` and a `description` with the problem in the user's words
   plus what you found (findings, last connection, error messages). Text only; no
   attachments, and never include passwords, API keys or card numbers.
4. Show the subject and description to the user and get their OK.
5. Call `manage_support_ticket` with `action=create` once, with a fresh `request_id`.
   Relay the ticket number from the reply. Never retry a create.

Often the diagnosis already shows a fix the user can apply themselves (switch a
connector on, renew a service, reset a queue). Offer that first; raise a ticket only
if the user wants Cams to look.

## Updating a ticket

`manage_support_ticket` with:
- `reply`: add `message` to `ticket_id`.
- `close`: close `ticket_id` with a closing `message`.
- `reopen`: reopen `ticket_id` (optional `message`); only possible within 30 days.

Show the message to the user before sending it.
