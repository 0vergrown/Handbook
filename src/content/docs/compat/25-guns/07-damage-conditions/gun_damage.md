---
title: "Gun (Damage Condition Type)"
description: "Checks whether damage came from a gun."
navigation_title: "Gun"
---

Checks whether the damage came from a gun's bullet, and optionally which gun and whether it was a headshot.

Type ID: `apoli:gun`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `headshot` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | With `true`, only headshots count, and with `false` only other hits. Without it, both count. |

## Examples

```json
{
  "type": "apoli:invulnerability",
  "damage_condition": { "type": "apoli:gun", "headshot": false }
}
```

The holder can't be hurt by bullets anywhere but the head.

```json
{
  "type": "apoli:action_when_hit",
  "damage_condition": { "type": "apoli:gun" },
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:change_resource", "resource": "my_pack:grit", "change": 1 }
  }
}
```

Each bullet that hits the holder adds a point of grit.
