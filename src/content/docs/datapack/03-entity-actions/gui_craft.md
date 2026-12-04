---
title: "GUI Craft (Entity Action Type)"
description: "Crafts, smelts or cuts from named slots of the player's open apoli:gui menu using the game's recipes."
navigation_title: "GUI Craft"
---

Makes something from the items in named slots of the player's open [apoli:gui](/docs/datapack/powers/gui) menu, using the game's recipes, and puts the result in an output slot. It takes one item from each input slot used, the way a crafting table does, and leftovers such as empty buckets go back into their slot or to the player.

Type ID: `apoli:gui_craft`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `input` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _required_ | The slots to read. One [slot grid](/docs/datapack/data-types/gui-slot-grid) `id` is read as a crafting grid of up to 3 by 3, so shaped recipes work anywhere in it. Otherwise the slots are laid out in a square in the order given. |
| `output` | [String](/docs/datapack/data-types/string) | _required_ | The slot the result goes in. Nothing is crafted when the result doesn't fit there. |
| `recipe_type` | [String](/docs/datapack/data-types/string) | `"crafting"` | Which recipes to use: `crafting`, `smelting`, `blasting`, `smoking`, `campfire_cooking`, `stonecutting` or `smithing`. |
| `recipe` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Only this recipe is used. |

For `smithing`, the first three input slots are the template, the base and the addition. The other types read the first input slot that holds an item. Cooking recipes finish at once, without fuel or cooking time.

The action does nothing when the entity isn't a player, has no GUI menu open, or no recipe matches.

## Examples

```json
"entity_action": {
  "type": "apoli:gui_craft",
  "input": "table",
  "output": "result"
}
```

This crafts from the `table` grid into the `result` slot, like a crafting table.

```json
"entity_action": {
  "type": "apoli:gui_craft",
  "input": "ore",
  "output": "ingot",
  "recipe_type": "blasting"
}
```

This blasts the item in the `ore` slot and puts the result in the `ingot` slot straight away.
