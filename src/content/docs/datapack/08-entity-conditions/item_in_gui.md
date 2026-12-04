---
title: "Item In GUI (Entity Condition Type)"
description: "Counts the items in an apoli:gui menu's slots that pass a condition, and compares the count."
navigation_title: "Item In GUI"
---

Checks the items in the slots of one of the entity's [apoli:gui](/docs/datapack/powers/gui) menus.

Type ID: `apoli:item_in_gui`

> [!NOTE]
> This ID is an alias for [Inventory](/docs/datapack/entity-conditions/inventory) with `inventory_types` set to `"power"`, and `gui` is another name for that condition's `power` field. See that page for the full field list. `gui` takes the GUI power's ID or the `id` set on it, and slots are addressed as `container.N`, counting the menu's slot elements from `0`.

```json
"condition": {
	"type": "apoli:item_in_gui",
	"gui": "example:forge",
	"slot": "container.0",
	"item_condition": {
		"type": "apoli:ingredient",
		"ingredient": { "item": "minecraft:iron_ingot" }
	}
}
```

This passes when the first slot of the `example:forge` menu holds iron ingots. It is the same as `{ "type": "apoli:inventory", "inventory_types": "power", "power": "example:forge", "slot": "container.0", "item_condition": ... }`.
