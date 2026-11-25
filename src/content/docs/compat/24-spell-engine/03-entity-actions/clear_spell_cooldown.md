---
title: "Clear Spell Cooldown (Entity Action Type)"
description: "Ends spell cooldowns."
navigation_title: "Clear Spell Cooldown"
---

Ends the cooldown of the matching spells, so the entity can cast them again straight away. Without `spell` or `school`, every spell cooldown ends. Clearing a spell also clears the cooldown group it shares with other spells.

Type ID: `apoli:clear_spell_cooldown`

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
  "type": "apoli:action_on_kill",
  "entity_action": { "type": "apoli:clear_spell_cooldown" }
}
```

Every kill resets all of the holder's spell cooldowns.

```json
{
  "type": "apoli:clear_spell_cooldown",
  "school": "spell_power:healing"
}
```

This ends the cooldowns of the entity's healing spells only.
