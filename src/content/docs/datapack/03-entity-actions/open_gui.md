---
title: "Open Gui (Entity Action Type)"
description: "Opens the menu of one of the entity's apoli:gui powers."
navigation_title: "Open Gui"
---

Opens the menu of one of the player's [apoli:gui](/docs/datapack/powers/gui) powers.

Type ID: `apoli:open_gui`

> [!NOTE]
> This ID is an alias for [Open Station](/docs/datapack/entity-actions/open_station). See that page for the full field list. `power` takes the GUI power's ID or the `id` set on it.

```json
"entity_action": {
	"type": "apoli:open_gui",
	"power": "example:menu"
}
```

This opens the `example:menu` menu for the player who has that GUI power.
