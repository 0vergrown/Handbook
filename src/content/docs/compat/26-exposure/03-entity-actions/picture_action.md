---
title: "Picture Action (Entity Action Type)"
description: "Runs actions on the entities and places a held Exposure picture shows."
navigation_title: "Picture Action"
---

Runs actions on what a held picture shows: the entities in it, wherever they are now, and the block at the place it was taken.

Type ID: `apoli:picture_action`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | `"weapon.mainhand"` | The slot of the picture, which can be a photograph, stacked photographs or developed film. |
| `index` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Which picture to use in stacked photographs or developed film, counted from `0`. On film, `0` is the newest frame. |
| `all` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Uses every picture in the item instead of one. |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs on each entity the picture shows, with the entity running the action as the actor. A picture with no such entity left doesn't count. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only entities that pass this are used. |
| `limit` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The most entities to use from each picture, nearest the camera first. `0` uses all of them. |
| `block_action` | [Block Action Type](/docs/datapack/block-actions) | _optional_ | Runs on the block at `at`. |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | The picture only counts when the block at `at` passes this. |
| `at` | [String](/docs/datapack/data-types/string) | `"center"` | The block for `block_action`: `center` is the block the camera pointed at, `camera` the spot it was taken from, and `subject` where the entity nearest the camera stood. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity once for each picture that counts. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | Runs once on the item in `slot` when any picture counted. |
| `fail_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity when no picture counted. |
| `same_dimension` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Only uses pictures taken in the entity's dimension, and entities that are in it now. |
| `update_image` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Takes the picture again from the same spot afterwards, so it shows the place as it is now. See [apoli:update_picture](/docs/compat/exposure/update_picture). |
| `update_delay` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `5` | Ticks to wait before `update_image` takes the picture again. |

A picture counts unless something it needs is missing. With `all`, an entity in several pictures is only used once. While the actions run, `picture_x`, `picture_y` and `picture_z` hold the position `at` names, and `picture_subjects` the number of entities used.

## Examples

```json
"entity_action": {
  "type": "apoli:picture_action",
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:apply_effect", "effect": { "effect": "minecraft:slowness", "duration": 200, "amplifier": 2 } }
  },
  "item_action": { "type": "apoli:consume", "amount": 1 },
  "fail_action": { "type": "apoli:execute_command", "command": "title @s actionbar \"Nobody here anymore\"" }
}
```

This slows down everyone in the held photograph and uses it up, or says so when none of them can be found.
