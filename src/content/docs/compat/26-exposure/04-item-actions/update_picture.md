---
title: "Update Picture (Item Action Type)"
description: "Takes an Exposure picture again from the same spot so it shows the place as it is now."
navigation_title: "Update Picture"
---

Takes a picture again from the spot and direction it was first taken from, so it shows the place as it is now. Every copy of the picture changes, since copies share one image.

Type ID: `apoli:update_picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `index` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | Which picture to use in stacked photographs or developed film, counted from `0`. On film, `0` is the newest frame. |
| `all` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Updates every picture in the item instead of one. |
| `delay` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `5` | Ticks to wait before taking the picture again. |
| `success_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the item's holder when the new image arrives, once for each picture. |
| `fail_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the item's holder when the item has no picture, or no player is near enough to the spot to draw it. |

## Examples

```json
"item_action": {
  "type": "apoli:update_picture",
  "delay": 20
}
```

This refreshes the photograph a second later.
