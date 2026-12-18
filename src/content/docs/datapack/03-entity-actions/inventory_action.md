---
title: "Inventory Action (Entity Action Type)"
description: "Goes through the entity's inventory or a power inventory and does one operation on each matching slot: modify, replace or drop."
navigation_title: "Inventory Action"
aliases: ["modify_inventory", "replace_inventory", "drop_inventory", "change_item_in_gui"]
---

Goes through the items in the entity's inventory or in an [apoli:inventory](/docs/datapack/powers/inventory) power, and does one operation on each matching slot. This one action covers Apace's `modify_inventory`, `replace_inventory` and `drop_inventory`, and the `operation` field picks which behaviour you get. It works on players and on every other living entity (see [Entities that aren't players](#entities-that-arent-players)).

Type ID: `apoli:inventory_action`

> [!NOTE]
> `apoli:change_item_in_gui` is also this action, with `inventory_type: power`, for changing the slots of an [apoli:gui](/docs/datapack/powers/gui) menu.

> [!NOTE]
> The three legacy IDs still work and select the matching operation: `apoli:modify_inventory` is `operation: modify`, `apoli:replace_inventory` is `operation: replace` and `apoli:drop_inventory` is `operation: drop`. Both the `apoli:` and `origins:` namespaces resolve, so data packs written for either load unchanged.

## Operations

| `operation` | What happens to each slot | Empty slots |
| --- | --- | --- |
| `modify` (default) | Runs `item_action` on the stack. | skipped |
| `replace` | Swaps the stack for `stack`, then runs `item_action` (if any) on the replacement. | included |
| `drop` | Runs `item_action` (if any) on the stack, then drops it into the world. | skipped |

> [!WARNING]
> `replace` visits empty slots on purpose, so it can put an item into an empty slot. That is how you keep an item pinned in the offhand. It also means a `replace` with no `slot` or `slots` and no `item_condition` fills the entity's whole inventory with `stack`, so always narrow it down.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `operation` | [String](/docs/datapack/data-types/string) | `"modify"` | One of `modify`, `replace` or `drop`, as in the table above. |
| `inventory_type` | [Inventory Type](/docs/datapack/data-types/inventory-type) | `"inventory"` | Whether to go through the entity's own inventory or a power's inventory. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity once, before any slots are visited. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only items that pass this condition are affected. |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | _optional_ | Limits the action to one slot. |
| `slots` | [Array](/docs/datapack/data-types/array) of [Item Slot](/docs/datapack/data-types/item-slot) | _optional_ | Limits the action to these slots. For a `power` inventory, use the `container.N` form (the raw slot index). |
| `power` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The [apoli:inventory](/docs/datapack/powers/inventory) or [apoli:gui](/docs/datapack/powers/gui) power to go through when `inventory_type` is `"power"`. A GUI power can also be named by the `id` set on it. `gui` is another name for this field. |
| `process_mode` | [Process Mode](/docs/datapack/data-types/process-mode) | `"stacks"` | How stacks count toward `limit`. Used by `modify`, while `replace` and `drop` always act once per stack. |
| `limit` | [Integer](/docs/datapack/data-types/integer) | `0` | The most stacks (or items, in `items` mode) to affect. `0` or less means no limit. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _optional_ | What `modify` does, so without it `modify` does nothing. For `replace` and `drop` it is an optional extra step. |
| `stack` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | For `replace` only: the replacement item. |
| `merge_nbt` | [Boolean](/docs/datapack/data-types/boolean) | `false` | For `replace` only: merges the old item's data onto the replacement (the NBT tag on 1.20.1, data components on 1.21.1). |
| `throw_randomly` | [Boolean](/docs/datapack/data-types/boolean) | `false` | For `drop` only: scatters items in random directions, the way a death drop does. |
| `retain_ownership` | [Boolean](/docs/datapack/data-types/boolean) | `true` | For `drop` only: keeps the dropping entity as the item's thrower. |
| `amount` | [Integer](/docs/datapack/data-types/integer) | _optional_ | For `drop` only: splits this many off each matching stack instead of dropping the whole stack. |

> [!NOTE]
> A `slot` or `slots` entry that isn't a slot name drops the whole action, and the log names the entry.

## The cursor and crafting grid

On a player, the item held on the mouse cursor and the 2×2 crafting grid of the inventory screen count as part of the inventory. Without `slot` or `slots`, every operation also goes through whatever they hold, after the rest of the inventory, and they count toward `limit` in that order. Name them as `player.cursor` and `player.crafting.0` to `player.crafting.3` to act on those slots only. Only a `replace` that names one of them puts an item into it while it is empty.

## Entities that aren't players

On a mob, or any living entity that isn't a player, the inventory is its equipment: the main hand, the off hand and the four armour slots, plus the body armour slot on 1.21.1. Mobs that carry items of their own, such as villagers, allays and piglins, add those slots after the equipment.

With `slot` or `slots`, any slot the entity has can be named, the same way the `/item` command names them: `weapon.mainhand`, `armor.head`, `horse.saddle`, `horse.0` or `villager.3`. A slot the entity doesn't have is skipped. `drop` puts the items on the ground at the entity's feet, and `throw_randomly` and `retain_ownership` only change how a player drops them.

## Examples

```json
"entity_action": {
    "type": "apoli:inventory_action",
    "operation": "modify",
    "item_condition": {
        "type": "apoli:armor_value",
        "comparison": ">",
        "compare_to": 0
    },
    "item_action": {
        "type": "apoli:damage",
        "amount": 1,
        "ignore_unbreaking": true
    }
}
```

This slightly damages every item in the entity's inventory that has an armour value.

```json
"entity_action": {
    "type": "apoli:inventory_action",
    "operation": "replace",
    "slot": "weapon.offhand",
    "stack": { "item": "minecraft:barrier" }
}
```

This replaces the entity's offhand item with a barrier, even when the offhand is empty. It is the same as the legacy `apoli:replace_inventory`.

```json
"entity_action": {
    "type": "apoli:drop_inventory",
    "slots": ["hotbar.0", "hotbar.1", "hotbar.2"]
}
```

An example with a legacy ID, which drops the first three hotbar slots. It resolves to `operation: drop`.

```json
"entity_action": {
    "type": "apoli:inventory_action",
    "operation": "modify",
    "inventory_type": "power",
    "power": "example:extra_inventory",
    "item_action": { "type": "apoli:consume" }
}
```

This goes through the stored container of the `example:extra_inventory` [inventory power](/docs/datapack/powers/inventory) and consumes one of each item. Power inventory slots are addressed as `container.N`, such as `"slots": ["container.0", "container.1"]`, and this only runs on the server.

```json
"bientity_action": {
    "type": "apoli:target_action",
    "action": {
        "type": "apoli:inventory_action",
        "operation": "drop",
        "slot": "weapon.mainhand"
    }
}
```

This knocks the weapon out of the target's main hand, whether the target is a player or a mob, and drops it on the ground.
