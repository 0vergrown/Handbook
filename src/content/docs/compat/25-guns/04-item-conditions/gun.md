---
title: "Gun (Item Condition Type)"
description: "Checks whether an item is a gun."
navigation_title: "Gun"
---

Checks whether the item is a gun from Point Blank or TACZ, and optionally which one.

Type ID: `apoli:gun`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |

## Examples

```json
{
  "type": "apoli:equipped_item",
  "equipment_slot": "mainhand",
  "item_condition": { "type": "apoli:gun" }
}
```

As an entity condition, this passes while the entity holds any gun.

```json
{
  "type": "apoli:gun",
  "gun": "pointblank:glock17"
}
```

This passes only for the Glock 17.
