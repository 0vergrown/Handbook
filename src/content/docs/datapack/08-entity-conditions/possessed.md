---
title: "Possessed (Entity Condition Type)"
description: "Checks whether the entity is being possessed through apoli:possess."
navigation_title: "Possessed"
---

Checks whether someone is possessing the entity through [apoli:possess](/docs/datapack/bientity-actions/possess). The pairing is synced to clients, so this condition also works in powers that only change visuals.

Type ID: `apoli:possessed`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The condition only passes if the pair also passes this, with the possessor as the actor and the entity as the target. |

## Examples

```json
"condition": {
    "type": "apoli:possessed"
}
```

This passes while the entity is being possessed. On a power granted to mobs, such as a particle aura, it shows the effect only while a player is inside.
