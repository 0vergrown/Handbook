---
title: "Prevent Aim (Power Type)"
description: "Stops the holder from aiming down sights."
navigation_title: "Prevent Aim"
---

Stops the holder from aiming down sights with the matching guns. On TACZ an aim that is already held is released when the power starts. On Point Blank the check runs when aiming starts, so an aim already held lasts until the player lets go.

Type ID: `apoli:prevent_aim`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |

## Examples

```json
{
  "type": "apoli:prevent_aim",
  "condition": { "type": "apoli:on_fire" }
}
```

The holder can't aim while burning.

```json
{
  "type": "apoli:prevent_aim",
  "gun": ["tacz:rpg7", "pointblank:at4"]
}
```

The holder can fire these launchers, but never through their sights.
