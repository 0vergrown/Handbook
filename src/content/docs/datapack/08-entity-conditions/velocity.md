---
title: "Velocity (Entity Condition Type)"
description: "Compares how fast the entity is moving, overall or along single axes."
navigation_title: "Velocity"
aliases: ["sync:velocity"]
---

Compares how fast the entity is moving, in blocks per tick. By default it compares the speed, and `axes` or `x`, `y` and `z` narrow it down to single directions.

Type ID: `apoli:velocity` (also `sync:velocity`)

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | `>=` | How each value is compared. |
| `compare_to` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0` | What the speed, or the sum from `axes`, is compared with. |
| `axes` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Adds up the velocity along these axes (`x`, `y` and `z`), keeping the sign, and compares the sum instead of the speed. |
| `x`, `y`, `z` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _optional_ | Compares the velocity along that axis with this value. When any of them is set, every axis that's set must pass, and `axes` and `compare_to` are ignored. |

Velocity along an axis has a sign: `y` is negative while the entity falls. The movement is read the same way as for [apoli:moving](/docs/datapack/entity-conditions/moving).

## Examples

```json
"condition": {
  "type": "apoli:velocity",
  "comparison": ">",
  "compare_to": 0.5
}
```

This passes while the entity moves faster than half a block per tick, which is 10 blocks per second.

```json
"condition": {
  "type": "apoli:velocity",
  "comparison": "<",
  "y": -0.8
}
```

This passes while the entity falls faster than 0.8 blocks per tick.
