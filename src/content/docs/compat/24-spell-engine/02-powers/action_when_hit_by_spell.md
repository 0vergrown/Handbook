---
title: "Action When Hit By Spell (Power Type)"
description: "Runs actions when a spell hits the holder."
navigation_title: "Action When Hit By Spell"
---

Runs a bi-entity action when a spell hits the holder, with the caster as the actor and the holder as the target. It fires once per spell, however many impacts the spell has.

Type ID: `apoli:action_when_hit_by_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `bientity_action` | [Bi-Entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs with the caster as the actor and the holder as the target. |
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Must pass for `bientity_action` to run. |

## Examples

```json
{
  "type": "apoli:action_when_hit_by_spell",
  "school": "spell_power:frost",
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:change_resource", "resource": "my_pack:chill", "change": 1 }
  }
}
```

Each frost spell that hits the holder adds a point of chill.

```json
{
  "type": "apoli:action_when_hit_by_spell",
  "bientity_action": {
    "type": "apoli:actor_action",
    "action": { "type": "apoli:damage", "amount": 2, "damage_type": "minecraft:magic" }
  }
}
```

Any caster whose spell hits the holder takes a heart of magic damage back.
