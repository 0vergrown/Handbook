---
title: "Possessing (Bi-Entity Condition Type)"
description: "Checks whether the actor is possessing the target with apoli:possess."
navigation_title: "Possessing"
---

Checks whether the actor is possessing the target through [apoli:possess](/docs/datapack/bientity-actions/possess). The roles match the action: the actor is the possessor and the target is the host. To ask the other way round, wrap it in [apoli:invert](/docs/datapack/bientity-conditions/invert).

Type ID: `apoli:possessing`

## Fields

This condition has no fields. To check whether an entity is possessing anything at all, use the [entity condition of the same name](/docs/datapack/entity-conditions/possessing).

## Examples

```json
"bientity_action": {
    "type": "apoli:and",
    "actions": [
        {
            "type": "apoli:possess",
            "duration": 160
        },
        {
            "type": "apoli:if_else",
            "condition": {
                "type": "apoli:possessing"
            },
            "if_action": {
                "type": "apoli:actor_action",
                "action": {
                    "type": "apoli:play_sound",
                    "sound": "minecraft:entity.vex.ambient"
                }
            }
        }
    ]
}
```

This tries to take over the target for 8 seconds and plays a sound only when the possession actually started.
