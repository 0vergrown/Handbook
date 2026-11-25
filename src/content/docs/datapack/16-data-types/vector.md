---
title: "Vector (Data Type)"
description: "An object with X, Y and Z values, for a point or a direction in space."
navigation_title: "Vector"
---

An [Object](/docs/datapack/data-types/object) with the X, Y and Z coordinates of a point in space.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x` | [Float](/docs/datapack/data-types/float) | `0.0` | The X coordinate. |
| `y` | [Float](/docs/datapack/data-types/float) | `0.0` | The Y coordinate. |
| `z` | [Float](/docs/datapack/data-types/float) | `0.0` | The Z coordinate. |

## Written as a list or an expression

A field whose parts take [expressions](/docs/datapack/data-types/expression) also accepts the three parts as a list, `[0.5, "health / 20", 0.5]`, or the whole vector as one expression string, such as `"look * 2"`. See [Vectors](/docs/datapack/data-types/expression#vectors) for what the string can contain. These fields work that way: the `spread` and `speed` of [apoli:spawn_particles](/docs/datapack/entity-actions/spawn_particles) and its [block action](/docs/datapack/block-actions/spawn_particles), the `spread` of [apoli:particle](/docs/datapack/powers/particle), the `radius` of [apoli:raycast](/docs/datapack/entity-actions/raycast) and its [bi-entity condition](/docs/datapack/bientity-conditions/raycast), and the `vector` field of [apoli:add_velocity](/docs/datapack/entity-actions/add_velocity) and its [bi-entity action](/docs/datapack/bientity-actions/add_velocity).

## Examples

```json
"entity_action": {
    "type": "apoli:spawn_particles",
    "particle": {
        "type": "minecraft:block",
        "params": "minecraft:redstone_block"
    },
    "count": 16,
    "speed": 0.0,
    "force": true,
    "spread": {
        "x": 3.0,
        "y": 0.0,
        "z": 3.0
    }
}
```

A Spawn Particles entity action that spreads particles over a flat area of about 5×0×5 blocks, covering 25 blocks.

```json
"entity_action": {
    "type": "apoli:spawn_particles",
    "particle": "minecraft:flame",
    "count": 10,
    "speed": "look * 0.3",
    "spread": [0.1, 0.1, 0.1]
}
```

This shoots a short jet of flames the way the entity is looking, with the spread written as a list.
