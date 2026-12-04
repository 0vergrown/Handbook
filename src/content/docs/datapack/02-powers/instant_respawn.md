---
title: "Instant Respawn (Power Type)"
description: "Skips the death screen for the holder, like the immediate respawn game rule but for one player."
navigation_title: "Instant Respawn"
---

Skips the death screen, so the holder respawns right away. It is the per-player version of the `doImmediateRespawn` game rule, in the same way [apoli:keep_inventory](/docs/datapack/powers/keep_inventory) is for `keepInventory`. Other players still see the death screen.

Type ID: `apoli:instant_respawn`

## Fields

_None._ The power takes the fields every power takes, and `condition` is the useful one here. It is checked at the moment the holder dies, and when it fails the death screen shows as usual.

## How it works

The client keeps its own immediate respawn setting, and the server normally sends it only when a player joins and when the game rule changes. With this power, the server sends the holder their own value right before their death packet. The value is on when the game rule is on or the power is active, and off otherwise. The game rule works as it does without the power.

## Examples

```json
{
  "type": "apoli:instant_respawn"
}
```

The holder never sees the death screen.

```json
{
  "type": "apoli:instant_respawn",
  "condition": {
    "type": "apoli:dimension",
    "dimension": "minecraft:the_nether"
  }
}
```

The death screen is skipped only when the holder dies in the Nether.
