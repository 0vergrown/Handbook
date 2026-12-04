---
title: "Gun Ammo (Item Condition Type)"
description: "Checks whether an item is gun ammo."
navigation_title: "Gun Ammo"
---

Checks whether an item is ammo for a gun.

Type ID: `apoli:gun_ammo`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `ammo` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Ammo to match. For Point Blank this is the ammo's item ID, such as `pointblank:ammo9mm`, and for TACZ the ammo ID from its gun pack, such as `tacz:9mm`. Without it, any ammo matches. |

## Examples

```json
"item_condition": {
  "type": "apoli:gun_ammo"
}
```

This passes for any ammo item.
