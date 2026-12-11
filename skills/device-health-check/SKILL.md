---
name: device-health-check
description: Use when the user wants a health check or status report of their Cams Biometrics devices, asks which devices are offline or have expired licenses, says punches are not arriving or their software gets nothing, or wants to troubleshoot a terminal that is not working.
---

# Device health check and troubleshooting

Follow the core rules in the `cams-biometrics` skill.

## One terminal is not working

1. Call `diagnose_terminal` for that device. It checks last connection, recent
   punches, paid service validity, sandbox, connectors or callback endpoint, time zone and
   stuck commands, and returns findings (most serious first), each with a fix.
2. Explain the findings in plain words, most serious first, with the suggested fix.
3. Dig deeper only where a finding points:
   - Connector errors: `view_terminal_connectors` for that device.
   - Device details (firmware, capacity, counts): `get_device_information`.
   - Recent operations and result codes: `view_api_log`.
   - Today's received / queued / pushed counts: `analyze_device_activity`.
4. Offer the matching fix and run it only after a yes: `reset_device_queue` for a
   stalled push to the customer's own server, `manage_terminal_connectors` to switch
   on or test a connector, `manage_terminal_sandbox` for sandbox problems,
   `device_command` reboot (two-step confirm) as a last resort.
5. If the user wants Cams to look at it, use the `support-tickets` skill and include
   the findings in the ticket.

## All devices: status report

1. Call `check_device_health` with `ALL` (or `get_account_overview` for a one-line
   account summary first).
2. Report, problems first:
   - **Offline** devices, with how long since they last connected if known.
   - **Expired or soon-expiring services** (within 30 days), with the date. For
     renewal, see the `account-and-billing` skill.
   - **Stalled attendance push**: punches queued but not pushed, or a retry time in
     the past.
   - **Failing connectors**: `list_terminal_connectors` with `only_failures=true`.
   - Then one line for how many devices are healthy.
   Use the device label and serial number. Keep it to a table or short list.
3. Suggest a next step per problem; do not act without a yes. For offline devices:
   check power and network at the site; the device catches up once back online.

Never reset queues or reboot several devices in a loop unless the user listed them.
