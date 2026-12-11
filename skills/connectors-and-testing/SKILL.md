---
name: connectors-and-testing
description: Use when the user asks which integrations (connectors) Cams supports, wants to connect a terminal to an HR, payroll or ERP system such as Odoo, sees punches not reaching that system, needs employee ID mapping, or wants to test Cams before buying with a demo terminal, trial terminal, sandbox, callback endpoint or test punch.
---

# Connectors (integrations) and testing before buying

Follow the core rules in the `cams-biometrics` skill.

## Which connectors exist

Always call `list_connector_catalogue` for any question about which integrations Cams
supports or how many there are; never answer from memory. Report `total_count` as the
number. Describe what each connector does in plain language; show the settings it
needs only when asked. The catalogue lists integrations only, not device models; for
devices and prices, use `browse_cams_products`.

## Connectors on the customer's terminals

- Overview and failures across terminals: `list_terminal_connectors` (set
  `only_failures=true` for "what is failing").
- One terminal in detail: `view_terminal_connectors` with `what=terminal` and the
  `device`. It shows each connector's state, last sent, last error, sent/failed today,
  and which free connectors or bought licences can be added.
- Licences (seats, used, valid to): `view_terminal_connectors` with `what=licences`.

To change them, use `manage_terminal_connectors` on ONE device with the connector's
name:
- `attach`: add a free connector, or a seat of a licence the account already bought.
  Buying is not done here.
- `switch` with `on` true/false: start or pause delivery.
- `test`: send one test punch through it and relay the result.
- `remove`: first call with `confirm=false` changes nothing and returns a summary;
  show it, get a yes, then call again with `confirm=true`.

Confirm attach and switch with the user first. Connector settings such as passwords
or API keys are never set or asked for in chat: tell the user to enter them on the
terminal's Connectors tab in the Cams console.

## Employee ID mapping

Maps a terminal user ID to the ID used in the HR or payroll system.
- Read: `view_terminal_connectors` with `what=mappings`.
- Change: `manage_employee_id_mapping` with `save` (`terminal_user_id` -> `hr_id`,
  optional `name`; replaces an existing mapping) or `remove` (`terminal_user_ids`).
  Confirm with the user first.

## Testing before buying (sandbox, trial, demo)

Check the current set-up first with `view_terminal_sandbox` for the device: terminal
type, paid service, set-up checklist, running sandbox and its 10 newest punches.

Then use `manage_terminal_sandbox`:
- `demo`: create (or return) the account's demo terminal. No hardware is needed;
  use it when the customer has no machine yet.
- `add_trial`: add a trial terminal with `product` (`protocol_update` for a machine
  of another brand, or `hybrid_connector`), its `serial` and an optional `label`. Pass
  a fresh `request_id`.
- `start`: start the free sandbox on a device. Punches of up to 5 user IDs are
  delivered; `user_ids` can admit them up front.
- `set_callback`: save the customer's secure endpoint that receives the device's
  punches.
- `test_punch`: send one test punch to the saved endpoint and report whether the
  customer's endpoint answered correctly (`demo=true` on the demo terminal sends a
  lifelike punch).
- `end` with `outcome` go_live (needs a paid service) or stop: the first call with
  `confirm=false` returns a summary; show it, get a yes, then call with `confirm=true`.

Confirm demo, add_trial and start with the user before calling. Relay each result in
plain words. For buying a service or device, see the `buy-cams-products` skill.
