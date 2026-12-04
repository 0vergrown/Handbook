---
title: "Casting Spell (Entity Condition Type)"
description: "Checks whether the entity is casting a spell."
navigation_title: "Casting Spell"
---

Checks whether the entity is casting a spell right now, including channelled and charged spells while they are held.

Type ID: `apoli:casting_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |

## Examples

```json
{
  "type": "apoli:attribute",
  "modifier": { "attribute": "minecraft:generic.armor", "operation": "add_value", "value": 6 },
  "condition": { "type": "apoli:casting_spell", "school": "spell_power:frost" }
}
```

The holder has 6 extra armor while casting a frost spell.

```json
{
  "type": "apoli:casting_spell",
  "inverted": true
}
```

This passes while the entity is not casting any spell.
