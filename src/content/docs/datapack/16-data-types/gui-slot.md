---
title: "GUI Slot (Data Type)"
description: "An item slot in an apoli:gui menu, either one players can fill or one they can only take from."
navigation_title: "GUI Slot"
---

An item slot in an [apoli:gui](/docs/datapack/powers/gui) menu. It works like a chest slot: items can be clicked, dragged and shift-clicked in and out, and the server keeps it in sync.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:slot`. |
| `mode` | [String](/docs/datapack/data-types/string) | `"input"` | `input` takes items and gives them back. `output` only gives items back, like the result slot of a furnace, so actions are the only way to put something in it. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only items that pass this condition can be put in the slot, by clicking or by shift-clicking. |
| `x` | [Integer](/docs/datapack/data-types/integer) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the slot is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `width` | [Integer](/docs/datapack/data-types/integer) | `18` | Only used to line the slot up with its anchor. A slot is always 18 by 18 pixels, with the item in the middle 16. |
| `height` | [Integer](/docs/datapack/data-types/integer) | `18` | Only used to line the slot up with its anchor. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | Has no effect on slots. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the slot is hidden and can't be clicked. Its item stays in it. |

The position is the slot's frame. With `show_vanilla_background` on the menu, a vanilla slot frame is drawn there. Otherwise, draw the slot's look with an [image](/docs/datapack/data-types/gui-image) at the same place.

Slots are numbered in the order they appear in `elements`, counting only slots and starting at `0`. That number is the `container.N` slot that [apoli:item_in_gui](/docs/datapack/entity-conditions/item_in_gui) and [apoli:change_item_in_gui](/docs/datapack/entity-actions/change_item_in_gui) use.

## Examples

```json
{
	"type": "apoli:slot",
	"x": 56,
	"y": 34,
	"item_condition": {
		"type": "apoli:ingredient",
		"ingredient": { "tag": "minecraft:coals" }
	}
}
```

This adds a slot that only takes coal and charcoal.

```json
{
	"type": "apoli:slot",
	"mode": "output",
	"x": 116,
	"y": 34
}
```

This adds a slot players can only take items out of. An action such as [apoli:change_item_in_gui](/docs/datapack/entity-actions/change_item_in_gui) fills it.
