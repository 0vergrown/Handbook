---
title: "Real Time (Entity Condition Type)"
description: "Compares the real-world date or time, in the server's time zone or a chosen one."
navigation_title: "Real Time"
---

Compares one part of the real-world date or time, such as the hour or the month.

Type ID: `apoli:real_time`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `time` | [String](/docs/datapack/data-types/string) | _required_ | The part to read: `millisecond` (0 to 999), `second` (0 to 59), `minute` (0 to 59), `hour` (0 to 23), `day` (the day of the month, 1 to 31), `month` (1 to 12) or `year`. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _required_ | How the value is compared with `compare_to`. |
| `compare_to` | [Float](/docs/datapack/data-types/float) | _required_ | The value to compare with. |
| `timezone` | [String](/docs/datapack/data-types/string) | _optional_ | The time zone to read the time in, such as `Europe/Paris`, `America/New_York`, `UTC` or `+02:00`. Short names like `EST` and `PST` work too. Without it, the time zone of the computer running the check is used. |

The clock is that of the computer running the check, which is the server for most conditions.

## Examples

```json
"condition": {
  "type": "apoli:and",
  "conditions": [
    { "type": "apoli:real_time", "time": "month", "comparison": "==", "compare_to": 10 },
    { "type": "apoli:real_time", "time": "day", "comparison": "==", "compare_to": 31 }
  ]
}
```

This passes on the 31st of October in the server's time zone.

```json
"condition": {
  "type": "apoli:real_time",
  "time": "hour",
  "comparison": ">=",
  "compare_to": 18,
  "timezone": "Europe/London"
}
```

This passes from 6 pm until midnight, London time.
