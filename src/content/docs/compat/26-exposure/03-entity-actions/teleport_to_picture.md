---
title: "Teleport To Picture (Entity Action Type)"
description: "Teleports the entity to the place a held Exposure picture shows."
navigation_title: "Teleport To Picture"
---

Teleports the entity to the place a held picture shows, even across dimensions.

Type ID: `apoli:teleport_to_picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | `"weapon.mainhand"` | The slot of the picture, which can be a photograph, stacked photographs or developed film. |
| `index` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Which picture to use in stacked photographs or developed film, counted from `0`. On film, `0` is the newest frame. |
| `to` | [String](/docs/datapack/data-types/string) | `"center"` | Where to go, from the table below. |
| `turn` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Turns the entity to face the way the camera faced. |
| `safe` | [Boolean](/docs/datapack/data-types/boolean) | `true` | When the spot is blocked, in liquid or has no floor, moves to the closest free spot within 3 blocks instead, and fails when there isn't one. |
| `max_distance` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _optional_ | Fails when the spot is farther than this, or in another dimension. |
| `before_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity just before it's moved, with `picture_x`, `picture_y` and `picture_z` set to the spot. It doesn't run when [apoli:prevent_teleport](/docs/datapack/powers/prevent_teleport) stops the teleport. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | Runs on the picture item after the teleport. |
| `success_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity after the teleport. |
| `fail_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity when there's no picture or spot, or the teleport fails. |

| `to` | Goes to |
| --- | --- |
| `center` | Beside the block the camera pointed at, on the side the camera saw. |
| `camera` | The spot the picture was taken from. |
| `subject` | Where the entity nearest the camera stood. |
| `current_subject` | Where the entity nearest the camera is now, skipping the one teleporting. It can be in another dimension. |

## Examples

```json
"entity_action": {
  "type": "apoli:teleport_to_picture",
  "to": "camera",
  "item_action": { "type": "apoli:consume", "amount": 1 }
}
```

This takes the entity to where the held photograph was taken and uses the photograph up.

```json
"entity_action": {
  "type": "apoli:teleport_to_picture",
  "to": "current_subject",
  "max_distance": 500
}
```

This takes the entity to whoever is in the photograph, as long as they're within 500 blocks.
