---
title: "Mob Pathing (Power Type)"
description: "Changes where a mob is willing to walk when it works out a path."
navigation_title: "Mob Pathing"
---

Changes how a mob plans its paths: how high it climbs, how far it drops, which blocks it walks on, avoids or treats as walls, and how much each kind of ground costs it. It works with the mob's own AI and with goals from [`apoli:mob_ai`](/docs/datapack/powers/mob_ai). On a player that `apoli:mob_ai` moves, it also decides whether the player may break and place blocks on the way.

Type ID: `apoli:mob_pathing`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `jump_height` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _optional_ | How many blocks up the mob plans to climb in one jump, rounded down, up to 8. This only changes the plan, so give the mob a way to reach that height too, such as Jump Boost. |
| `drop_height` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _optional_ | How far down the mob is willing to drop, rounded down, up to 256. Without it, the mob keeps its own limit, which is 3 blocks for most mobs. |
| `airborne_pathing` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether the mob keeps following its path while it is in the air. Normally a walking mob only follows a path while it stands on something. |
| `airborne_reach` | [Float](/docs/datapack/data-types/float) | `4.0` | With `airborne_pathing`, a point on the path counts as reached while the mob is up to this many blocks above it. |
| `walkable` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | The mob only walks where this passes for the block under it or the block it stands in, such as a carpet. Water, lava and open air aren't checked. |
| `blocked` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | Blocks this passes for count as walls, and the mob paths around them. |
| `avoid` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | `[]` | Blocks the mob would rather not touch. Each object has a `block_condition` (required) and a `penalty` (default `8.0`). The penalty is added to the cost of a step onto or into a matching block, so a higher penalty makes the mob go further out of its way. A negative penalty means never. Only the first 30 count. |
| `penalties` | [Object](/docs/datapack/data-types/object) | `{}` | Replaces the mob's own cost for kinds of ground, with the kind as the key and the cost as the value. `0` is free and a negative cost means never. The kinds are listed below. |
| `repath_interval` | [Integer](/docs/datapack/data-types/integer) | `0` | While the mob is following a path, it works the path out again every this many ticks, so it notices blocks that changed. `0` turns this off. |
| `allow_break` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Players moved by `apoli:mob_ai` only. Whether the player may break blocks in the way. |
| `allow_place` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Players moved by `apoli:mob_ai` only. Whether the player may place blocks to bridge gaps and climb. |
| `allow_parkour` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Players moved by `apoli:mob_ai` only. Whether the player may jump across gaps. |
| `allow_sprint` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Players moved by `apoli:mob_ai` only. Whether the player may sprint. |
| `throwaway` | [Array](/docs/datapack/data-types/array) of [Identifiers](/docs/datapack/data-types/identifier) | dirt, cobblestone, netherrack, cobbled deepslate and stone | Players moved by `apoli:mob_ai` only. The items the player may place from their inventory with `allow_place`. |
| `never_break` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | Players moved by `apoli:mob_ai` only. Blocks the player must never break, even with `allow_break`. |

The kinds of ground for `penalties` are `blocked`, `open`, `walkable`, `walkable_door`, `trapdoor`, `powder_snow`, `danger_powder_snow`, `fence`, `lava`, `water`, `water_border`, `rail`, `unpassable_rail`, `danger_fire`, `damage_fire`, `danger_other`, `damage_other`, `door_open`, `door_wood_closed`, `door_iron_closed`, `breach`, `leaves`, `sticky_honey`, `cocoa` and `damage_cautious`. A `minecraft:` prefix is allowed.

When more than one of these powers applies to a mob, only the first one counts.

## Examples

```json
{
    "type": "apoli:mob_pathing",
    "penalties": {
        "water": 0,
        "water_border": 0
    },
    "avoid": [
        {
            "block_condition": {
                "type": "apoli:in_tag",
                "tag": "minecraft:flowers"
            },
            "penalty": -1
        }
    ]
}
```

The mob walks through water as happily as over land, and never steps on flowers.

```json
{
    "type": "apoli:mob_pathing",
    "jump_height": 3,
    "drop_height": 10,
    "repath_interval": 40
}
```

The mob plans paths up three-block walls and down ten-block drops, and checks its path again every two seconds. Pair it with Jump Boost so the mob can make the climbs.

```json
{
    "type": "apoli:mob_pathing",
    "allow_break": true,
    "allow_place": true,
    "never_break": {
        "type": "apoli:in_tag",
        "tag": "minecraft:beds"
    }
}
```

Given to a player alongside an `apoli:mob_ai` power, this lets the goals dig through walls and bridge gaps with dirt or cobblestone from the player's inventory, but never break a bed.
