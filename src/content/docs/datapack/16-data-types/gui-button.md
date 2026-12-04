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
| `texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The PNG to draw, stretched to the button's size unless `texture_width` or `texture_height` is set. Without it, the button looks like a vanilla button. |
| `hover_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while the mouse is over the button or the button has keyboard focus. Falls back to `texture_location`. |
| `pressed_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while the button is held down. Falls back to `hover_texture_location`, then `texture_location`. |
| `disabled_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Drawn while `press_condition` fails. Falls back to `texture_location`. |
| `text` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The label drawn in the middle of the button. |
| `text_color` | [String](/docs/datapack/data-types/string) | `"#FFFFFF"` | The color of the label. A hex string such as `"#FFD700"`, or `"#FFFFFF80"` with alpha last. The other spellings [particle colors](/docs/datapack/data-types/custom-particle) take work too. |
| `hover_text_color` | [String](/docs/datapack/data-types/string) | _optional_ | The color of the label while the button is hovered, has keyboard focus or is held down. Without it, the label keeps `text_color`. |
| `disabled_text_color` | [String](/docs/datapack/data-types/string) | `"#A0A0A0"` | The color of the label while `press_condition` fails. |
| `text_shadow` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the label is drawn with a shadow. |
| `text_align` | [String](/docs/datapack/data-types/string) | `"center"` | Where the label sits across the button: `left`, `center` or `right`. |
| `text_x` | [Integer](/docs/datapack/data-types/integer) | `0` | Moves the label this many pixels to the right of where `text_align` puts it. A negative number moves it left. |
| `text_y` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The label's distance from the top of the button, in pixels. Without it, the label is centered from top to bottom. |
| `texture_width` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The width of the texture files, in pixels. When this or `texture_height` is set, the textures are drawn at that size from the button's top-left corner and cut off where the button ends, instead of being stretched. The one that isn't set takes the button's size. |
| `texture_height` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The height of the texture files, in pixels, used the same way as `texture_width`. |
| `cooldown` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Ticks after a press before the button can be pressed again. |
| `action_on_press` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs once when the button is pressed. |
| `action_while_pressed` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs every tick while the button is held down, starting on the tick it is pressed. |
| `action_on_release` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs once when the button is let go, wherever the mouse is. |
| `press_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the button is grayed out and can't be pressed. If it starts failing while the button is held, the button is let go and `action_on_release` runs. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the button is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the button from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `80` | The button's width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `20` | The button's height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the button and its label are drawn as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the button is hidden and can't be pressed. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

The three texture fields other than `texture_location` only apply when `texture_location` is set. Closing the menu while a button is held lets it go, so `action_on_release` still runs.

Players can also move between buttons with the arrow keys or Tab and press the focused one with Enter or Space. A keyboard press runs `action_on_press` and then `action_on_release` at once, so `action_while_pressed` doesn't run for it.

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

```json
{
	"type": "apoli:button",
	"text": "Walk away",
	"texture_location": "example:textures/gui/blank.png",
	"texture_width": 16,
	"texture_height": 16,
	"text_color": "#A0A0A0",
	"hover_text_color": "#E0E044",
	"text_shadow": false,
	"text_align": "left",
	"relative_to": "screen",
	"x": 25,
	"y": 60,
	"width": 60,
	"height": 9,
	"action_on_press": {
		"type": "apoli:execute_command",
		"command": "say I will think about it."
	}
}
```

With a 16 by 16 texture that is fully transparent, only the label shows. It is gray and turns yellow while the mouse is over it or the player picks it with the keyboard. Because of `"relative_to": "screen"`, it sits 25 pixels from the left edge of the screen and 60 from the top, whatever the size of the menu's box.
