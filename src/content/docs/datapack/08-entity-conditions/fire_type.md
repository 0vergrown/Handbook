---
title: "Fire Type (Entity Condition Type)"
description: "Checks which type of fire the entity burns with, such as soul fire from Soul Fire'd."
navigation_title: "Fire Type"
---

Checks which type of fire the entity burns with.

Type ID: `apoli:fire_type`

> [!NOTE]
> Fire types come from [Soul Fire'd](https://modrinth.com/mod/soul-fire-d). On 1.21.1 Apoli reads them through [Prometheus](https://modrinth.com/mod/prometheus-api), the library Soul Fire'd is built on there, so fire types other mods add through Prometheus work too. Without these mods every entity's fire type is `minecraft:fire`.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fire_type` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _required_ | The fire types to match. `minecraft:fire` is normal fire, and Soul Fire'd adds `minecraft:soul`. |

The condition doesn't check whether the entity is burning, and an entity keeps its fire type after the fire goes out. Pair it with [apoli:on_fire](/docs/datapack/entity-conditions/on_fire) to check for an entity that's burning right now. [apoli:set_on_fire](/docs/datapack/entity-actions/set_on_fire) sets an entity on fire of a chosen type.

## Examples

```json
"condition": {
  "type": "apoli:and",
  "conditions": [
    { "type": "apoli:on_fire" },
    { "type": "apoli:fire_type", "fire_type": "minecraft:soul" }
  ]
}
```

This passes while the entity burns with soul fire.

```json
"condition": {
  "type": "apoli:fire_type",
  "fire_type": "minecraft:fire"
}
```

This passes for an entity whose last fire was normal fire, and for one that has never burned.
