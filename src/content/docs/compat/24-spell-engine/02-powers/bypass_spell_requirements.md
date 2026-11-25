---
title: "Bypass Spell Requirements (Power Type)"
description: "Lets the holder cast while a spell is on cooldown or without its item cost."
navigation_title: "Bypass Spell Requirements"
---

Lets the holder cast the matching spells while they are on cooldown, without the items their cost asks for, or both. A cast still starts the spell's cooldown, so the holder can cast again straight away only while the power stays active.

Type ID: `apoli:bypass_spell_requirements`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `cooldown` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Ignores the spell's cooldown. |
| `items` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Ignores the spell's item cost, such as runes or arrows, and consumes none of it. |

## Examples

```json
{
  "type": "apoli:bypass_spell_requirements",
  "spell": "wizards:fire_blast",
  "items": false
}
```

The holder can cast Fire Blast again while it is on cooldown but still pays its item cost.

```json
{
  "type": "apoli:bypass_spell_requirements",
  "school": "spell_power:arcane",
  "cooldown": false,
  "condition": { "type": "apoli:resource", "resource": "my_pack:focus", "comparison": ">=", "compare_to": 10 }
}
```

With at least 10 focus, the holder casts arcane spells without spending runes, and cooldowns work as usual.
