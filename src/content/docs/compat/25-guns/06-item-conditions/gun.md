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
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `fire_mode` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | The selected fire modes to match: `semi`, `auto` or `burst`. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _optional_ | Compares the rounds loaded in the gun with `compare_to`. |
| `compare_to` | [Integer](/docs/datapack/data-types/integer) | `0` | The number of rounds to compare with. |
| `attachment` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Attachments the gun must have fitted, all of them, by item ID for Point Blank or attachment ID for TACZ. |
| `attachment_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Kinds of attachment the gun must have fitted, all of them. Point Blank uses `scope`, `muzzle`, `rail`, `underbarrel`, `skin`, `stock` and `magazine`, and TACZ uses `scope`, `muzzle`, `stock`, `grip`, `laser` and `extended_mag`. |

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
