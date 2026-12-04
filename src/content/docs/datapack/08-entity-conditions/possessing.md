---
title: "Possessing (Entity Condition Type)"
description: "Checks whether the entity is possessing a mob or a player with apoli:possess."
navigation_title: "Possessing"
---

Checks whether the entity is possessing a mob or a player through [apoli:possess](/docs/datapack/bientity-actions/possess). The pairing is synced to clients, so this condition also works in powers that only change visuals.

Type ID: `apoli:possessing`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The condition only passes if the pair also passes this, with the entity as the actor and its host as the target. |

## Examples

```json
"condition": {
    "type": "apoli:possessing",
    "bientity_condition": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:bat"
        }
    }
}
```

This passes while the entity is possessing a bat, which suits a flight power that should only work in a flying host.
