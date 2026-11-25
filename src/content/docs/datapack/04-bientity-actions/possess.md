---
title: "Possess (Bi-Entity Action Type)"
description: "Puts the actor inside the target mob, so the actor steers it, sees through its eyes and attacks with it."
navigation_title: "Possess"
aliases: ["possession"]
---

Puts the actor inside the target and hands it control of the target's body. The actor has to be a player and the target a mob. The mob walks where the player walks, looks where the player looks and moves with the player's own controls, and the player's camera sits at the mob's eyes. The player also takes on the mob's size, so its hitbox, its eye height and the gaps it fits through all come from the host.

While a possession runs:

- The host's AI stops. It doesn't pick targets, wander or despawn, and the possessor moves it every tick.
- Damage aimed at the possessor lands on the host instead. Damage that bypasses invulnerability, such as falling into the void or `/kill`, still hits the possessor.
- Knockback the host takes pushes the possessor, and the host follows.
- Mobs can't target the possessor, crosshairs and projectiles pass over it, and the possessor can't hit or interact with its own host. Other players and mobs see and fight the host.
- With `host_attacks` on, the possessor's melee hits are made by the host, with the host's own attack damage and side effects, such as a cave spider's poison or an iron golem throwing its target up.
- The possessor can breathe underwater when the host can.
- The possessor isn't drawn. In third person the host appears where the possessor stands, and in first person a humanoid host's arm takes the place of the player's.

Type ID: `apoli:possess` (alias `apoli:possession`)

> [!NOTE]
> Players, armor stands and the ender dragon can't be possessed, and a mob that someone else is already possessing is refused. When the action can't start a possession it does nothing, so put the [bi-entity apoli:possessing](/docs/datapack/bientity-conditions/possessing) condition right after it to react only when it worked.

A possession ends when its `duration` runs out, when [apoli:end_possession](/docs/datapack/entity-actions/end_possession) runs on either entity, when either entity dies, unloads, changes dimension or logs out, or when the possessor switches to spectator mode. Possessing a different mob ends the current possession first. Possessions aren't saved across relogs or server restarts.

To check a possession from data, [apoli:possessing](/docs/datapack/entity-conditions/possessing) asks whether an entity is possessing something, [apoli:possessed](/docs/datapack/entity-conditions/possessed) asks whether it is being possessed, and the [bi-entity apoli:possessing](/docs/datapack/bientity-conditions/possessing) asks whether the actor is possessing the target. The pairing is synced to clients, so all three also work in powers that only change visuals.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `duration` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | _continuous_ | How long the possession lasts, in ticks. Leave it out (or use 0 or less) for a possession that lasts until something ends it. It is evaluated once, when the possession starts. |
| `end_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs once when the possession ends, whatever ended it, with the possessor as the actor and the host as the target. It still runs when the host has just died, and it is skipped only when both entities have left the world. |
| `host_attacks` | [Boolean](/docs/datapack/data-types/boolean) | `true` | The possessor's melee attacks are made by the host. They need a full attack charge, and a host without an attack damage attribute, such as a pig, leaves the possessor's own punch in place. Set it to `false` to keep the possessor's attacks. |

> [!TIP]
> The possessor keeps its own walking speed, jump and flight, since the host only lends its body. To swim like a fish or fly like a bat, give those abilities with powers whose condition is [apoli:possessing](/docs/datapack/entity-conditions/possessing) with a `bientity_condition` on the host's type.

## Examples

```json
{
    "type": "apoli:possess",
    "duration": 200,
    "end_action": {
        "type": "apoli:add_velocity",
        "z": 1.2,
        "y": 0.4,
        "space": "local"
    }
}
```

This takes over the target for 10 seconds, and when the possession ends the host is thrown forward in the direction the possessor is looking.

```json title="data/example/powers/possession.json"
{
    "type": "apoli:action_on_key_press",
    "key": {
        "key": "key.origins.primary_active"
    },
    "cooldown": 100,
    "entity_action": {
        "type": "apoli:raycast",
        "distance": 5,
        "block": false,
        "entity": true,
        "bientity_action": {
            "type": "apoli:possess",
            "duration": 300
        }
    }
}
```

This power takes over the mob the player is looking at, up to 5 blocks away, for 15 seconds when the primary active key is pressed.
