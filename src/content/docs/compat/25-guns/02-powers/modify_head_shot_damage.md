---
title: "Modify Head Shot Damage (Power Type)"
description: "Changes the headshot multiplier of the holder's guns."
navigation_title: "Modify Head Shot Damage"
---

Changes the multiplier a headshot applies to the damage of the holder's guns. Point Blank uses one multiplier from its config, 3 by default, and TACZ uses each gun's own value. The power only matters on headshots.

Type ID: `apoli:modify_head_shot_damage`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `modifier` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) | _optional_ | A modifier to apply. |
| `modifiers` | [Array](/docs/datapack/data-types/array) of [Attribute Modifiers](/docs/datapack/data-types/attribute-modifier) | _optional_ | Modifiers to apply. |
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Must pass, with the shooter as the actor and the entity hit as the target. |

## Examples

```json
{
  "type": "apoli:modify_head_shot_damage",
  "modifier": { "operation": "add_base_early", "value": 1 }
}
```

The holder's headshots count one more multiple of the base damage, so a 3 times headshot becomes 4 times.

```json
{
  "type": "apoli:modify_head_shot_damage",
  "condition": { "type": "apoli:aiming" },
  "modifier": { "operation": "multiply_base_multiplicative", "value": 0.5 }
}
```

While aiming down sights, the holder's headshot multiplier is half again as large.
