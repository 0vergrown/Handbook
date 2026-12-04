---
title: "Modify Gun Damage (Power Type)"
description: "Changes the damage of the holder's guns."
navigation_title: "Modify Gun Damage"
---

Changes the base damage of the guns the holder fires, before the gun's headshot multiplier and, on Point Blank, before the drop-off over distance.

Type ID: `apoli:modify_gun_damage`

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
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Must pass, with the shooter as the actor and the entity hit as the target. |

## Examples

```json
{
  "type": "apoli:modify_gun_damage",
  "modifier": { "operation": "multiply_base_multiplicative", "value": 0.25 }
}
```

The holder's guns deal a quarter more damage.

```json
{
  "type": "apoli:modify_gun_damage",
  "gun": ["tacz:awp", "pointblank:l96a1"],
  "bientity_condition": { "type": "apoli:distance", "comparison": ">", "compare_to": 32 },
  "modifier": { "operation": "add_base_early", "value": 6 }
}
```

The holder's sniper rifles deal 6 more damage to targets further than 32 blocks away.
