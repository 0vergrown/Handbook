---
title: "Action When Pictured (Power Type)"
description: "Runs actions when the holder appears in someone's picture."
navigation_title: "Action When Pictured"
---

Runs actions when the holder appears in a picture someone takes, with an Exposure camera or through [apoli:take_picture](/docs/compat/exposure/take_picture). It runs on the server once the picture is taken.

Type ID: `apoli:action_when_pictured`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs with whoever took the picture as the actor and the holder as the target. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The actions only run when this passes, with the same actor and target. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |

## Examples

```json
{
  "type": "apoli:action_when_pictured",
  "bientity_action": {
    "type": "apoli:actor_action",
    "action": { "type": "apoli:apply_effect", "effect": { "effect": "minecraft:blindness", "duration": 60 } }
  }
}
```

Anyone who takes a picture of the holder is blinded for three seconds.
