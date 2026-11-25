---
title: "Change Item In Gui (Entity Action Type)"
description: "Modifies, replaces or drops the items in an apoli:gui menu's slots."
navigation_title: "Change Item In Gui"
---

Changes the items in the slots of one of the entity's [apoli:gui](/docs/datapack/powers/gui) menus.

Type ID: `apoli:change_item_in_gui`

> [!NOTE]
> This ID is an alias for [Inventory Action](/docs/datapack/entity-actions/inventory_action) with `inventory_type: power`, and `gui` is another name for that action's `power` field. See that page for the full field list, including `operation`. `gui` takes the GUI power's ID or the `id` set on it, and slots are addressed as `container.N`, counting the menu's slot elements from `0`. An open menu changes on screen at once.

```json
"entity_action": {
	"type": "apoli:change_item_in_gui",
	"gui": "example:forge",
	"slot": "container.1",
	"operation": "replace",
	"stack": { "id": "minecraft:iron_sword" }
}
```

This puts an iron sword in the second slot of the `example:forge` menu. It is the same as `{ "type": "apoli:inventory_action", "inventory_type": "power", "power": "example:forge", "slot": "container.1", "operation": "replace", "stack": ... }`.
