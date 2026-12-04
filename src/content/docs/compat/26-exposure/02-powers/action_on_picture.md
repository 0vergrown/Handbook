---
title: "Action On Picture (Power Type)"
description: "Runs actions when the holder takes a picture."
navigation_title: "Action On Picture"
---

Runs actions when the holder takes a picture, with an Exposure camera or through [apoli:take_picture](/docs/compat/exposure/take_picture). It runs on the server once the picture is taken.

Type ID: `apoli:action_on_picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs on each entity in the picture, with the holder as the actor and the entity as the target. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only entities that pass this get `bientity_action`. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `block_action` | [Block Action Type](/docs/datapack/block-actions) | _optional_ | Runs on the block the camera pointed at, when there was one within 100 blocks. |
| `selfie` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | `true` only counts selfies and `false` only other pictures. Without it, both count. |
| `flash` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | `true` only counts pictures taken with the flash and `false` only those without. Without it, both count. |

## Examples

```json
{
  "type": "apoli:action_on_picture",
  "bientity_condition": { "type": "apoli:target_condition", "condition": { "type": "apoli:entity_group", "group": "undead" } },
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:apply_effect", "effect": { "effect": "minecraft:glowing", "duration": 200 } }
  }
}
```

Every undead mob in the holder's pictures glows for ten seconds.
