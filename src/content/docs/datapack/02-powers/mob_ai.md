---
title: "Mob AI (Power Type)"
description: "Adds goals to a mob's AI, takes its own away, and can move a player on their own."
navigation_title: "Mob AI"
---

Changes how a mob thinks. The power can take goals out of the mob's own AI, add new goals and target goals, and stop the mob from targeting some entities. On a player, the added goals move the player by themselves. When the power's condition stops passing, or the power is removed, the mob gets its own AI back.

Type ID: `apoli:mob_ai`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `remove` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of [Strings](/docs/datapack/data-types/string) | `[]` | Parts of the mob's own AI to take out. The values are listed under [What remove takes](#what-remove-takes). |
| `goals` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Goals to add. The types are listed under [Goal types](#goal-types). |
| `targets` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Target goals to add. They decide what the mob attacks. The types are listed under [Target types](#target-types). |
| `never_target` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | The mob never targets or attacks an entity this passes for. The actor is the holder and the target is the other entity. |
| `attack_damage` | [Float](/docs/datapack/data-types/float) | _optional_ | Sets the mob's attack damage to exactly this value, whatever its weapon or effects add. |
| `reapply_interval` | [Integer](/docs/datapack/data-types/integer) | `20` | How often, in ticks, `remove` runs again. Some mobs add goals back by themselves, such as a skeleton swapping its bow goal for a melee goal when its weapon changes. `0` turns this off. |

A mob with no attack damage of its own, such as a pig, gets an attack damage of 2 while it has this power, so a `melee_attack` goal can hurt.

## What remove takes

| Value | What it removes |
| --- | --- |
| `goals` | Every goal. |
| `targets` | Every target goal. |
| `all` | Every goal and target goal, and stops the brain. |
| `brain` | Stops the brain. |
| `wander` | Walking around at random. |
| `look_around` | Looking around while idle. |
| `look_at` | Looking at nearby players and mobs. |
| `melee` | Melee attacks. |
| `ranged` | Bow, crossbow and other ranged attacks. |
| `follow_owner` | A pet following its owner. |
| `panic` | Running around after getting hurt. |
| `flee` | Running away from other entities, such as a creeper from a cat. |
| `swim` | Swimming up to stay afloat. |
| `revenge` | Targeting whatever hurt the mob. |

Some mobs, such as villagers, piglins, axolotls and wardens, think with a brain instead of goals, so the goal values do nothing to them. `brain` stops the brain while the power applies, which leaves the mob to the goals you add.

A value with a `.` or `$` in it is a Java class name and removes the goals of that class. It matches the full name, or the end of a name after a `.` or `$`, so `goal.TemptGoal` matches `net.minecraft.world.entity.ai.goal.TemptGoal`. Use the values in the table for Minecraft's own goals, since they work the same on every loader. Fabric renames Minecraft's classes in a normal game, so there a vanilla class name only matches the goals Apoli knows under their Mojang, Yarn and intermediary names: `RandomStrollGoal`, `WaterAvoidingRandomStrollGoal`, `RandomLookAroundGoal`, `LookAtPlayerGoal`, `MeleeAttackGoal`, `RangedBowAttackGoal`, `RangedCrossbowAttackGoal`, `RangedAttackGoal`, `FollowOwnerGoal`, `PanicGoal`, `AvoidEntityGoal`, `FloatGoal`, `HurtByTargetGoal`, `NearestAttackableTargetGoal`, `OwnerHurtByTargetGoal`, `OwnerHurtTargetGoal`, `SitWhenOrderedToGoal`, `TemptGoal`, `BreedGoal`, `FollowParentGoal`, `LeapAtTargetGoal` and `ZombieAttackGoal`. Goals that other mods add keep their class names on every loader.

## Goal types

Each goal is an object with a `type`. The `apoli:` prefix is optional. Every type has a `priority`: when two goals want the same control, such as moving or looking, the lower number wins. Every type except `custom` also has an optional `condition`, an [Entity Condition Type](/docs/datapack/entity-conditions) checked on the holder, and the goal only starts or keeps running while it passes.

Some types only work on mobs that find paths, which is most mobs that walk. Slimes, ghasts, phantoms and bats aren't among them, and the goal is skipped on those.

### `wander`

Walks to random spots nearby. Pathfinding mobs only.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `6` | |
| `speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Walking speed, as a multiple of the mob's own. |
| `interval` | [Integer](/docs/datapack/data-types/integer) | `120` | On average, the mob sets off once every this many ticks. |
| `horizontal_range` | [Integer](/docs/datapack/data-types/integer) | `10` | How far sideways a spot can be. |
| `vertical_range` | [Integer](/docs/datapack/data-types/integer) | `7` | How far up or down a spot can be. |

### `look_around`

Looks around at random while nothing else is using the mob's head. Its only field is `priority`, default `8`.

### `look_at`

Looks at the nearest living entity in range for two to four seconds.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `7` | |
| `range` | [Float](/docs/datapack/data-types/float) | `8.0` | How far away the entity can be. |
| `chance` | [Float](/docs/datapack/data-types/float) | `0.02` | The chance each tick that the mob starts looking. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits which entities the mob looks at. The actor is the holder and the target is the entity. |

### `melee_attack`

Chases the mob's current target and hits it. The target comes from a target goal or from the mob's own AI. Pathfinding mobs only.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `2` | |
| `speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Chasing speed, as a multiple of the mob's own. |
| `pause_when_idle` | [Boolean](/docs/datapack/data-types/boolean) | `false` | When `true`, the mob keeps chasing a target it can't see. When `false`, it stops once it loses sight of the target and reaches the end of its path. |
| `attack_cooldown` | [Integer](/docs/datapack/data-types/integer) | `0` | Ticks between hits, up to 72000. `0` keeps the mob's normal rhythm, or waits for a full attack charge on a player. |

### `follow`

Follows another entity.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `4` | |
| `target` | [String](/docs/datapack/data-types/string) | `"owner"` | `owner` follows the mob's owner, so it only works on tamed mobs. `nearest` follows the nearest living entity in `range`. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits who can be followed. The actor is the holder and the target is the entity. |
| `speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Walking speed, as a multiple of the mob's own. |
| `start_distance` | [Float](/docs/datapack/data-types/float) | `6.0` | The mob starts following once it is farther away than this. |
| `stop_distance` | [Float](/docs/datapack/data-types/float) | `2.5` | The mob stops once it is this close. |
| `range` | [Float](/docs/datapack/data-types/float) | `16.0` | How far `nearest` looks. The mob gives up when the entity gets twice this far away. |
| `teleport_distance` | [Float](/docs/datapack/data-types/float) | `0.0` | When above `0`, the mob teleports to the entity once it is farther away than this. |

### `flee`

Runs away from the nearest living entity in range. Pathfinding mobs only.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `1` | |
| `range` | [Float](/docs/datapack/data-types/float) | `8.0` | How close an entity has to be before the mob runs. |
| `speed` | [Float](/docs/datapack/data-types/float) | `1.0` | Running speed, as a multiple of the mob's own. |
| `fast_speed` | [Float](/docs/datapack/data-types/float) | `1.25` | Running speed while the entity is within 7 blocks. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits what the mob runs from. The actor is the holder and the target is the entity. |

### `custom`

Runs your own actions as a goal, so they take turns with the mob's other goals.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `3` | |
| `controls` | [Array](/docs/datapack/data-types/array) of [Strings](/docs/datapack/data-types/string) | `[]` | The controls the goal takes while it runs: `move`, `look`, `jump` and `target`. Goals with a higher number that use the same control pause until it ends. |
| `start_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | Checked on the holder. The goal can start while it passes. |
| `continue_condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | Checked on the holder. The goal keeps running while it passes. Without it, `start_condition` is used. |
| `start_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder when the goal starts. |
| `tick_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder every `interval` ticks while the goal runs. |
| `stop_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder when the goal stops. |
| `interval` | [Integer](/docs/datapack/data-types/integer) | `1` | Ticks between runs of `tick_action`. |
| `duration` | [Integer](/docs/datapack/data-types/integer) | `0` | The most ticks the goal runs for. `0` means until `continue_condition` fails. |
| `cooldown` | [Integer](/docs/datapack/data-types/integer) | `0` | Ticks after the goal stops before it can start again. |

### `target_action`

Runs actions on the mob's current target when it is in range.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `2` | |
| `controls` | [Array](/docs/datapack/data-types/array) of [Strings](/docs/datapack/data-types/string) | `[]` | The controls the goal takes, as for `custom`. With `look`, the mob faces the target. |
| `min_distance` | [Float](/docs/datapack/data-types/float) | `0.0` | The target has to be at least this far away. |
| `max_distance` | [Float](/docs/datapack/data-types/float) | `16.0` | The target has to be at most this far away. |
| `must_see` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the mob has to see the target. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Checked with the holder as the actor and the target as the target. |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the holder. |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs with the holder as the actor and the target as the target. |
| `cooldown` | [Integer](/docs/datapack/data-types/integer) | `20` | Ticks before the actions can run again. |
| `duration` | [Integer](/docs/datapack/data-types/integer) | `0` | Ticks the goal keeps its controls after acting. |

### Goals for players

These types only do something on a player. On a mob they are skipped.

| Type | What it does | Fields |
| --- | --- | --- |
| `goto` | Walks to a spot. | `x`, `y` and `z` (required), `range` (`1`, how close counts as there), `speed` (`1`), `priority` (`4`) |
| `mine` | Finds blocks nearby and mines them. | `blocks` (a block ID, a `#tag`, or an array of them), `block_condition`, `search_range` (`32`, at most 64), `amount` (`0`, how many to mine before stopping, `0` for no limit), `collect` (`true`, picks up the drops), `speed` (`1`), `priority` (`5`). Needs `blocks`, `block_condition` or both. |
| `collect` | Picks up items lying nearby. | `item_condition`, `range` (`16`, at most 64), `speed` (`1`), `priority` (`4`) |
| `farm` | Harvests fully grown crops nearby. | `range` (`16`, at most 64), `replant` (`true`), `collect` (`true`), `speed` (`1`), `priority` (`5`) |
| `explore` | Keeps walking toward chunks the player hasn't been to, `distance` blocks at a time, and turns when the way is blocked. | `distance` (`64`, from 16 to 256), `speed` (`1`), `priority` (`7`) |
| `tunnel` | Digs a straight tunnel the way the player is facing, then stops. | `length` (`32`), `width` (`1`), `height` (`2`), `speed` (`1`), `priority` (`5`) |

## Target types

Target goals pick the entity that `melee_attack` and `target_action` act on. They have a `priority` and an optional `condition`, like goals.

### `target`

Targets the nearest living entity the mob is able to attack.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `2` | |
| `range` | [Float](/docs/datapack/data-types/float) | _optional_ | How far the mob looks. Without it, the mob's follow range is used. |
| `must_see` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the mob has to see the entity. |
| `interval` | [Integer](/docs/datapack/data-types/integer) | `10` | On average, the mob looks for a target once every this many ticks. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits who can be targeted. The actor is the holder and the target is the entity. |

### `retaliate`

Targets whatever last hurt the mob.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `1` | |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits who the mob fights back against. The actor is the holder and the target is the attacker. |
| `alert_others` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether mobs of the same type nearby that have no target join in. |
| `alert_range` | [Float](/docs/datapack/data-types/float) | `10.0` | How far away those mobs can be. |

### `defend`

Guards another entity. The mob targets whatever hurts the entity it protects, and whatever that entity attacks, so it fights at the side of its owner or a player you pick.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `priority` | [Integer](/docs/datapack/data-types/integer) | `1` | |
| `protect` | [String](/docs/datapack/data-types/string) | `"owner"` | `owner` protects the mob's owner, so it only works on tamed mobs. `nearest` protects the nearest living entity in `range` that passes `protect_condition`. |
| `protect_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits who can be protected. The actor is the holder and the target is the protected entity. It is checked again every `interval` ticks, and the mob stops guarding an entity that no longer passes. |
| `range` | [Float](/docs/datapack/data-types/float) | `16.0` | How far `nearest` looks for an entity to protect, and how far the mob looks for entities the protected one has hurt. The mob lets a target go once it is twice this far away. |
| `attackers` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the mob targets whatever hurts the protected entity. |
| `attacked` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the mob targets whatever the protected entity hurts, including an entity it hit before the mob started guarding it. |
| `interval` | [Integer](/docs/datapack/data-types/integer) | `10` | How often, in ticks, the mob looks for an entity to protect with `nearest`, checks `protect_condition` again and looks around for entities the protected one has hurt. A new hit on or by the protected entity is noticed right away. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Limits who the mob fights. The actor is the holder and the target is the attacker or the entity that was hurt. |

The mob never targets the entity it protects. Like the other target types, `defend` only picks the target, so the mob needs an attack of its own or a `melee_attack` goal to fight.

## On a player

A player with this power gets an invisible stand-in mob that copies them, and the goals run on the stand-in. While a goal moves the player, it replaces their own movement keys. `remove` has nothing to remove on a player. Goals pause while the player is possessing an entity or is possessed, and spectators are left alone. [`apoli:mob_pathing`](/docs/datapack/powers/mob_pathing) decides whether a player driven this way may break blocks, place blocks, jump gaps and sprint.

## Examples

```json
{
    "type": "apoli:mob_ai",
    "remove": ["panic", "wander"],
    "goals": [
        {
            "type": "apoli:melee_attack",
            "speed": 1.3
        }
    ],
    "targets": [
        {
            "type": "apoli:target",
            "bientity_condition": {
                "type": "apoli:target_condition",
                "condition": {
                    "type": "apoli:entity_type",
                    "entity_type": "minecraft:zombie"
                }
            }
        }
    ],
    "attack_damage": 4
}
```

Granted to a pig, this makes it hunt zombies and bite them for 4 damage. It no longer panics when hit or wanders off.

```json
{
    "type": "apoli:mob_ai",
    "never_target": {
        "type": "apoli:target_condition",
        "condition": {
            "type": "apoli:equipped_item",
            "equipment_slot": "head",
            "item_condition": {
                "type": "apoli:ingredient",
                "ingredient": {
                    "item": "minecraft:zombie_head"
                }
            }
        }
    }
}
```

Given to zombies through a [global power set](/docs/datapack/introduction/powers#global-powers), this makes zombies leave alone anyone wearing a zombie head.

```json
{
    "type": "apoli:mob_ai",
    "condition": {
        "type": "apoli:equipped_item",
        "equipment_slot": "offhand",
        "item_condition": {
            "type": "apoli:ingredient",
            "ingredient": {
                "item": "minecraft:wheat_seeds"
            }
        }
    },
    "goals": [
        {
            "type": "apoli:farm",
            "range": 12
        }
    ]
}
```

While the player holds wheat seeds in their off hand, they walk around on their own, harvesting fully grown crops within 12 blocks, replanting them and picking up the drops.

```json
{
    "type": "apoli:mob_ai",
    "remove": ["targets", "panic"],
    "goals": [
        {
            "type": "apoli:melee_attack",
            "speed": 1.3
        },
        {
            "type": "apoli:follow",
            "target": "nearest",
            "bientity_condition": {
                "type": "apoli:in_entity_set",
                "set": "example:bodyguard/master"
            },
            "range": 32,
            "teleport_distance": 24
        }
    ],
    "targets": [
        {
            "type": "apoli:defend",
            "protect": "nearest",
            "protect_condition": {
                "type": "apoli:in_entity_set",
                "set": "example:bodyguard/master"
            },
            "range": 32
        }
    ],
    "never_target": {
        "type": "apoli:in_entity_set",
        "set": "example:bodyguard/master"
    }
}
```

The mob follows the entity stored in its `example:bodyguard/master` [entity set](/docs/datapack/powers/entity_set), attacks anything that hurts that entity or gets hit by it, and never turns on it.
