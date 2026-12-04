---
title: "Possess (Bi-Entity Action Type)"
description: "Puts the actor inside the target, steering a mob with its body or watching a player through their eyes."
navigation_title: "Possess"
aliases: ["possession"]
---

Puts the actor inside the target. The actor has to be a player. A mob hands over control of its body, and a player keeps control of theirs while the actor watches through their eyes (see [Possessing a player](#possessing-a-player)).

A possessed mob walks where the player walks, looks where the player looks and moves with the player's own controls, and the player's camera sits at the mob's eyes. The player also takes on the mob's size, so its hitbox, its eye height and the gaps it fits through all come from the host.

While a player possesses a mob:

- The host's AI stops. It doesn't pick targets, wander or despawn, and the possessor moves it every tick.
- Damage aimed at the possessor lands on the host instead. Damage that bypasses invulnerability, such as falling into the void or `/kill`, still hits the possessor.
- Knockback the host takes pushes the possessor, and the host follows.
- Mobs can't target the possessor, crosshairs and projectiles pass over it, and the possessor can't hit or interact with its own host. Other players and mobs see and fight the host.
- With `host_attacks` on, the possessor's melee hits are made by the host, with the host's own attack damage and side effects, such as a cave spider's poison or an iron golem throwing its target up.
- The possessor can breathe underwater when the host can.
- The possessor isn't drawn. In third person the host appears where the possessor stands, and in first person a humanoid host's arm takes the place of the player's.

Type ID: `apoli:possess` (alias `apoli:possession`)

> [!NOTE]
> Armor stands, the ender dragon and players in spectator mode can't be possessed. A target that someone else is already possessing is refused, and so is a player who is possessing someone. When the action can't start a possession it does nothing, so put the [bi-entity apoli:possessing](/docs/datapack/bientity-conditions/possessing) condition right after it to react only when it worked.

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

## Possessing a player

A player target keeps control of their own body. The possessor's camera moves into the target's eyes, the way a spectator watches another player, and the possessor's own body travels with the target without being drawn. While watching, the possessor:

- can't attack, break blocks, use items or pick blocks, and has no hands in first person;
- takes no damage, apart from damage that bypasses invulnerability, and the target takes none in their place;
- can't leave the view by sneaking, so a possession with no `duration` lasts until one of the endings above happens.

`host_attacks` has no effect on a player host, and a player who is being possessed can't possess another player.

Nothing stops the target from moving, fighting or using items. To restrict them while someone watches, give them a power whose condition is [apoli:possessed](/docs/datapack/entity-conditions/possessed), such as an [apoli:prevent_key_press](/docs/datapack/powers/prevent_key_press) that locks their keys. The last example below does this.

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

```json title="data/example/powers/puppet_strings.json"
{
    "type": "apoli:prevent_key_press",
    "keys": [
        "key.forward",
        "key.back",
        "key.left",
        "key.right",
        "key.jump",
        "key.attack",
        "key.use"
    ],
    "condition": {
        "type": "apoli:possessed"
    }
}
```

A player with this power can't walk, jump, attack or use items while someone possesses them, so all they can do is look around while the possessor watches.
