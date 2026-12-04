---
title: "GUI Tooltip (Data Type)"
description: "An invisible area in an apoli:gui menu that shows a tooltip while the mouse is over it."
navigation_title: "GUI Tooltip"
---

An invisible area in an [apoli:gui](/docs/datapack/powers/gui) menu that shows its `tooltip` while the mouse is over it. Every other element takes a `tooltip` too, so this one is for parts of the menu that aren't elements, such as a picture painted into the background.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:tooltip`. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the area is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the area from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `16` | The width of the area in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `16` | The height of the area in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the area is sized as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the area shows nothing. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

## Examples

```json
{
  "type": "apoli:tooltip",
  "x": 120,
  "y": 10,
  "width": 40,
  "height": 40,
  "tooltip": [
    { "text": "Furnace core", "color": "gold" },
    { "text": "Heat: $(resource(example:heat))", "color": "gray" }
  ]
}
```

Holding the mouse over that corner of the menu shows two lines, the second with the player's current heat.
