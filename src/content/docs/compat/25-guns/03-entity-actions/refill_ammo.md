---
title: "Refill Ammo (Entity Action Type)"
description: "Loads rounds into the gun the entity holds."
navigation_title: "Refill Ammo"
---

Loads rounds into the gun in the entity's main hand, without using ammo from the inventory. It never loads past the magazine's size.

Type ID: `apoli:refill_ammo`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `amount` | [Integer](/docs/datapack/data-types/integer) | _fills the magazine_ | How many rounds to load, at least 1. |

For Point Blank the rounds go into the selected fire mode, and a gun with unlimited ammo is left alone. [apoli:refill_ammo](/docs/compat/guns/refill_ammo_item) as an item action loads a gun anywhere, such as in another slot.

## Examples

```json
"entity_action": {
  "type": "apoli:refill_ammo"
}
```

This fills the magazine of the gun the entity holds.

```json
"entity_action": {
  "type": "apoli:refill_ammo",
  "amount": 5
}
```

This loads up to five rounds.
