---
title: "Modify GUI Slot (Entity Action Type)"
description: "Sets, adds, takes or clears the items in a named slot of the player's open apoli:gui menu."
navigation_title: "Modify GUI Slot"
---

Changes the items in a named slot of the player's open [apoli:gui](/docs/datapack/powers/gui) menu: it can set them, add to them, take some away or clear them.

Type ID: `apoli:modify_gui_slot`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `slot` | [String](/docs/datapack/data-types/string) | _required_ | The `id` of a [slot](/docs/datapack/data-types/gui-slot) or [slot grid](/docs/datapack/data-types/gui-slot-grid). A grid's `id` works on all of its cells, and `<id>[row,column]` on one. |
| `operation` | [String](/docs/datapack/data-types/string) | _required_ | What to do, from the table below. |
| `item` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | The item to set or add. `set` and `add` need it. For `consume`, only items like this one are taken. |
| `count` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | _the count of `item`, or `1` for `consume`_ | How many items to set, add or take. |

| `operation` | What it does |
| --- | --- |
| `set` | Puts `count` of the item in every slot, replacing what was there. |
| `add` | Adds `count` of the item, filling stacks that match first and then empty slots. Nothing is added when there isn't room for all of it. |
| `consume` | Takes `count` items from the slots, only items like `item` when it's set. Nothing is taken when there aren't enough. |
| `clear` | Empties every slot. |

The action does nothing when the entity isn't a player or has no GUI menu open. It works on `display` and `output` slots too, which players can't fill themselves.

## Examples

```json
"entity_action": {
  "type": "apoli:modify_gui_slot",
  "slot": "fuel",
  "operation": "consume",
  "item": { "id": "minecraft:coal" },
  "count": 1
}
```

This burns one coal from the `fuel` slots, and takes nothing if they hold no coal.

```json
"entity_action": {
  "type": "apoli:modify_gui_slot",
  "slot": "reward",
  "operation": "add",
  "item": { "id": "minecraft:emerald", "count": 3 }
}
```

This puts three emeralds in the `reward` slot, as long as all three fit.
