---
title: "Aiming (Entity Condition Type)"
description: "Checks whether the entity is aiming a gun."
navigation_title: "Aiming"
---

Checks whether the entity is aiming down the sights of the gun in its main hand. Point Blank stores the aiming state on the gun, and TACZ syncs it to every player, so the condition works on both sides with both mods.

Type ID: `apoli:aiming`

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
  "type": "apoli:attribute",
  "modifier": { "attribute": "minecraft:generic.movement_speed", "operation": "multiply_total_multiplicative", "value": -0.3 },
  "condition": { "type": "apoli:aiming" }
}
```

The holder moves 30% slower while aiming.

```json
{
  "type": "apoli:aiming",
  "gun": ["tacz:awp", "pointblank:l96a1"]
}
```

This passes while the entity aims one of these sniper rifles.
