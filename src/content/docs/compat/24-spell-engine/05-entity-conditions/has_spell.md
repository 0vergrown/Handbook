---
title: "Has Spell (Entity Condition Type)"
description: "Checks whether the entity can use a spell right now."
navigation_title: "Has Spell"
---

Checks whether the entity can use one of the matching spells right now. That counts the active spells its held weapon gives access to, its passive spells and its modifier spells, from every source, including [apoli:spells](/docs/compat/spell-engine/spells). Only players have spells. To check what an item carries instead, use the [item condition](/docs/compat/spell-engine/has_spell_item) of the same name.

Type ID: `apoli:has_spell`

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
  "type": "apoli:has_spell",
  "school": "spell_power:healing"
}
```

This passes while the player has any healing spell ready to use.

```json
{
  "type": "apoli:particle",
  "particle": "minecraft:enchant",
  "frequency": 10,
  "condition": { "type": "apoli:has_spell", "spell": "#my_pack:forbidden" }
}
```

The holder gives off enchanting particles while they carry a forbidden spell.
