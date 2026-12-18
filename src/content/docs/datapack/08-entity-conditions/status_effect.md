---
title: "Status Effect (Entity Condition Type)"
description: "Checks whether the entity has a status effect, optionally within a range of amplifiers and durations."
navigation_title: "Status Effect"
---

Checks whether the entity has a status effect, optionally within a range of amplifiers and durations.

Type ID: `apoli:status_effect`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `effect` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the status effect to check for. |
| `min_amplifier` | [Integer](/docs/datapack/data-types/integer) | `0` | The lowest amplifier the effect can have. |
| `max_amplifier` | [Integer](/docs/datapack/data-types/integer) | `2147483647` | The highest amplifier the effect can have. |
| `min_duration` | [Integer](/docs/datapack/data-types/integer) | `-1` | The fewest ticks the effect can have left. |
| `max_duration` | [Integer](/docs/datapack/data-types/integer) | `2147483647` | The most ticks the effect can have left. |

An effect with infinite duration has `-1` ticks left, so any `min_duration` of `0` or more rules it out, and it passes every `max_duration` of `-1` or more.

> [!NOTE]
> Apoli sends every living entity's status effects to the players close enough to see it, so this condition gives the same answer on the server and on each client. Powers that check their condition on the client, such as [apoli:entity_glow](/docs/datapack/powers/entity_glow) and [apoli:model_color](/docs/datapack/powers/model_color), can react to the effects of other entities.

## Examples

```json
"condition": {
    "type": "apoli:status_effect",
    "effect": "minecraft:speed",
    "min_amplifier": 1
}
```

This checks whether the entity has Speed II or stronger.
