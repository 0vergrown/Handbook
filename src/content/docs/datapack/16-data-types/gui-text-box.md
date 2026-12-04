---
title: "GUI Text Box (Data Type)"
description: "A field in an apoli:gui menu where the player types text that conditions, actions and other elements read."
navigation_title: "GUI Text Box"
---

A field in an [apoli:gui](/docs/datapack/powers/gui) menu that the player types into. The server keeps the text, [apoli:text_box](/docs/datapack/entity-conditions/text_box) checks it, and actions and labels read it as `$(text_box:<id>)`.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:text_box`. |
| `id` | [String](/docs/datapack/data-types/string) | `""` | The name conditions, actions and `$(text_box:<id>)` use to read the text. Give every text box in a menu a different one. |
| `start_text` | [String](/docs/datapack/data-types/string) | `""` | The text the box starts with. |
| `hint` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | Gray text shown while the box is empty. |
| `max_length` | [Integer](/docs/datapack/data-types/integer) | `32` | The most characters the box takes, from 1 to 256. |
| `filter` | [String](/docs/datapack/data-types/string) | _optional_ | A regular expression the whole text must match, such as `"[0-9]*"` for digits only. Typing that doesn't match is refused. |
| `text_color` | [String](/docs/datapack/data-types/string) | `"#FFFFFF"` | The color of the typed text. A hex string such as `"#FFD700"`, or `"#FFFFFF80"` with alpha last. The other spellings [particle colors](/docs/datapack/data-types/custom-particle) take work too. |
| `background` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the box draws the vanilla dark field and border. |
| `action_on_type` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the player each time the text changes. |
| `action_on_submit` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the player when they press Enter in the box. |
| `clear_on_submit` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether the box empties after `action_on_submit` runs. |
| `typing_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the box is grayed out and can't be typed in. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the text box is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the box from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `100` | The box's width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `16` | The box's height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the box is drawn as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the box is hidden and can't be typed in. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

The actions of a text box, and of every other element in the menu, can read the text as the macro argument `$(text_box:<id>)`, such as in the command of [apoli:execute_command](/docs/datapack/entity-actions/execute_command). With the menu's `memory` on, the text is saved with the slots and sliders.

## Examples

```json
{
  "type": "apoli:text_box",
  "id": "nickname",
  "x": 38,
  "y": 20,
  "max_length": 16,
  "filter": "[A-Za-z0-9_]*",
  "hint": { "text": "Pet name" },
  "action_on_submit": {
    "type": "apoli:execute_command",
    "command": "data merge entity @e[type=wolf,limit=1,sort=nearest] {CustomName:'\"$(text_box:nickname)\"'}"
  }
}
```

The player types a name of up to 16 letters, digits and underscores, and pressing Enter gives that name to the nearest wolf.
