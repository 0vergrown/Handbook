---
title: "Mobs Ignore (Power Type)"
description: "Mobs don't target or attack the entity with the power."
navigation_title: "Mobs Ignore"
aliases: ["sync:mobs_ignore"]
---

Mobs don't target, chase or attack the entity that has this power, and a mob that already has it as a target drops it. Monsters near a player with the power don't stop them from sleeping either.

Type ID: `apoli:mobs_ignore`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mob_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | Only mobs that pass this condition ignore the entity. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only mobs for which this condition holds ignore the entity. The actor is the entity with the power and the target is the mob. |
| `provokable` | [Boolean](/docs/datapack/data-types/boolean) | `true` | With `true`, a mob the entity hurt in the last 5 seconds can fight back, and so can a neutral mob that is angry at it, such as a wolf, an enderman or a zombified piglin. With `false`, the power holds even then. |

With neither condition, every mob ignores the entity. The power's own `condition` is checked on the entity that has it, and when it holds several `apoli:mobs_ignore` powers, a mob ignores it if any one of them applies.

> [!NOTE]
> The power stops mobs from choosing the entity as a target. Damage that doesn't come from targeting still lands, such as an explosion nearby or an arrow meant for someone else.

> [!TIP]
> Packs written for Sync's `sync:mobs_ignore` load unchanged. Sync tested `bientity_condition` with the mob as the actor, so Apoli swaps the actor and the target when it reads a power with that ID.

## Examples

```json
{
    "type": "apoli:mobs_ignore",
    "mob_condition": {
        "type": "apoli:entity_type",
        "entity_type": "#minecraft:undead"
    }
}
```

Undead mobs leave the entity alone. One that it hits can fight back for 5 seconds.

```json
{
    "type": "apoli:mobs_ignore",
    "provokable": false,
    "bientity_condition": {
        "type": "apoli:distance",
        "comparison": ">=",
        "compare_to": 4
    },
    "condition": {
        "type": "apoli:sneaking"
    }
}
```

While the entity sneaks, mobs four or more blocks away lose track of it, even one it just hit.
