---
title: "Set On Fire (Entity Action Type)"
description: "Sets the entity on fire for a number of seconds."
navigation_title: "Set On Fire"
---

Sets the entity on fire for a number of seconds.

Type ID: `apoli:set_on_fire`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `duration` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | _required_ | How many seconds the entity burns for. |
| `fire_type` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The type of fire to burn with, such as `minecraft:soul`. Without it, or without the mod that adds fire types, the entity catches normal fire. |

Fire types come from [Soul Fire'd](https://modrinth.com/mod/soul-fire-d), read through its [Prometheus](https://modrinth.com/mod/prometheus-api) library on 1.21.1. [apoli:fire_type](/docs/datapack/entity-conditions/fire_type) checks which type an entity burns with.

## Examples

```json
"entity_action": {
    "type": "apoli:set_on_fire",
    "duration": 5
}
```

This sets the entity on fire for 5 seconds.

```json
"entity_action": {
    "type": "apoli:set_on_fire",
    "duration": 8,
    "fire_type": "minecraft:soul"
}
```

This sets the entity on soul fire for 8 seconds when Soul Fire'd is installed, and on normal fire otherwise.
