---
title: "Action On Advancement (Power Type)"
description: "Runs an entity action when the player completes an advancement."
navigation_title: "Action On Advancement"
---

Runs an entity action on the player each time they complete an advancement, either any advancement or only the ones you pick. The action runs once, at the moment the last criterion is met.

Type ID: `apoli:action_on_advancement`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_action` | [Entity Action Type](/docs/datapack/entity-actions) | _required_ | The action to run on the player. |
| `advancement` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Only this advancement runs the action. Without it, every advancement does. |
| `category_root` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Only advancements in the tab whose root advancement has this ID run the action, such as `minecraft:story/root` or `minecraft:adventure/root`. |

The power reacts to completing an advancement and nothing else. Advancements a player already had when they joined don't run it again, and progress that doesn't finish an advancement doesn't run it. Only players have advancements, so the power does nothing on other entities.

> [!WARNING]
> Recipe unlocks are advancements too, in the tab rooted at `minecraft:recipes/root`, and a player completes dozens of them early in a world. Without `advancement` or `category_root`, the action runs for every one of them.

## Examples

```json
{
    "type": "apoli:action_on_advancement",
    "advancement": "minecraft:story/mine_diamond",
    "entity_action": {
        "type": "apoli:add_xp",
        "levels": 5
    }
}
```

Mining the first diamond gives the player five experience levels on top of the advancement itself.

```json
{
    "type": "apoli:action_on_advancement",
    "category_root": "minecraft:adventure/root",
    "entity_action": {
        "type": "apoli:heal",
        "amount": 6
    }
}
```

Every advancement the player completes in the Adventure tab heals them three hearts.
