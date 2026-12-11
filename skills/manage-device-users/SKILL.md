---
name: manage-device-users
description: Use when the user wants to add a new employee to a Cams Biometrics device, put an existing employee on another device, copy users between devices, enroll a fingerprint, face, card or PIN at a device, block, unblock or remove a user on a device, or find out why a user is missing from a device.
---

# Manage device users

Add, copy and enroll users on Cams Biometrics devices. These actions change real
devices: describe what will happen, get a clear yes, call once, and relay the
returned `message`. Follow the core rules in the `cams-biometrics` skill.

## Decide which action

1. **Does the person already exist?** Check with `find_device_user` (by ID or name,
   across all devices) unless the user said it is a new employee.
2. Then choose:

| Situation | Tool |
|---|---|
| Brand-new user, or the user gives values (name, card number, PIN, photo) | `add_device_user` |
| Existing user should also be on another device | `copy_device_users` with `target_device` and `user_ids`, no `source_device` |
| Copy everyone (or some IDs) from device A to device B | `copy_device_users` with `source_device` and `target_device` |
| The person will scan a finger or face, swipe a card, or type a PIN at the device | `enroll_device_user` (no values are sent) |

Rule of thumb: values typed by the user → `add_device_user`; the person acts at the
device → `enroll_device_user`.

## Details that matter

- `add_device_user`: some devices accept only numeric user IDs. If the add is
  refused for that reason, ask for a numeric ID; do not retry with the same value.
  `user_type` is `USER` (default) or `ADMIN`. A photo is optional; prefer
  `photo_url` with a public image link. Never invent fingerprint or face data.
- `copy_device_users`: both devices must be the same type; if they are not, the tool
  refuses and nothing is copied. To copy without cards and passwords, set
  `include_credentials=false`. Results report copied, pending, failed and not-found
  users; summarise them.
- `enroll_device_user`: `enroll_type` is one of Fingerprint, Face, Card, Password.
  Some devices support Fingerprint only; if refused, suggest Fingerprint. When it
  succeeds, tell the user to have the person go to the device now. If the device is
  offline, nothing is sent; ask them to try again once it is online.

## Block, unblock or remove a user

Use `device_command` on ONE device with `user_id`:

- `disable_user` blocks the user from punching; `enable_user` allows it again.
- `delete_user` removes the user from the device. It is two-step: the first call
  sends nothing and returns a summary and `confirm_token`; show the summary, get a
  clear yes, then call again with the token. Tokens expire after a few minutes.

Commands run when the device next connects. Never loop over several devices unless
the user listed them.

## A user is missing from a device

User lists show what was last synced from the device. If someone was enrolled
directly on the device and does not appear:

1. Confirm with `find_device_user` on that device.
2. Offer `request_device_user_resend` for that ONE device, and explain that the
   device re-sends all its users, which takes about 45 minutes to 2 hours.
3. Run it only after a clear yes, then suggest checking `list_device_users` later.
