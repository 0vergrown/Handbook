---
title: "Modify Gun Damage Taken (Power Type)"
description: "Changes gun damage the holder takes."
navigation_title: "Modify Gun Damage Taken"
---

Changes the base damage of gun hits on the holder, at the same point as [apoli:modify_gun_damage](/docs/compat/guns/modify_gun_damage) and after it.

Type ID: `apoli:modify_gun_damage_taken`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `headshot` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | With `true`, only headshots count, and with `false` only other hits. Without it, both count. |
| `modifier` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) | _optional_ | A modifier to apply. |
| `modifiers` | [Array](/docs/datapack/data-types/array) of [Attribute Modifiers](/docs/datapack/data-types/attribute-modifier) | _optional_ | Modifiers to apply. |
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Must pass, with the shooter as the actor and the holder as the target. |

## Examples

```json
{
  "type": "apoli:modify_gun_damage_taken",
  "headshot": false,
  "modifier": { "operation": "multiply_total_multiplicative", "value": -0.5 }
}
```

Body shots deal the holder half damage, and headshots still hit in full.

```json
{
  "type": "apoli:modify_gun_damage_taken",
  "condition": { "type": "apoli:sneaking" },
  "modifier": { "operation": "multiply_total_multiplicative", "value": -0.3 }
}
```

The holder takes 30% less gun damage while sneaking.
