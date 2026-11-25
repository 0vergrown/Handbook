---
title: "Action On Spell Hit (Power Type)"
description: "Runs actions on each entity the holder's spells hit."
navigation_title: "Action On Spell Hit"
---

Runs a bi-entity action each time one of the holder's spells hits an entity, with the holder as the actor and the entity hit as the target. It fires once per target per spell, however many impacts the spell has.

Type ID: `apoli:action_on_spell_hit`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `bientity_action` | [Bi-Entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs with the holder as the actor and the entity hit as the target. |
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Must pass for `bientity_action` to run. |

## Examples

```json
{
  "type": "apoli:action_on_spell_hit",
  "school": "spell_power:lightning",
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:set_on_fire", "duration": 3 }
  }
}
```

Lightning spells cast by the holder also set what they hit on fire for three seconds.

```json
{
  "type": "apoli:action_on_spell_hit",
  "spell": "my_pack:life_drain",
  "bientity_condition": { "type": "apoli:can_see" },
  "bientity_action": {
    "type": "apoli:actor_action",
    "action": { "type": "apoli:heal", "amount": 2 }
  }
}
```

Each target of `my_pack:life_drain` that the caster can see heals the caster by a heart.
