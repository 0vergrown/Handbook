---
title: "RAM (Entity Condition Type)"
description: "Compares how much memory the game is using, or may use, in megabytes."
navigation_title: "RAM"
---

Compares how much memory Java is using, or the most it may use, in megabytes.

Type ID: `apoli:ram`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ram_type` | [String](/docs/datapack/data-types/string) | _required_ | `used` for the memory in use, or `max` for the most Java may use, which is the `-Xmx` setting. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _required_ | How the memory is compared with `compare_to`. |
| `compare_to` | [Float](/docs/datapack/data-types/float) | _required_ | The number of megabytes (1,048,576 bytes each) to compare with. |

> [!NOTE]
> The memory read is that of the game running the check. Conditions usually run on the server, so this reads the server's memory, and a check that runs on the player's client reads the player's game.

## Examples

```json
"condition": {
  "type": "apoli:ram",
  "ram_type": "used",
  "comparison": ">",
  "compare_to": 6000
}
```

This passes while the game uses more than 6000 megabytes.
