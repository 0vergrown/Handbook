---
title: "Open Station (Entity Action Type)"
description: "Opens a crafting station's screen anywhere, or the menu of one of the entity's station or GUI powers."
navigation_title: "Open Station"
aliases: ["open_gui"]
---

Opens a menu for the player. It is either a crafting station's screen that works away from the block, or the menu of one of the player's station or [apoli:gui](/docs/datapack/powers/gui) powers.

Type ID: `apoli:open_station`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `station` | [String](/docs/datapack/data-types/string) | _optional_ | The station screen to open: `crafting_table`, `stonecutter`, `anvil`, `smithing_table`, `loom`, `grindstone`, `cartography_table` or `enchanting_table`. |
| `power` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | A station power or a GUI power the player has, whose menu opens instead. A GUI power can also be named by the `id` set on it. When this is set, `station` is ignored. |
| `title` | [Text Component](/docs/datapack/data-types/text-component) | _the station's name_ | The title of a `station` screen. A power's menu uses the power's own title. |

The action does nothing for entities that aren't players, or when `power` names a power the player doesn't have or has suppressed. A GUI power also stays closed while its own condition fails.

> [!NOTE]
> `apoli:open_gui` is an alias for this action, so `{"type": "apoli:open_gui", "power": "example:menu"}` reads naturally for GUI powers.

## Examples

```json
"entity_action": {
	"type": "apoli:open_station",
	"station": "crafting_table"
}
```

This opens a crafting table screen wherever the player is.

```json
"entity_action": {
	"type": "apoli:open_gui",
	"power": "example:menu"
}
```

This opens the menu of the player's `example:menu` GUI power, for example from an [apoli:action_on_item_use](/docs/datapack/powers/action_on_item_use) power so an item opens it.
