---
title: "Standing On (Block Condition Type)"
description: "Checks whether the block is the one the entity is standing on."
navigation_title: "Standing On"
---

Checks whether the block is the one the entity is standing on. The entity has to be on the ground, and the block has to be the one that holds it up, as described on [apoli:on_block](/docs/datapack/entity-conditions/on_block).

Type ID: `apoli:standing_on`

## Fields

This condition has no fields.

The condition needs to know which entity is asking, so it only passes where a block condition runs on behalf of an entity. That covers the block conditions of powers that react to a player using, placing or breaking a block, such as [apoli:action_on_block_use](/docs/datapack/powers/action_on_block_use), and the `block_condition` of [apoli:on_block](/docs/datapack/entity-conditions/on_block). Where no entity is involved, the condition is false. It works for any entity, players and mobs alike.

## Examples

```json
{
    "type": "apoli:action_on_block_use",
    "block_condition": {
        "type": "apoli:standing_on"
    },
    "entity_action": {
        "type": "apoli:add_velocity",
        "y": 1.2
    }
}
```

This launches the player upwards when they right-click the block they are standing on.
