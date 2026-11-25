---
title: "GUI Button (Data Type)"
description: "A button in an apoli:gui menu that runs entity actions when it is pressed, held and let go."
navigation_title: "GUI Button"
---

A button in an [apoli:gui](/docs/datapack/powers/gui) menu. Its actions run on the server for the player using the menu: one when it is pressed, one every tick while it is held down, and one when it is let go.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:button`. |
| `texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The PNG to draw, stretched to the button's size. Without it, the button looks like a vanilla button. |
| `hover_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while the mouse is over the button. Falls back to `texture_location`. |
| `pressed_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while the button is held down. Falls back to `hover_texture_location`, then `texture_location`. |
| `disabled_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while `press_condition` fails. Falls back to `texture_location`. |
| `text` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The label drawn in the middle of the button. |
| `action_on_press` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs once when the button is pressed. |
| `action_while_pressed` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs every tick while the button is held down, starting on the tick it is pressed. |
| `action_on_release` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs once when the button is let go, wherever the mouse is. |
| `press_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the button is grayed out and can't be pressed. If it starts failing while the button is held, the button is let go and `action_on_release` runs. |
| `x` | [Integer](/docs/datapack/data-types/integer) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the button is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `width` | [Integer](/docs/datapack/data-types/integer) | `80` | The button's width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) | `20` | The button's height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the button and its label are drawn as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the button is hidden and can't be pressed. |

The three texture fields other than `texture_location` only apply when `texture_location` is set. Closing the menu while a button is held lets it go, so `action_on_release` still runs.

## Examples

```json
{
	"type": "apoli:button",
	"text": "Charge",
	"x": 8,
	"y": 40,
	"action_while_pressed": {
		"type": "apoli:change_resource",
		"resource": "example:charge",
		"change": 1,
		"operation": "add"
	},
	"action_on_release": {
		"type": "apoli:execute_command",
		"command": "playsound minecraft:block.beacon.activate player @s"
	},
	"press_condition": {
		"type": "apoli:resource",
		"resource": "example:charge",
		"comparison": "<",
		"compare_to": 100
	}
}
```

This adds a vanilla-looking button that fills the `example:charge` resource by 1 every tick it is held and plays a sound when it is let go. It grays out once the resource reaches 100.
