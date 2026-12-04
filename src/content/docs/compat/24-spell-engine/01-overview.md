---
title: Spell Engine
description: "Powers, actions and conditions for Spell Engine spells, and Apoli conditions and functions inside spell files."
---

[Spell Engine](https://modrinth.com/mod/spell-engine) runs data-driven spells: casting, targeting, delivery, impacts, cooldowns, the spell hotbar and spell books. Apoli registers types that react to spells, give and take them, and cast them, and plugs its conditions and functions into Spell Engine's own spell files.

These types are registration-gated: they only exist when Spell Engine is loaded. Without it, a power that uses them fails to load. They work on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1.

## Types

| Type | Kind | What it does |
| --- | --- | --- |
| [`apoli:action_on_spell_cast`](/docs/compat/spell-engine/action_on_spell_cast) | Power | Runs actions when the holder finishes casting a spell. |
| [`apoli:action_on_spell_hit`](/docs/compat/spell-engine/action_on_spell_hit) | Power | Runs actions on each entity the holder's spells hit. |
| [`apoli:action_when_hit_by_spell`](/docs/compat/spell-engine/action_when_hit_by_spell) | Power | Runs actions when a spell hits the holder. |
| [`apoli:prevent_spell_cast`](/docs/compat/spell-engine/prevent_spell_cast) | Power | Stops the holder from casting spells. |
| [`apoli:bypass_spell_requirements`](/docs/compat/spell-engine/bypass_spell_requirements) | Power | Lets the holder cast while a spell is on cooldown or without its item cost. |
| [`apoli:spells`](/docs/compat/spell-engine/spells) | Power | Gives the holder spells for as long as the power is active. |
| [`apoli:modify_spell`](/docs/compat/spell-engine/modify_spell) | Power | Changes the cast time, cooldown and range of the holder's spells. |
| [`apoli:cast_spell`](/docs/compat/spell-engine/cast_spell) | Entity action | Casts a spell from the entity. |
| [`apoli:cast_spell`](/docs/compat/spell-engine/cast_spell_bientity) | Bi-entity action | Casts a spell from the actor at the target. |
| [`apoli:clear_spell_cooldown`](/docs/compat/spell-engine/clear_spell_cooldown) | Entity action | Ends spell cooldowns. |
| [`apoli:casting_spell`](/docs/compat/spell-engine/casting_spell) | Entity condition | Checks whether the entity is casting a spell. |
| [`apoli:spell_on_cooldown`](/docs/compat/spell-engine/spell_on_cooldown) | Entity condition | Checks whether a spell is on cooldown. |
| [`apoli:has_spell`](/docs/compat/spell-engine/has_spell) | Entity condition | Checks whether the entity can use a spell right now. |
| [`apoli:has_spell`](/docs/compat/spell-engine/has_spell_item) | Item condition | Checks whether an item carries a spell. |
| [`apoli:spell`](/docs/compat/spell-engine/spell) | Damage condition | Checks whether damage came from a spell. |

Spell power is a set of attributes, such as `spell_power:fire`, so [apoli:attribute](/docs/datapack/powers/attribute) changes it and the [attribute condition](/docs/datapack/entity-conditions/attribute) reads it with no extra types. Spell damage goes through the normal damage system too, so [apoli:modify_damage_dealt](/docs/datapack/powers/modify_damage_dealt) and [apoli:modify_damage_taken](/docs/datapack/powers/modify_damage_taken) with the [apoli:spell](/docs/compat/spell-engine/spell) damage condition change it.

## Apoli inside spell files

A spell is still written in Spell Engine's own format. Two of its extension points accept Apoli content.

### Target conditions

A spell's `target_modifiers`, and the `caster_conditions` and `target_conditions` of its triggers, take an `entity_predicate_id` and an `entity_predicate_param`. Apoli registers three predicates:

| `entity_predicate_id` | `entity_predicate_param` | Passes when |
| --- | --- | --- |
| `apoli:power` | A power ID | The entity has that power and it is active, so its `condition` passes and nothing suppresses it. |
| `apoli:condition` | An [entity condition](/docs/datapack/entity-conditions) as a JSON string | The entity passes the condition. |
| `apoli:bientity_condition` | A [bi-entity condition](/docs/datapack/bientity-conditions) as a JSON string | The condition passes with the other entity as the actor, which is the caster for a target modifier. |

The JSON in a parameter is parsed once and reused. If it doesn't parse, the predicate fails and the log names the parameter.

```json title="data/my_pack/spell/frost_nova.json"
{
  "school": "spell_power:frost",
  "type": "ACTIVE",
  "range": 6,
  "active": {
    "cast": {
      "duration": 0
    }
  },
  "target": {
    "type": "AREA",
    "area": {
      "angle_degrees": 360
    }
  },
  "deliver": {
    "type": "DIRECT"
  },
  "impacts": [
    {
      "action": {
        "type": "DAMAGE",
        "damage": {
          "spell_power_coefficient": 0.8
        }
      }
    },
    {
      "target_modifiers": [
        {
          "execute": "DENY",
          "conditions": [
            {
              "entity_predicate_id": "apoli:condition",
              "entity_predicate_param": "{\"type\": \"apoli:on_fire\"}"
            }
          ]
        }
      ],
      "action": {
        "type": "CUSTOM",
        "custom": {
          "handler": "my_pack:freeze",
          "intent": "HARMFUL"
        }
      }
    }
  ],
  "cost": {
    "cooldown": {
      "duration": 8
    }
  }
}
```

This damages everything nearby and runs the `my_pack:freeze` function on every target that is not on fire. The function is described below.

### Custom impacts from Apoli functions

Spell Engine runs a `CUSTOM` impact by looking up its `handler` ID. Every [apoli:function](/docs/datapack/powers/function) that takes no parameters is registered as a handler under its own ID, and the impact runs the function on the entity it hits. With `apply_to_caster`, that is the caster. Spell Engine still plays the impact's particles and sounds.

```json title="data/my_pack/powers/freeze.json"
{
  "type": "apoli:function",
  "entity_action": {
    "type": "apoli:and",
    "actions": [
      {
        "type": "apoli:apply_effect",
        "effect": {
          "effect": "minecraft:slowness",
          "duration": 100,
          "amplifier": 3
        }
      },
      {
        "type": "apoli:play_sound",
        "sound": "minecraft:block.glass.break"
      }
    ]
  }
}
```

This is the function the spell above calls as `my_pack:freeze`. Handlers are refreshed on every data pack reload, and a function never replaces a handler another mod registered under the same ID.
