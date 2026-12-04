---
title: "GUI Slot Grid (Data Type)"
description: "A grid of item slots in an apoli:gui menu, with a shape cut from its cells."
navigation_title: "GUI Slot Grid"
---

A grid of item slots in an [apoli:gui](/docs/datapack/powers/gui) menu. It saves listing slots one by one, its shape can be cut from the grid with `visible`, and [apoli:gui_craft](/docs/datapack/entity-actions/gui_craft) reads it as a crafting grid. Every cell is a [slot](/docs/datapack/data-types/gui-slot) and takes the same slot fields.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:slot_grid`. |
| `rows` | [Integer](/docs/datapack/data-types/integer) | _required_ | The number of rows, from 1 to 32. |
| `columns` | [Integer](/docs/datapack/data-types/integer) | _required_ | The number of columns, from 1 to 32. |
| `visible` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _every cell_ | The cells that have a slot, written `"row,column"` and counted from 1. Either part can be a range, so `"1-3,2"` is the middle column of three rows. |
| `trim` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Shrinks the grid to the cells in `visible` plus one cell around them, so the slots sit where they would in the full grid without the empty space around it. |
| `cell_size` | [Integer](/docs/datapack/data-types/integer) | `18` | The size of each cell in GUI pixels, from 16 to 256. The slot sits in the middle of its cell. |
| `id` | [String](/docs/datapack/data-types/string) | _optional_ | The name of the grid. It names every cell as a whole, and each cell on its own as `<id>[row,column]`, such as `"forge[1,2]"`. |
| `mode` | [String](/docs/datapack/data-types/string) | `"input"` | The [slot mode](/docs/datapack/data-types/gui-slot) of every cell. |
| `item_condition` | [Item Condition Type](/docs/datapack/item-conditions) | _optional_ | Only items that pass this can be put in the cells. |
| `max_stack` | [Integer](/docs/datapack/data-types/integer) | _optional_ | The most items each cell holds. |
| `item` | [Item Stack](/docs/datapack/data-types/item-stack) | _optional_ | The item each `display` cell shows. |
| `background` | [Boolean](/docs/datapack/data-types/boolean) | _the menu's `show_vanilla_background`_ | Whether a slot frame is drawn behind each cell. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the grid is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). The grid's size is its columns and rows times `cell_size`. |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the grid from the menu's box and `screen` from the whole screen. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, every cell is hidden and can't be clicked. The items stay in them. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

Two slots in one menu can't share an `id`, and a menu that repeats one fails to load.

## Examples

```json
{
  "type": "apoli:slot_grid",
  "id": "table",
  "rows": 3,
  "columns": 3,
  "x": 29,
  "y": 16
}
```

This places a 3 by 3 grid that [apoli:gui_craft](/docs/datapack/entity-actions/gui_craft) can craft from with `"input": "table"`.

```json
{
  "type": "apoli:slot_grid",
  "id": "cross",
  "rows": 3,
  "columns": 3,
  "visible": ["2,1-3", "1,2", "3,2"],
  "x": 29,
  "y": 16
}
```

This places five slots in the shape of a plus sign.
