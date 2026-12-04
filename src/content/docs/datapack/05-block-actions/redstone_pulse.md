---
title: "Redstone Pulse (Block Action Type)"
description: "Sends a short redstone signal into a block, or makes a position give one out, without placing or changing a block."
navigation_title: "Redstone Pulse"
---

Sends a short redstone signal into a block, or makes a position give one out, without placing or changing any block. The pulse is invisible and ends by itself after `duration` ticks.

Type ID: `apoli:redstone_pulse`

Anything that reacts to redstone sees the pulse the way it sees a lever, because vanilla and modded blocks ask the world for their power the same way. Pistons, redstone wire, lamps, doors, TNT and the machines of other mods all respond to it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | [String](/docs/datapack/data-types/string) | `receive` | `receive` powers the block itself, so a piston extends, a door opens and wire lights up. `emit` makes the position give out power as if a redstone block stood there for a moment, and it works on air too. |
| `strength` | [Integer](/docs/datapack/data-types/integer) | `15` | The signal strength, from 1 to 15. |
| `duration` | [Integer](/docs/datapack/data-types/integer) | `4` | How long the pulse lasts, in ticks, from 1 to 72000. |
| `strong` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Whether the power also passes through a solid block, the way a lever's power passes through the block it is mounted on. With `receive` on a solid block, that block then powers everything beside it. |
| `sides` | A direction or an [Array](/docs/datapack/data-types/array) of directions | _optional_ | The sides the power comes in through with `receive`, or goes out of with `emit`: `down`, `up`, `north`, `south`, `west` and `east`. Without it, every side is used. |

## How it behaves

A new pulse at a position that already has a pulse in the same mode extends it. The pulse keeps the higher strength and the longer time left, gains the new sides, and becomes strong if either pulse was.

The action only runs on the server. Pulses are held in memory and aren't saved, so one that is still running when the server stops doesn't come back. While no pulse is running, the signal checks return straight away, so the action costs nothing until it is used.

## Examples

```json
{
  "type": "apoli:action_on_key_press",
  "key": "key.origins.primary_active",
  "cooldown": 40,
  "entity_action": {
    "type": "apoli:raycast",
    "distance": 12,
    "block": true,
    "entity": false,
    "block_action": {
      "type": "apoli:redstone_pulse"
    }
  }
}
```

Pressing the key powers the block the holder is looking at, up to 12 blocks away, for four ticks. The key has a two-second cooldown.

```json
{
  "type": "apoli:action_over_time",
  "interval": 4,
  "entity_action": {
    "type": "apoli:block_action_at",
    "block_action": {
      "type": "apoli:offset",
      "y": -1,
      "action": {
        "type": "apoli:redstone_pulse",
        "mode": "emit",
        "duration": 6
      }
    }
  }
}
```

The block under the holder gives out power for as long as the power is active. The pulse is renewed every four ticks and lasts six, so the signal never drops while the holder stands still, and it follows them as they move.
