---
title: "GUI Image (Data Type)"
description: "A picture in an apoli:gui menu, optionally drawn as a progress bar that fills with an expression."
navigation_title: "GUI Image"
---

A picture drawn in an [apoli:gui](/docs/datapack/powers/gui) menu. The texture is stretched to the element's size, and `progress` can show only part of it, like the arrow in a furnace.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:image`. |
| `texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The PNG to draw, such as `minecraft:textures/block/ice.png`. Without `texture_width` and `texture_height`, the whole file is stretched to `width` by `height`. |
| `progress` | [Expression](/docs/datapack/data-types/expression) | _optional_ | How much of the image is shown, from `0` to `1`, worked out on the server every tick for the player who has the menu open. Values outside that range are clamped. Without it, the whole image is drawn. |
| `u` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The left edge of the part of the texture to draw, in pixels of the texture. |
| `v` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The top edge of the part of the texture to draw, in pixels of the texture. |
| `texture_width` | [Integer](/docs/datapack/data-types/integer) | _the element's `width`_ | The width of the whole texture file. Set it with `texture_height` to draw a `width` by `height` piece of a larger sheet, starting at `u` and `v`. |
| `texture_height` | [Integer](/docs/datapack/data-types/integer) | _the element's `height`_ | The height of the whole texture file. |
| `red`, `green`, `blue`, `alpha` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `1` | Multiply each color channel of the image, so an expression can tint it or fade it out. |
| `progress_invert` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Counts `progress` the other way, so `0` shows the whole image and `1` shows none of it. |
| `progress_direction` | [String](/docs/datapack/data-types/string) | `"right"` | Which way the image fills as `progress` grows: `right`, `left`, `up` or `down`. `horizontal` is the same as `right`, and `vertical` is the same as `up`. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the element is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the image from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `16` | The drawn width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `16` | The drawn height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the image is drawn as if the player's GUI scale were this number, so it keeps the same size on screen at every scale. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails for the player, the image is hidden. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

## Examples

```json
{
	"type": "apoli:image",
	"texture_location": "example:textures/gui/arrow.png",
	"anchor": "center",
	"width": 24,
	"height": 16,
	"progress": "example:smelt_progress / example:smelt_progress_max"
}
```

This draws an arrow in the middle of the menu that fills from left to right as the `example:smelt_progress` resource climbs toward its maximum.
