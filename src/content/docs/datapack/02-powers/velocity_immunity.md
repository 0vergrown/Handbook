---
title: "Velocity Immunity (Power Type)"
description: "Stops Apoli's add_velocity actions from moving the holder."
navigation_title: "Velocity Immunity"
---

Stops [apoli:add_velocity](/docs/datapack/entity-actions/add_velocity) from moving the holder. The entity action and the bi-entity action are blocked separately, and the bi-entity one can be limited to certain pushers.

Type ID: `apoli:velocity_immunity`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the entity action [apoli:add_velocity](/docs/datapack/entity-actions/add_velocity) does nothing when it runs on the holder. |
| `bientity` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the bi-entity action [apoli:add_velocity](/docs/datapack/bientity-actions/add_velocity) does nothing when the holder is its target. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits `bientity`: the bi-entity action is only blocked when this passes, with the entity running the action as the actor and the holder as the target. |

> [!NOTE]
> Only Apoli's `add_velocity` actions are blocked. Knockback, explosions, flowing water and other mods still move the holder.

## Examples

```json
{
  "type": "apoli:velocity_immunity"
}
```

No `add_velocity` action can push the holder.

```json
{
  "type": "apoli:velocity_immunity",
  "entity": false,
  "bientity_condition": {
    "type": "apoli:actor_condition",
    "condition": { "type": "apoli:entity_type", "entity_type": "minecraft:player" }
  }
}
```

Other players can't push the holder with a bi-entity `add_velocity`, while `add_velocity` actions the holder runs on themselves still work.
