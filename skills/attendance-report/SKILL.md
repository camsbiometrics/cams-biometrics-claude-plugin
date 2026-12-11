---
name: attendance-report
description: Use when the user asks for attendance from their Cams Biometrics devices, such as today's punches, who came in, a daily or monthly attendance report, first and last punch per employee, or exporting attendance to a CSV file.
---

# Attendance report

Build attendance answers and reports from the Cams Biometrics connector. Follow the
core rules in the `cams-biometrics` skill.

## Pick the right tool

- **Per-employee totals** (headcount, punch count, first and last punch over a
  period): `get_attendance_summary`. Omit both dates for the current month; ranges
  can be up to 366 days. First/last punch is across the whole range, not per day.
- **Individual punches** (who punched when, a timeline, one employee's day):
  `get_attendance_log`. Omit both dates for today; ranges can be up to 31 days.
- Dates are `YYYY-MM-DD`. Give both `date_from` and `date_to`, or neither. Convert
  words like "yesterday" or "last week" to exact dates and say which dates you used.
- For a range longer than 31 days of raw punches, split it into 31-day calls, or use
  the summary instead if totals are enough.
- **Punches missing for some days:** if the device was offline or punches did not
  upload, offer `device_command` action `resend_punch_logs` for that device and date
  range (up to 31 days), after the user agrees.

## Large results

Results come in pages of up to 200 rows (`limit` can go to 500). If `has_more` is
true, tell the user how many rows there are in total and fetch more (raise `offset`
by `limit`) only if they want them. Narrowing by device or date is better than
paging.

## Presenting

- Default: a table with employee ID, name (if present), device label, and punch
  times, plus a one-line summary (employees present, total punches, date range).
- For a per-day report from raw punches, group by employee and date, and take the
  earliest and latest punch of each day.
- If the user asks for a file, write a CSV in the current folder with clear headers
  and tell them the file name. Do not include credential values.
- Note that late uploads from a device are filed under the time the punch happened,
  so totals for recent days can grow as offline devices reconnect.
