---
title: "Collided Horizontally (Entity Condition Type)"
description: "Checks whether the entity is bumping into a block sideways, such as walking into a wall."
navigation_title: "Collided Horizontally"
---

Checks whether the entity is colliding with a block sideways, such as walking into a wall.

The server doesn't track this for players, so a player's client reports it instead. It does so while one of the player's powers uses this condition, and a check on the server trails the real collision by the player's ping.

Type ID: `apoli:collided_horizontally`

## Fields

This condition has no fields.

## Examples

```json
"condition": {
    "type": "apoli:collided_horizontally"
}
```
