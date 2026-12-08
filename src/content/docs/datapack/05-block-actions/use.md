---
title: "Use (Block Action Type)"
description: "Right-clicks the block with an item, the way a player would."
navigation_title: "Use"
---

Right-clicks the block the way a player does. An axe strips a log, a hoe tills dirt, bone meal grows a crop, and an empty hand opens a door or presses a button. The click runs through the game's own block interaction, so protection mods see it and spawn protection applies.

Type ID: `apoli:use`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stack` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | The item to click with. It goes in the actor's main hand for the click only, and the actor's own item is back in place afterwards. If the click turns it into a different item, such as a bucket into a water bucket, the actor gets that item. Without `stack`, the actor clicks with what it holds, or with an empty hand when the action has no actor. |
| `hand` | [Hand](/docs/datapack/data-types/hand) | _optional_ | Only tries this hand. Without it, the main hand goes first and the off hand second, the same order as a real click. Ignored when `stack` is set. |
| `swing_hand` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the actor swings its arm when the click does something. |
| `direction` | [String](/docs/datapack/data-types/string) | _optional_ | The face to click: `down`, `up`, `north`, `south`, `west` or `east`. Without it, the click lands on the action's hit position when it has one, such as the point an [`apoli:raycast`](/docs/datapack/entity-actions/raycast) hit, on the face nearest that point. Otherwise it uses the face toward the actor's eyes, or `up` when there is no actor. |

## How it behaves

- A player clicks as themselves, sneaking or not as they are. Any other actor clicks through a stand-in player that stands at the actor's eyes, holds the actor's items and copies its sneaking. With no actor, the stand-in stands one block out from the clicked face and looks at it.
- Reach doesn't matter. Spawn protection and the world border do.
- When the first hand does nothing, the off hand gets its turn, as with a real click. A click that a protection mod refuses stops there.
- [`apoli:prevent_block_use`](/docs/datapack/powers/prevent_block_use) on the actor still blocks the click. [`apoli:action_on_block_use`](/docs/datapack/powers/action_on_block_use) doesn't fire for it, so a power can run this action from that trigger without starting a loop.
- An `apoli:use` started while another one is running does nothing.

## Examples

```json
{
    "type": "apoli:action_on_block_use",
    "hands": ["main_hand"],
    "item_condition": {
        "type": "apoli:empty"
    },
    "block_condition": {
        "type": "apoli:in_tag",
        "tag": "minecraft:logs"
    },
    "block_action": {
        "type": "apoli:use",
        "stack": {
            "item": "minecraft:iron_axe"
        }
    }
}
```

Right-clicking a log with an empty main hand strips it as if the player held an iron axe. The axe only exists for the click.

```json
"entity_action": {
    "type": "apoli:raycast",
    "distance": 5,
    "entity": false,
    "block_action": {
        "type": "apoli:use",
        "stack": {
            "item": "minecraft:bone_meal"
        }
    }
}
```

The entity uses bone meal on the block it is looking at, up to 5 blocks away, without holding any.

```json
"block_action": {
    "type": "apoli:area_of_effect",
    "radius": 1,
    "block_action": {
        "type": "apoli:use",
        "direction": "up",
        "stack": {
            "item": "minecraft:iron_hoe"
        }
    }
}
```

Tills the 3 by 3 by 3 cube around the block. Only dirt and grass with air above them turn into farmland, so in practice that is the flat layer of ground around it.
