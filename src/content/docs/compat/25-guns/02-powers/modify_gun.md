---
title: "Modify Gun (Power Type)"
description: "Changes the spread, aim time, bullet speed, armor piercing, knockback, pierce, range and weight of the holder's guns, and can save ammo."
navigation_title: "Modify Gun"
---

Changes how the holder's guns handle. Each stat takes attribute modifiers that apply to the gun's own value, and `ammo_save_chance` lets shots go off without using a round.

Type ID: `apoli:modify_gun`

> [!NOTE]
> This type needs [Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) or [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) and doesn't exist without one of them.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `gun` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Guns to match. For Point Blank this is the gun's item ID, such as `pointblank:glock17`, and for TACZ the gun ID from its gun pack, such as `tacz:ak47`. Without it, every gun matches. |
| `gun_type` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Gun types to match: `pistol` or `rifle` for Point Blank, and the type from the gun pack for TACZ, such as `pistol`, `rifle` or `sniper`. Without it, every type matches. |
| `inaccuracy` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | The spread of shots fired from the hip. |
| `aim_inaccuracy` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | The spread of shots fired while aiming. |
| `aim_time` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How long aiming down sights takes. TACZ only. |
| `bullet_speed` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How fast bullets fly. Point Blank only has a speed for guns that fire projectiles, such as launchers. |
| `armor_ignore` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How much of the target's armor bullets ignore. TACZ only. |
| `knockback` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How hard bullets knock their target back. |
| `pierce` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How many entities one bullet can hit, never fewer than 1. TACZ only. |
| `effective_range` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How far bullets go before their damage starts to fall off. |
| `weight` | [Attribute Modifier](/docs/datapack/data-types/attribute-modifier) or [Array](/docs/datapack/data-types/array) of Attribute Modifiers | `[]` | How heavy the gun is, which slows the player holding it. TACZ only. |
| `ammo_save_chance` | [Float](/docs/datapack/data-types/float) | `0` | The chance, from `0` to `1`, that a shot doesn't use a round. Each power rolls on its own, so two powers with `0.5` save three shots in four. |

No stat goes below `0`. Point Blank keeps the gun's own range when `effective_range` comes out at `0`.

## Examples

```json
{
  "type": "apoli:modify_gun",
  "inaccuracy": { "operation": "multiply_base_multiplicative", "value": -0.5 },
  "aim_inaccuracy": { "operation": "multiply_base_multiplicative", "value": -0.5 }
}
```

The holder's shots spread half as much, from the hip and while aiming.

```json
{
  "type": "apoli:modify_gun",
  "gun_type": "pistol",
  "ammo_save_chance": 0.25
}
```

One in four shots from the holder's pistols doesn't use a round.
