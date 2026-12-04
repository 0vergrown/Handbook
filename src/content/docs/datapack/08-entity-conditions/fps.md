---
title: "FPS (Entity Condition Type)"
description: "Compares the player's frames per second, in checks that run on their client."
navigation_title: "FPS"
---

Compares the frames per second of the player's game.

Type ID: `apoli:fps`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _required_ | How the frame rate is compared with `compare_to`. |
| `compare_to` | [Float](/docs/datapack/data-types/float) | _required_ | The frame rate to compare with. |

> [!WARNING]
> A dedicated server has no frame rate, so there this condition always fails. It works in checks that run on the player's client, such as the condition of an [apoli:modify_fov](/docs/datapack/powers/modify_fov) power, and in singleplayer. On a world opened to LAN, checks the server runs read the host's frame rate for every player.

## Examples

```json
"condition": {
  "type": "apoli:fps",
  "comparison": ">=",
  "compare_to": 30
}
```

This passes while the game draws at least 30 frames per second, which suits an effect that's too heavy for slow computers.
