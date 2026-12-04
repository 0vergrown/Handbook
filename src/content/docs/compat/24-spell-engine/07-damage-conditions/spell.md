---
title: "Spell (Damage Condition Type)"
description: "Checks whether damage came from a spell."
navigation_title: "Spell"
---

Checks whether the damage came from a spell. Damage counts as spell damage when its damage type belongs to a spell school. With `spell`, it must come from an impact of one of those spells. With `school`, the school of the damage must match, which is the impact's own school when it sets one.

Type ID: `apoli:spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs the damage must come from. Put `#` in front of an ID to name a spell tag. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools the damage must belong to, such as `spell_power:fire`. |

## Examples

```json
{
  "type": "apoli:modify_damage_taken",
  "damage_condition": { "type": "apoli:spell", "school": "spell_power:fire" },
  "modifier": { "operation": "multiply_total_multiplicative", "value": -0.5 }
}
```

The holder takes half damage from fire spells.

```json
{
  "type": "apoli:modify_damage_dealt",
  "damage_condition": { "type": "apoli:spell", "spell": "wizards:arcane_missile" },
  "modifier": { "operation": "add_base_late", "value": 2 }
}
```

The holder's Arcane Missiles deal a heart more damage.
