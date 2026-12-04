---
title: "Has Spell (Item Condition Type)"
description: "Checks whether an item carries a spell."
navigation_title: "Has Spell"
---

Checks whether an item carries one of the matching spells, as a spell book, a scroll or a spell weapon does. The [entity condition](/docs/compat/spell-engine/has_spell) of the same name checks the spells a player can use instead.

Type ID: `apoli:has_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |

With neither field, any item that carries a spell passes. An item whose spell isn't loaded passes only when neither field is set.

## Examples

```json
{
  "type": "apoli:has_spell",
  "school": "spell_power:frost"
}
```

This passes for an item that carries a frost spell.

```json
{
  "type": "apoli:equipped_item",
  "equipment_slot": "mainhand",
  "item_condition": {
    "type": "apoli:has_spell"
  }
}
```

As an entity condition, this passes while the entity holds an item that carries a spell.
