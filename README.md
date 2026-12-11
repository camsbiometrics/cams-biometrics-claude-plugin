# Universal Biometrics Agent: Claude plugin

Manage your Cams Biometrics devices, device users and attendance from Claude Code,
in plain language. The plugin connects Claude to the Cams Biometrics connector at
`https://agents.camsbiometrics.com` and adds skills for common tasks.

It contains no server code and no credentials. Everything runs against the Cams
Biometrics account you sign in with.

## What it can do

- **Devices and attendance:** device inventory, health, license status and details,
  one-step terminal diagnosis, attendance punches and per-employee summaries.
- **Users on devices:** find and list users, add or copy users, start a
  fingerprint / face / card / PIN enrollment, block, unblock or remove a user.
- **Device actions:** open doors, reboot, clear stored punches, re-upload punches,
  restart a stalled attendance push.
- **Connectors:** browse integrations, see what is failing, attach, switch, test or
  remove connectors, employee ID mapping, and demo / trial / sandbox testing.
- **Support and billing:** support tickets, account overview, invoices with payment
  pages, renewals, notification e-mails.
- **Buying:** products and prices, machine compatibility, quotes, cart, and orders
  as proforma invoices.

Claude asks you before every change. Nothing is ever paid through the plugin: orders
and renewals create a proforma with a payment page that you open and pay yourself.

### Skills included

| Skill | Use it for |
|---|---|
| `cams-biometrics` | Core rules: sign-in, naming devices, privacy, confirmations, tool map |
| `device-health-check` | "Which devices are offline?", "punches are not arriving", terminal diagnosis |
| `attendance-report` | Today's punches, monthly summaries, missing punches, CSV export |
| `manage-device-users` | Add, copy, enroll, block or remove users; find out why a user is missing |
| `connectors-and-testing` | Integrations, failing connectors, employee ID mapping, demo / trial / sandbox |
| `support-tickets` | View, raise, reply to, close or reopen Cams support tickets |
| `account-and-billing` | Account overview, invoices, renewals, notification e-mails |
| `buy-cams-products` | Products, prices, compatible machines, quotes, cart and orders |

## Account

Works with a Cams Biometrics account that has AI agent access. You sign in on the
Cams sign-in page, and each connection appears under **Connected Apps** in the Cams
portal, where you can revoke it at any time.

## Try it

- "Which of my devices are offline?"
- "Show today's attendance for the Reception device."
- "Give me this month's attendance summary as a CSV."
- "Add employee 1011, Priya Kumar, to the Sales Room device."
- "Copy all users from Head Office to Branch 2."
- "Why are punches from Reception not reaching Odoo?"
- "Which services expire in the next 60 days? Quote a 1-year renewal."
- "Raise a support ticket about the Warehouse device."

## Privacy

Card numbers, passwords and fingerprint values stay hidden unless you explicitly ask
to see them. Privacy policy: https://agents.camsbiometrics.com/privacy-policy

## License

Apache-2.0. See `LICENSE`.

## Support

- Documentation: https://agents.camsbiometrics.com/docs
- Email: agent@camsbiometrics.com
- WhatsApp support: +91-98409-81006
