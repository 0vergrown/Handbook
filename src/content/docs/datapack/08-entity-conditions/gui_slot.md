---
title: "GUI Slot (Entity Condition Type)"
description: "Counts the items in a named slot of the player's open apoli:gui menu."
navigation_title: "GUI Slot"
---

Counts the items in a named slot of the player's open [apoli:gui](/docs/datapack/powers/gui) menu and compares the count.

Type ID: `apoli:gui_slot`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [String](/docs/datapack/data-types/string) | _required_ | The `id` of a [slot](/docs/datapack/data-types/gui-slot) or [slot grid](/docs/datapack/data-types/gui-slot-grid). A grid's `id` counts every cell, and `<id>[row,column]` one. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only items that pass this are counted. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | `>=` | How the count is compared with `compare_to`. |
| `compare_to` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `1` | The count to compare with. |

The count adds up the stack sizes, so a slot holding 16 arrows counts as 16. The condition fails when the player has no GUI menu open. To check slots while the menu is closed, use [apoli:item_in_gui](/docs/datapack/entity-conditions/item_in_gui).

## Examples

```json
"condition": {
  "type": "apoli:gui_slot",
  "slot": "fuel",
  "item_condition": { "type": "apoli:ingredient", "ingredient": { "item": "minecraft:coal" } },
  "compare_to": 8
}
```

This passes while the `fuel` slots hold at least 8 coal.
