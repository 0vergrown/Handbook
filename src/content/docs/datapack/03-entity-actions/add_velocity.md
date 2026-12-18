---
title: "Add Velocity (Entity Action Type)"
description: "Adds velocity to the entity in a direction, or sets its velocity outright."
navigation_title: "Add Velocity"
---

Adds velocity to the entity in a direction, or replaces its velocity with `set`.

Type ID: `apoli:add_velocity`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0.0` | Velocity to add on the X axis. |
| `y` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0.0` | Velocity to add on the Y axis. |
| `z` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0.0` | Velocity to add on the Z axis. |
| `vector` | [Vector](/docs/datapack/data-types/vector) | _optional_ | The whole velocity as one value, usually a [vector expression](/docs/datapack/data-types/expression#vectors). When present, it replaces `x`, `y` and `z`, and `space` still decides the frame it is read in. |
| `space` | [Space](/docs/datapack/data-types/space) | `"world"` | How the direction of the velocity is worked out. |
| `set` | [Boolean](/docs/datapack/data-types/boolean) | `false` | With `true`, the velocity replaces the entity's current velocity instead of adding to it. |

## Examples

```json
"entity_action": {
    "type": "apoli:add_velocity",
    "y": 2
}
```

This adds upward velocity, launching the entity into the air.

```json
"entity_action": {
    "type": "apoli:add_velocity",
    "space": "local",
    "z": "health * 0.5"
}
```

This launches the entity forward with a strength that follows its current health: 10 blocks per tick at full health (20 × 0.5), and less as it gets hurt. Expressions are evaluated against the entity the velocity is applied to. See [Expression](/docs/datapack/data-types/expression) for the variables.

```json
"entity_action": {
    "type": "apoli:add_velocity",
    "vector": "look * 2",
    "set": true
}
```

This replaces the entity's motion with a dash two blocks per tick in the direction it looks, up and down included.

## During a hit

When the action runs while a hit is being dealt, for example on the target of an [apoli:action_on_hit](/docs/datapack/powers/action_on_hit) power, the velocity waits until the hit and its knockback are done and is then added to the knockback. With `set`, the new velocity replaces the knockback.
