---
title: "Can Be Used (Block Condition Type)"
description: "Checks whether right-clicking the block does something."
navigation_title: "Can Be Used"
---

Checks whether right-clicking the block does something, like opening a crafting table or a door, or pressing a button.

Type ID: `apoli:can_be_used`

## Fields

This condition has no fields.

The condition reads the block and its current state. Some blocks only react in certain states, and they pass only while in them: sweet berry bushes with ripe berries, cave vines with glow berries, lit candles, full beehives and bee nests, and redstone dust laid as a dot or a cross. Iron doors and iron trapdoors fail because only redstone opens them, and fences fail because all a right-click does there is tie leads.

A block that needs a particular item in the hand still passes, since right-clicking it with that item does something. Cauldrons, flower pots, jukeboxes, lecterns, campfires, TNT and pumpkins all pass. So do blocks that only operators or creative players can use, such as command blocks, structure blocks and light blocks. Blocks from other mods pass when their own block class handles the right-click.

> [!NOTE]
> Interactions that belong to the held item don't count, such as stripping a log with an axe or tilling dirt with a hoe. Neither do right-click events that another mod listens for, because the block itself never handles them.

## Examples

```json
"block_condition": {
    "type": "apoli:can_be_used"
}
```

This passes for any block that does something when right-clicked.

```json
{
    "type": "apoli:prevent_block_use",
    "block_condition": {
        "type": "apoli:can_be_used"
    }
}
```

This [`apoli:prevent_block_use`](/docs/datapack/powers/prevent_block_use) power stops the player from opening, pressing or toggling anything, while they can still place blocks against stone, dirt and other plain blocks.
