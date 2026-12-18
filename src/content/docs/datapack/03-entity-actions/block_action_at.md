---
title: "Block Action At (Entity Action Type)"
description: "Runs a block action at the entity's position, at an offset from it, at world coordinates or at a saved location."
navigation_title: "Block Action At"
---

Runs a block action on one block. By default that's the block at the entity's feet, and the position fields move it to an offset, to fixed world coordinates or to a location saved earlier with [apoli:save_location](/docs/datapack/entity-actions/save_location). The entity stays the actor of the block action wherever the block is.

Type ID: `apoli:block_action_at`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `block_action` | [Block Action Type](/docs/datapack/block-actions) | _required_ | The block action to run. |
| `location` | [String](/docs/datapack/data-types/string) | _optional_ | The name of a location the entity saved with [apoli:save_location](/docs/datapack/entity-actions/save_location). The block is found from that spot and in its dimension, even when the entity is somewhere else. Nothing happens if the entity has no location by that name. |
| `x`, `y`, `z` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `0` | The offset to the block, measured from the entity, or from the saved location when `location` is set. With `relative` set to `false` they are world coordinates instead. |
| `relative` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether `x`, `y` and `z` are an offset (`true`) or world coordinates (`false`). `relative_to_position` is accepted as an alias. With `false` and a `location`, the coordinates are used in the saved location's dimension. |
| `space` | [Space](/docs/datapack/data-types/space) | `world` | Which axes the offset is measured along. The `local` spaces turn with the entity, or with the rotation stored in the saved location when `location` is set, so `z: 2` in `local_horizontal_normalized` is two blocks ahead of the way the entity faced when it saved the spot. Ignored when `relative` is `false`. |
| `loaded_chunks_only` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the action is skipped when the block's chunk isn't loaded. |

> [!WARNING]
> With `loaded_chunks_only` set to `false`, a block in an unloaded chunk loads that chunk on the server thread, and generates it if it doesn't exist yet. That can stall the server, so leave it on unless you know the chunk is loaded.

## Examples

```json
"entity_action": {
    "type": "apoli:block_action_at",
    "block_action": {
        "type": "apoli:set_block",
        "block": "minecraft:sand"
    }
}
```

This runs [apoli:set_block](/docs/datapack/block-actions/set_block) to place a sand block at the entity's feet.

```json
"entity_action": {
    "type": "apoli:block_action_at",
    "location": "example:camp",
    "y": -1,
    "block_action": {
        "type": "apoli:set_block",
        "block": "minecraft:campfire"
    }
}
```

This places a campfire in the block under the spot the entity saved as `example:camp`, even after the entity has walked off or changed dimension.

```json
"entity_action": {
    "type": "apoli:block_action_at",
    "space": "local_horizontal_normalized",
    "z": "2 + 1",
    "block_action": {
        "type": "apoli:bonemeal"
    }
}
```

This bonemeals the block three blocks in front of the entity, with the distance written as an expression.
