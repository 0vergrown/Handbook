---
title: "Refill Ammo (Item Action Type)"
description: "Loads rounds into a gun item."
navigation_title: "Refill Ammo"
---

Loads rounds into a gun item, without using ammo from the inventory. It never loads past the magazine's size, and items that aren't guns are left alone.

Type ID: `apoli:refill_ammo`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `amount` | [Integer](/docs/datapack/data-types/integer) | _fills the magazine_ | How many rounds to load, at least 1. |

For Point Blank the rounds go into the selected fire mode, and a gun with unlimited ammo is left alone. To load the gun an entity holds, use the [entity action](/docs/compat/guns/refill_ammo).

## Examples

```json
"item_action": {
  "type": "apoli:refill_ammo"
}
```

This fills the gun's magazine.
