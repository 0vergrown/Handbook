---
title: "GUI Slot Action (Entity Action Type)"
description: "Runs an item action on the items in a named slot of the player's open apoli:gui menu."
navigation_title: "GUI Slot Action"
---

Runs an item action on the items in a named slot of the player's open [apoli:gui](/docs/datapack/powers/gui) menu.

Type ID: `apoli:gui_slot_action`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [String](/docs/datapack/data-types/string) | _required_ | The `id` of a [slot](/docs/datapack/data-types/gui-slot) or [slot grid](/docs/datapack/data-types/gui-slot-grid). A grid's `id` runs the action on every cell, and `<id>[row,column]` on one. |
| `item_action` | [Item Action Type](/docs/datapack/item-actions) | _required_ | The action to run on the item in each slot, with the player as the holder. |

The action does nothing when the entity isn't a player or has no GUI menu open.

## Examples

```json
"entity_action": {
  "type": "apoli:gui_slot_action",
  "slot": "whetstone",
  "item_action": { "type": "apoli:damage", "amount": 5, "ignore_unbreaking": true }
}
```

This wears the item in the `whetstone` slot down by 5 durability, whatever its Unbreaking level.
