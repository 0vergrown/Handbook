---
title: "End Possession (Entity Action Type)"
description: "Ends the possession the entity is part of, whether it is the possessor or the host."
navigation_title: "End Possession"
---

Ends the [possession](/docs/datapack/bientity-actions/possess) the entity is part of. It works on either side, so running it on the possessor or on the host both end the same possession, and the possession's `end_action` runs as usual. On an entity that isn't part of a possession it does nothing.

Type ID: `apoli:end_possession`

## Fields

This action has no fields.

## Examples

```json title="data/example/powers/leave_host.json"
{
    "type": "apoli:action_on_key_press",
    "key": {
        "key": "key.sneak"
    },
    "condition": {
        "type": "apoli:possessing"
    },
    "entity_action": {
        "type": "apoli:end_possession"
    }
}
```

With this power, pressing sneak leaves a possession, whether the player is steering a mob or watching another player. A possession has no exit key of its own, so this is how the possessor leaves before the `duration` runs out.
