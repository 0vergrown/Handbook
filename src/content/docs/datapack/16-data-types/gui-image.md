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
| `texture_location` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The PNG to draw, such as `minecraft:textures/block/ice.png`. The whole file is stretched to `width` by `height`. |
| `progress` | [Expression](/docs/datapack/data-types/expression) | _optional_ | How much of the image is shown, from `0` to `1`, worked out on the server every tick for the player who has the menu open. Values outside that range are clamped. Without it, the whole image is drawn. |
| `progress_direction` | [String](/docs/datapack/data-types/string) | `"right"` | Which way the image fills as `progress` grows: `right`, `left`, `up` or `down`. `horizontal` is the same as `right`, and `vertical` is the same as `up`. |
| `x` | [Integer](/docs/datapack/data-types/integer) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the element is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `width` | [Integer](/docs/datapack/data-types/integer) | `16` | The drawn width in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) | `16` | The drawn height in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the image is drawn as if the player's GUI scale were this number, so it keeps the same size on screen at every scale. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails for the player, the image is hidden. |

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
