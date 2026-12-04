---
title: "Gamerule (Meta Condition Type)"
description: "Checks a vanilla gamerule or a data pack gamerule, in any kind of condition."
navigation_title: "Gamerule"
---

Checks a gamerule. It reads vanilla rules and [data pack gamerules](/docs/datapack/introduction/gamerules), and works in every kind of condition, from entity and block conditions to damage and biome conditions.

Type ID: `apoli:gamerule`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gamerule` | [String](/docs/datapack/data-types/string) | _required_ | A vanilla rule by name, such as `keepInventory`, or a data pack gamerule by its ID, such as `example:mana_regen`. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _optional_ | How the rule's value is compared with `compare_to`. Set both or neither. |
| `compare_to` | [Float](/docs/datapack/data-types/float) | _optional_ | The value to compare with. Set both or neither. |

Without `comparison` and `compare_to`, the condition passes when the rule is on, or for a number rule, when it isn't `0`. An on/off rule reads as `1` when it's on and `0` when it's off, and a data pack gamerule that no pack defines reads as `0`.

> [!NOTE]
> Vanilla rules aren't sent to players, so in a check that runs on the player's client a vanilla rule reads as its default value. Data pack gamerules are sent to every player and read the same on both sides.

## Examples

```json
"condition": {
  "type": "apoli:gamerule",
  "gamerule": "doDaylightCycle"
}
```

This passes while the day and night cycle runs.

```json
"condition": {
  "type": "apoli:gamerule",
  "gamerule": "example:mana_regen",
  "comparison": ">=",
  "compare_to": 2
}
```

This passes when the data pack gamerule `example:mana_regen` is 2 or more.
