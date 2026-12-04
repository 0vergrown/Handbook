---
title: "Cast Spell (Bi-Entity Action Type)"
description: "Casts a spell from the actor at the target."
navigation_title: "Cast Spell"
---

Casts a spell from the actor at the target, instead of aiming where the actor looks. Spell Engine's own target search is skipped and the spell is delivered to the target, impacts and all. The [entity action](/docs/compat/spell-engine/cast_spell) of the same name casts from one entity and finds its targets the way the spell describes.

Type ID: `apoli:cast_spell`

> [!NOTE]
> This type needs [Spell Engine](https://modrinth.com/mod/spell-engine) and doesn't exist without it, so a pack that uses it must depend on the mod.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `spell` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the spell to cast. It must be an active spell. |
| `use_cost` | [Boolean](/docs/datapack/data-types/boolean) | `false` | With `true`, the cast takes the spell's cost and starts its cooldown, as a normal cast does. This only applies to players, and a mob always casts for free. |

With `use_cost`, the cast goes through Spell Engine's own release. Spell Engine only performs spells a player has from some source, so a spell the player doesn't know is lent to them for that one cast.

The actor has to be a living entity, and the action does nothing on the client. An unknown spell ID logs a warning once and does nothing, and a passive spell can't be cast this way.

## Example

```json
{
  "type": "apoli:action_on_hit",
  "bientity_action": {
    "type": "apoli:cast_spell",
    "spell": "wizards:frostbolt",
    "use_cost": true
  }
}
```

Whenever the holder hits something, a frostbolt flies at the entity that was hit, and the holder pays for it like a normal cast.
