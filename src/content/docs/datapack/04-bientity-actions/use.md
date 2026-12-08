---
title: "Use (Bi-Entity Action Type)"
description: "Makes the actor right-click the target with its held item or a given one."
navigation_title: "Use"
---

Makes the actor right-click the target, the way a player does with the use key. What happens depends on the item and the target: shears shear a sheep, a bucket milks a cow, a brush takes a scute off an armadillo, and an empty hand opens a villager's trading screen. The click runs through the game's own interaction code, so other mods and protection mods handle it like any other click.

Type ID: `apoli:use`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stack` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | The item to click with. It goes in the actor's main hand for the click only, and the actor's own item is back in place afterwards. If the click turns it into a different item, such as a bucket into a milk bucket, the actor gets that item. Without `stack`, the actor clicks with what it holds. |
| `hand` | [Hand](/docs/datapack/data-types/hand) | _optional_ | Only tries this hand. Without it, the main hand goes first and the off hand second, the same order as a real click. Ignored when `stack` is set. |
| `swing_hand` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the actor swings its arm when the click does something. |

## How it behaves

- A player clicks as themselves. Any other actor clicks through a stand-in player that stands at the actor's eyes and holds the actor's items, so a zombie holding shears can shear a sheep. Changes to the actor's held items stay in its hands, and anything else the click hands over drops at the actor's feet. If the click leashes or tames the target, the actor becomes its holder or owner.
- Reach doesn't matter. The world border still applies, and so do the target's own rules, such as a baby villager refusing to trade.
- If neither hand does anything to the target, nothing happens and the item isn't used in the air. The [`apoli:use`](/docs/datapack/entity-actions/use) entity action does that.
- [`apoli:prevent_entity_use`](/docs/datapack/powers/prevent_entity_use) on the actor and [`apoli:prevent_being_used`](/docs/datapack/powers/prevent_being_used) on the target still block the click. [`apoli:action_on_entity_use`](/docs/datapack/powers/action_on_entity_use), [`apoli:action_on_being_used`](/docs/datapack/powers/action_on_being_used) and [`apoli:action_on_item_use`](/docs/datapack/powers/action_on_item_use) don't fire for it, so a power can run this action from its own use trigger without starting a loop.
- An `apoli:use` started while another one is running does nothing.

> [!NOTE]
>
> [`apoli:target_action`](/docs/datapack/bientity-actions/target_action) with `apoli:use` inside runs the entity action of that name on the target, so the target uses its own item in the air. Put `apoli:use` straight into `bientity_action` to have the actor click the target.

## Examples

```json
{
    "type": "apoli:action_on_entity_use",
    "hands": ["main_hand"],
    "item_condition": {
        "type": "apoli:empty"
    },
    "bientity_condition": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:sheep"
        }
    },
    "bientity_action": {
        "type": "apoli:use",
        "stack": {
            "item": "minecraft:shears"
        }
    }
}
```

Right-clicking a sheep with an empty main hand shears it as if the player held shears. The shears only exist for the click, so the player never keeps them.

```json
"entity_action": {
    "type": "apoli:area_of_effect",
    "radius": 4,
    "bientity_condition": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:entity_type",
            "entity_type": "minecraft:armadillo"
        }
    },
    "bientity_action": {
        "type": "apoli:use",
        "stack": {
            "item": "minecraft:brush"
        }
    }
}
```

The entity brushes a scute off every armadillo within 4 blocks. The scutes drop at the armadillos, the way brushing drops them for a player.
