---
title: "Prevent Spawn Point (Power Type)"
description: "Stops beds, respawn anchors, /spawnpoint or other mods from setting the holder's respawn point."
navigation_title: "Prevent Spawn Point"
---

Stops the holder's respawn point from being set. Each way of setting it can be refused on its own, so a power can rule out beds and still allow respawn anchors.

Type ID: `apoli:prevent_spawn_point`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | [String](/docs/datapack/data-types/string) or [Array](/docs/datapack/data-types/array) of Strings | _optional_ | Which ways of setting the respawn point are refused, from the table below. Without it, all of them are. |
| `message` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | Shown above the hotbar when a new respawn point is refused. It isn't shown when the respawn point wouldn't have changed, such as when the holder sleeps in the bed they already spawn at. |

| `source` | What it covers |
| --- | --- |
| `bed` | Sleeping in a bed. |
| `respawn_anchor` | Using a charged respawn anchor. |
| `command` | `/spawnpoint`. A command that names several players still sets the respawn point of the others. |
| `other` | Anything else that sets a respawn point, such as another mod. |

The holder can still sleep through the night in a bed. Clearing a respawn point is never refused, the respawn point carries over on death and when leaving the End, and [apoli:modify_player_spawn](/docs/datapack/powers/modify_player_spawn) isn't affected.

## Examples

```json
{
  "type": "apoli:prevent_spawn_point",
  "source": "bed",
  "message": { "text": "Beds can't hold your spirit.", "color": "red" }
}
```

Beds never set the holder's respawn point, and the holder is told why when they sleep in a new one.

```json
{
  "type": "apoli:prevent_spawn_point"
}
```

No bed, respawn anchor, command or mod can move the holder's respawn point.
