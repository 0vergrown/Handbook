---
title: "Prevent Totem Pop (Power Type)"
description: "Stops a held Totem of Undying from saving the entity, so lethal damage kills it."
navigation_title: "Prevent Totem Pop"
aliases: ["prevent_totem_of_undying_use", "prevent_totem_of_undying"]
---

Stops a Totem of Undying in either hand from saving the entity that has the power. Lethal damage kills it as if it held no totem, and the totem stays in its hand.

Type ID: `apoli:prevent_totem_pop` (aliases: `apoli:prevent_totem_of_undying_use`, `apoli:prevent_totem_of_undying`)

## Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `damage_condition` | [Damage Condition Type](/docs/datapack/damage-conditions) | _optional_ | If set, the totem is only blocked when the lethal damage passes this condition. Other lethal damage still pops it. |

> [!NOTE]
>
> [apoli:prevent_death](/docs/datapack/powers/prevent_death) still works next to this power. When both apply to the same hit, the entity survives on Prevent Death and keeps its totem.

> [!INFO]
> The amount a `damage_condition` sees is the damage of the hit before armor and other reductions.

## Examples

```json title="data/example/powers/no_totems.json"
{
    "type": "apoli:prevent_totem_pop"
}
```

Totems never save this entity.

```json title="data/example/powers/no_totems_in_pvp.json"
{
    "type": "apoli:prevent_totem_pop",
    "damage_condition": {
        "type": "apoli:attacker",
        "entity_condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:player"
        }
    }
}
```

A totem still saves this entity from mobs, falls and lava, but not from a lethal hit by another player.
