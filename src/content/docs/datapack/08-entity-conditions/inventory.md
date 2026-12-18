---
title: "Inventory (Entity Condition Type)"
description: "Counts the items or stacks in the entity's inventory, or a power's inventory, that pass a condition, and compares the count."
navigation_title: "Inventory"
aliases: ["item_in_gui"]
---

Counts the items in the entity's inventory, an [inventory power](/docs/datapack/powers/inventory)'s container, a [GUI power](/docs/datapack/powers/gui)'s slots, or a mix, that pass an item condition, and compares the count with a number.

For an entity that isn't a player, its inventory is its equipment (both hands and the armour slots) plus the items it carries if it is a mob that carries any, such as a villager, an allay or a piglin. Named slots such as `weapon.mainhand` or `horse.saddle` read the same slots the `/item` command does, the same as in [apoli:inventory_action](/docs/datapack/entity-actions/inventory_action#entities-that-arent-players).

For a player, the count also includes the item held on the mouse cursor while a screen is open and the 2×2 crafting grid of the inventory screen, so an item being moved around the inventory still counts. Name them in `slot` or `slots` as `player.cursor` and `player.crafting.0` to `player.crafting.3`.

Type ID: `apoli:inventory` (also `apoli:item_in_gui`)

`apoli:item_in_gui` is this condition with `inventory_types` set to `"power"`, written for [apoli:gui](/docs/datapack/powers/gui) menus.

> [!NOTE]
> Including `"power"` in `inventory_types` counts items in the [apoli:inventory](/docs/datapack/powers/inventory) power named by the `power` field. That container is read on the server only, because its contents aren't synced to clients. Address its slots with the `container.N` form of Item Slot instead of named slots.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `inventory_types` | [Inventory Type](/docs/datapack/data-types/inventory-type) or Array of them | `["inventory"]` | Whether to count items in the entity's inventory, in the inventories of its powers, or both. A single value works the same as a list of one. |
| `process_mode` | [Process Mode](/docs/datapack/data-types/process-mode) | `"items"` | Whether individual items or whole stacks are counted. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only items that pass this condition are counted. |
| `slots` | Array of [Item Slot](/docs/datapack/data-types/item-slot) | _optional_ | Only the items in these slots are checked. |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | _optional_ | Only the item in this slot is checked. |
| `power` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | When `inventory_types` includes `"power"`, the inventory power or GUI power whose items are checked. A GUI power can also be named by the `id` set on it. `gui` is another name for this field. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | `">"` | How the count is compared with `compare_to`. |
| `compare_to` | [Integer](/docs/datapack/data-types/integer) | `0` | The number the count is compared with. |

> [!NOTE]
> A `slot` or `slots` entry that isn't a slot name stops the power from loading, and the log names the entry.

## Examples

```json
"condition": {
    "type": "apoli:inventory",
    "process_mode": "stacks",
    "comparison": ">=",
    "compare_to": 10
}
```

This checks whether 10 or more slots of the entity's inventory hold any item.

```json
"condition": {
    "type": "apoli:inventory",
    "process_mode": "items",
    "item_condition": {
        "type": "apoli:ingredient",
        "ingredient": {
            "tag": "minecraft:flowers"
        }
    },
    "comparison": "<",
    "compare_to": 16
}
```

This checks whether the entity has 15 or fewer items from the `#minecraft:flowers` item tag (`data/minecraft/tags/items/flowers.json`) in its inventory.

```json
"condition": {
    "type": "apoli:inventory",
    "slot": "weapon.mainhand",
    "item_condition": {
        "type": "apoli:ingredient",
        "ingredient": {
            "item": "minecraft:iron_sword"
        }
    }
}
```

This passes while the entity, a player or a mob, holds an iron sword in its main hand.

```json
"condition": {
    "type": "apoli:inventory",
    "process_mode": "stacks",
    "comparison": "==",
    "compare_to": 0,
    "item_condition": {
        "type": "apoli:ingredient",
        "ingredient": {
            "item": "minecraft:iron_sword"
        }
    }
}
```

This passes while the player has no iron sword at all. A sword held on the cursor still counts, so a power that hands out a new sword under this condition doesn't give a second one while the player is moving the first.
