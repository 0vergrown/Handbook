---
title: "Action On Picture Click (Power Type)"
description: "Runs actions on the entity or block the holder clicks in a photograph."
navigation_title: "Action On Picture Click"
---

Runs actions on what the holder clicks while viewing a photograph from their inventory. A click on an entity in the photograph reaches that entity wherever it is now, and a click on the scenery reaches the block shown there, so a photograph can work like a window to the place it shows.

Type ID: `apoli:action_on_picture_click`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs on the clicked entity, with the holder as the actor. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only entities that pass this can be clicked. |
| `block_action` | [Block Action Type](/docs/datapack/block-actions) | _optional_ | Runs on the clicked block. |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | Only blocks that pass this can be clicked. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder after a click that hits something. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only photographs that pass this can be clicked. |
| `button` | [String](/docs/datapack/data-types/string) | `"left"` | The mouse button: `left`, `right` or `middle`. |
| `range` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `100` | How far from the camera a clicked entity or block can be, up to 256 blocks. |
| `same_dimension` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Only reaches entities and blocks in the holder's dimension. |
| `outline` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Outlines the entities in the photograph that are within `range`. |
| `close` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Closes the photograph after a click that hits something. |
| `cooldown` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Ticks before the power works again. |
| `hud_render` | [HUD Render](/docs/datapack/data-types/hud-render) | _optional_ | Shows the cooldown on the HUD. |
| `update_image` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Takes the picture again from the same spot afterwards, so it shows the place as it is now. See [apoli:update_picture](/docs/compat/exposure/update_picture). |
| `update_delay` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `5` | Ticks to wait before `update_image` takes the picture again. |

With any bi-entity field set, a click looks for an entity first: one whose box in the photograph holds the click point, within `range` and not behind a wall. When there's none, or when only block fields are set, the click follows the line through that point of the photograph to the first block. A power with neither only runs `entity_action`, on any click. While the actions run, `picture_x`, `picture_y` and `picture_z` hold the position of the clicked entity or block.

> [!NOTE]
> Blocks are only reached in loaded chunks, and entities only while they're loaded somewhere on the server.

## Examples

```json
{
  "type": "apoli:action_on_picture_click",
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:damage", "amount": 4, "damage_type": "minecraft:magic" }
  },
  "cooldown": 100,
  "hud_render": { "should_render": true }
}
```

Clicking an entity in a photograph hurts it wherever it is now, once every five seconds.

```json
{
  "type": "apoli:action_on_picture_click",
  "button": "right",
  "block_action": { "type": "apoli:set_block", "block": "minecraft:glass" },
  "block_condition": { "type": "apoli:block", "block": "minecraft:stone" },
  "update_image": true
}
```

Right-clicking stone in a photograph turns that block into glass, and the photograph then shows the change.
