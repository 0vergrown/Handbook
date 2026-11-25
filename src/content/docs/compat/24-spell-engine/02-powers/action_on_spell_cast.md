---
title: "Action On Spell Cast (Power Type)"
description: "Runs actions when the holder finishes casting a spell."
navigation_title: "Action On Spell Cast"
---

Runs actions when the holder finishes casting a spell, once per cast, with the spell's targets available to a bi-entity action. It also fires for spells cast with [apoli:cast_spell](/docs/compat/spell-engine/cast_spell).

Type ID: `apoli:action_on_spell_cast`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell IDs to match. Put `#` in front of an ID to name a spell tag. Without it, every spell matches. |
| `school` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Spell schools to match, such as `spell_power:fire`. Without it, every school matches. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder once per cast. |
| `bientity_action` | [Bi-Entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs once for each target of the spell, with the holder as the actor. |
| `bientity_condition` | [Bi-Entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Each target must pass this for `bientity_action` to run on it. |

## Examples

```json
{
  "type": "apoli:action_on_spell_cast",
  "school": "spell_power:fire",
  "entity_action": {
    "type": "apoli:change_resource",
    "resource": "my_pack:heat",
    "change": 1
  }
}
```

Each fire spell the holder casts adds a point to the `my_pack:heat` resource.

```json
{
  "type": "apoli:action_on_spell_cast",
  "spell": "#my_pack:healing",
  "bientity_action": {
    "type": "apoli:actor_action",
    "action": { "type": "apoli:heal", "amount": 1 }
  }
}
```

Every healing spell heals the caster by half a heart for each target it reached.

> [!NOTE]
> An action that casts a spell from inside this power doesn't fire it again, so a power can't loop on its own casts.
