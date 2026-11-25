---
title: "Cast Spell (Entity Action Type)"
description: "Casts a spell from the entity."
navigation_title: "Cast Spell"
---

Casts a spell from the entity straight away, from where it stands and the way it faces. Targets are found the way the spell's `target` describes, and the spell is delivered, impacts and all, without a cast time, a cost or a cooldown. Players and other mobs can both cast with it, and the caster's spell power decides how strong it is.

Type ID: `apoli:cast_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the spell to cast. It must be an active spell. |

## Examples

```json
{
  "type": "apoli:action_on_key_press",
  "key": "key.origins.primary_active",
  "cooldown": 60,
  "entity_action": { "type": "apoli:cast_spell", "spell": "wizards:frostbolt" }
}
```

A key press casts Frostbolt every three seconds, with no staff or spell book needed.

```json
{
  "type": "apoli:action_when_hit",
  "cooldown": 100,
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:cast_spell", "spell": "my_pack:shockwave" }
  }
}
```

When the holder is hit, they answer with a shockwave spell, at most once every five seconds.

> [!NOTE]
> An unknown spell ID logs a warning once and does nothing. A passive spell can't be cast this way, because it has no cast to perform.
