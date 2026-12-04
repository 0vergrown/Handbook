---
title: "GUI Slider (Data Type)"
description: "A draggable slider in an apoli:gui menu whose value reaches actions, conditions, expressions and commands."
navigation_title: "GUI Slider"
---

A slider in an [apoli:gui](/docs/datapack/powers/gui) menu. Dragging it changes a number between `min` and `max`, runs `action_on_slide` on the server each time the number changes, and lets [apoli:slider](/docs/datapack/entity-conditions/slider) test the number later.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:slider`. |
| `id` | [String](/docs/datapack/data-types/string) | `""` | The name [apoli:slider](/docs/datapack/entity-conditions/slider) uses to read this slider. Give every slider in a menu a different one. |
| `min` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0` | The value at the left end. |
| `max` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `100` | The value at the right end. |
| `step` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `1` | The value snaps to `min` plus a multiple of this. `0` lets it take any value in between. |
| `start_value` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _the value of `min`_ | The value before the player has moved the slider, and every time the menu opens when its `memory` is off. |
| `text` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The label drawn in the middle of the slider. `$(slider)` in it is replaced with the current value. |
| `text_color` | [String](/docs/datapack/data-types/string) | `"#FFFFFF"` | The color of the label. A hex string such as `"#FFD700"`, or `"#FFFFFF80"` with alpha last. The other spellings [particle colors](/docs/datapack/data-types/custom-particle) take work too. |
| `action_on_slide` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs each time the value changes while the slider is dragged. |
| `action_on_release` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs once when the player lets go of the slider. |
| `slide_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the slider is grayed out and can't be moved. |
| `background_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The PNG drawn as the slider's track, stretched to its size. Without it, the slider looks like a vanilla slider. |
| `slider_texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The PNG drawn as the handle. Without it, the handle looks like a vanilla slider handle. |
| `slider_width` | [Integer](/docs/datapack/data-types/integer) | `8` | The handle's width in GUI pixels. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the slider is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the slider from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `150` | The slider's width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `20` | The slider's height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the slider and its label are drawn as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the slider is hidden and can't be moved. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

## Using the value

Inside `action_on_slide` and `action_on_release`, the value is available in two places:

- `slider` is a variable in every [Expression](/docs/datapack/data-types/expression), so `{"type": "apoli:change_resource", "resource": "example:volume", "change": "slider", "operation": "set"}` copies the value into a resource.
- `$(slider)` in the `command` of [apoli:execute_command](/docs/datapack/entity-actions/execute_command) is replaced with the value, without an `arguments` object.

Outside the menu, [apoli:slider](/docs/datapack/entity-conditions/slider) compares the value. When the menu's `memory` is on, the value is saved and that condition keeps reading it after the menu closes.

## Examples

```json
{
	"type": "apoli:slider",
	"id": "volume",
	"anchor": "center",
	"width": 120,
	"start_value": 50,
	"text": "Volume: $(slider)",
	"action_on_slide": {
		"type": "apoli:change_resource",
		"resource": "example:volume",
		"change": "slider",
		"operation": "set"
	}
}
```

This puts a 0 to 100 slider in the middle of the menu and copies its value into the `example:volume` resource every time it moves.
