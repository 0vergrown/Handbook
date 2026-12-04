---
title: "GUI Text (Data Type)"
description: "Text drawn in an apoli:gui menu, which can show slider values, typed text and expressions."
navigation_title: "GUI Text"
---

Text drawn in an [apoli:gui](/docs/datapack/powers/gui) menu. It can show live values, such as a slider's position or a number worked out from the player, through [`$(...)` values](/docs/datapack/powers/gui#values-in-text).

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:text`. |
| `text` | [Text Component](/docs/datapack/data-types/text-component) | _required_ | What to draw. |
| `color` | [String](/docs/datapack/data-types/string) | `"#FFFFFF"` | The color of the text. A hex string such as `"#FFD700"`, or `"#FFFFFF80"` with alpha last. The other spellings [particle colors](/docs/datapack/data-types/custom-particle) take work too. |
| `red`, `green`, `blue`, `alpha` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `1` | Multiply each channel of `color`, so an expression can tint the text or fade it out. Text that ends up almost see-through isn't drawn. |
| `scale` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `1` | How large the text is drawn. |
| `shadow` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the text has a drop shadow. |
| `centered` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether each line is centered across `width`. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the text is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the text from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Where long lines wrap, in GUI pixels. `0` never wraps, and the element is as wide as its longest line. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The least height of the element. The lines are centered in it, and it grows when there are more lines than fit. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the text is drawn as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the text is hidden. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

## Examples

```json
{
  "type": "apoli:text",
  "text": { "text": "Mana: $(resource(example:mana)) / 100", "color": "aqua" },
  "anchor": "top",
  "y": 8,
  "centered": true,
  "width": 160
}
```

This shows the player's mana at the top of the menu and keeps it up to date while the menu is open.
