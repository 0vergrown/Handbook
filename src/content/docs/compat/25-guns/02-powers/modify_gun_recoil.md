---
title: "Modify Gun Recoil (Power Type)"
description: "Changes the recoil of the holder's guns."
navigation_title: "Modify Gun Recoil"
---

Changes how hard the holder's guns kick. The modifiers apply to a recoil multiplier, where 1 is the gun's own recoil and 0 is none. It runs on the holder's client, where both mods move the camera.

Type ID: `apoli:modify_gun_recoil`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `modifier` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) | _optional_ | A modifier to apply. |
| `modifiers` | [Array](/docs/datapack/data-types/array) of [Attribute Modifiers](/docs/datapack/data-types/attribute-modifier) | _optional_ | Modifiers to apply. |

## Examples

```json
{
  "type": "apoli:modify_gun_recoil",
  "modifier": { "operation": "multiply_total_multiplicative", "value": -0.4 }
}
```

The holder's guns kick 40% less.

```json
{
  "type": "apoli:modify_gun_recoil",
  "gun": "pointblank:m4a1",
  "condition": { "type": "apoli:sneaking" },
  "modifier": { "operation": "set_base", "value": 0.5 }
}
```

The holder's M4A1 has half its recoil while they crouch.
