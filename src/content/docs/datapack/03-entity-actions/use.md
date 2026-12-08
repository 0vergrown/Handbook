---
title: "Use (Entity Action Type)"
description: "Makes the entity use its held item or a given one, as if right-clicking at nothing."
navigation_title: "Use"
---

Makes the entity use an item in the air, the way a player right-clicks while looking at nothing. A snowball gets thrown, a bucket scoops up the water in front of the entity, and food or a potion starts being eaten or drunk.

Type ID: `apoli:use`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `stack` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | The item to use. It goes in the entity's main hand for the use only, and the entity's own item is back in place afterwards. If using it turns it into a different item, such as a bucket into a water bucket, the entity gets that item. Without `stack`, the entity uses what it holds. |
| `hand` | [Hand](/docs/datapack/data-types/hand) | _optional_ | Only tries this hand. Without it, the main hand goes first and the off hand second, the same order as a real click. Ignored when `stack` is set. |
| `swing_hand` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the entity swings its arm when the item does something. |

## How it behaves

- A player uses the item as themselves. Any other entity uses it through a stand-in player at its eyes, looking where the entity looks. Changes to the items it holds stay in its hands, and anything else the use hands over drops at the entity's feet.
- A mob that uses food or a potion from its own hands eats or drinks it itself, so a zombie holding an apple eats the apple.
- Items that need the use key held down, such as bows, shields and spyglasses, only work for players. The stand-in lets go straight away.
- [`apoli:prevent_item_use`](/docs/datapack/powers/prevent_item_use) still blocks the use. [`apoli:action_on_item_use`](/docs/datapack/powers/action_on_item_use) doesn't fire for it, so a power can run this action from that trigger without starting a loop.
- An `apoli:use` started while another one is running does nothing.

> [!NOTE]
> Projectiles a non-player entity throws this way belong to the stand-in player. Kills aren't credited to the entity, and an ender pearl teleports nobody.

> [!TIP]
> To use whatever the entity is looking at, run [`apoli:raycast`](/docs/datapack/entity-actions/raycast) with the [bi-entity](/docs/datapack/bientity-actions/use) and [block](/docs/datapack/block-actions/use) actions of the same name.

## Examples

```json
"entity_action": {
    "type": "apoli:use",
    "stack": {
        "item": "minecraft:snowball"
    }
}
```

The entity throws a snowball without needing one in its hands.

```json
"entity_action": {
    "type": "apoli:use",
    "stack": {
        "item": "minecraft:bucket"
    }
}
```

The entity scoops up the water or lava source it is looking at and gets the filled bucket. With no liquid in reach, nothing happens.
