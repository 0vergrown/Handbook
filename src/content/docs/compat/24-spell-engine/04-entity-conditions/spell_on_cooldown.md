---
title: "Spell On Cooldown (Entity Condition Type)"
description: "Checks whether a spell is on cooldown."
navigation_title: "Spell On Cooldown"
---

Checks whether one of the matching spells is on cooldown for the entity. Without `spell` or `school`, it passes while any spell is on cooldown. Only players have spell cooldowns.

Type ID: `apoli:spell_on_cooldown`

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
  "type": "apoli:spell_on_cooldown",
  "spell": "wizards:fireball"
}
```

This passes while Fireball is cooling down.

```json
{
  "type": "apoli:action_on_key_press",
  "key": "key.origins.secondary_active",
  "condition": { "type": "apoli:spell_on_cooldown", "school": "spell_power:fire" },
  "entity_action": {
    "type": "apoli:and",
    "actions": [
      { "type": "apoli:clear_spell_cooldown", "school": "spell_power:fire" },
      { "type": "apoli:change_resource", "resource": "my_pack:heat", "change": 5 }
    ]
  }
}
```

The key only works while a fire spell is cooling down, and spends 5 heat to reset the fire spells.
