---
title: "Close GUI (Entity Action Type)"
description: "Closes the apoli:gui menu the player has open."
navigation_title: "Close GUI"
---

Closes the [apoli:gui](/docs/datapack/powers/gui) menu the player has open, including one with `closeable` set to `false`. Nothing happens when the player has no GUI menu open, or when the open one isn't the menu `gui` names.

Type ID: `apoli:close_gui`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gui` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Only this menu is closed, by the GUI power's ID or its `id`. Without it, any GUI menu is. `power` is accepted as an alias. |

The server closes the menu on the player's next tick, the same way it does when the power's condition stops passing. Until then the menu ignores its buttons, sliders, text boxes and slots, so a quick second click can't run a choice twice.

## Examples

```json
"action_on_press": {
	"type": "apoli:and",
	"actions": [
		{
			"type": "apoli:execute_command",
			"command": "tag @s add chose_left"
		},
		{
			"type": "apoli:close_gui",
			"gui": "example:crossroads"
		}
	]
}
```

This is a button in the `example:crossroads` menu. It tags the player and then closes the menu, which is how a menu with `closeable` set to `false` lets the player out.
