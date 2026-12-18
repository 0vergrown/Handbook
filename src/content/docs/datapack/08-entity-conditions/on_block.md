---
title: "On Block (Entity Condition Type)"
description: "Checks whether the entity is standing on the ground, optionally on a block that passes a condition."
navigation_title: "On Block"
---

Checks whether the entity is standing on the ground, optionally on a block that passes a block condition.

Type ID: `apoli:on_block`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `block_condition` | [Block Condition Type](/docs/datapack/block-conditions) | _optional_ | The block under the entity's feet must pass this condition. Without it, the condition only checks that the entity is on the ground. |

The block it checks is the one holding the entity up, which Minecraft tracks for every entity on the ground. That is usually the block under the entity's feet. On a block lower than a full cube, such as soul sand, mud, farmland, a slab or a carpet, the entity stands inside that block's space, so the block itself is checked and not the one beneath it. An entity standing on the edge of a block over a gap is checked against the block at the edge, even when its centre is over the gap.

## Examples

```json
"condition": {
    "type": "apoli:on_block"
}
```

This checks whether the entity is on the ground.

```json
"condition": {
    "type": "apoli:on_block",
    "block_condition": {
        "type": "apoli:block",
        "block": "minecraft:grass_block"
    }
}
```

This checks whether the entity is standing on a grass block.
