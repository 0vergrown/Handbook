---
title: "Play Sound (Block Action Type)"
description: "Plays a sound event from the centre of the block."
navigation_title: "Play Sound"
---

Plays a sound event from the centre of the block, so the sound of a raycast hit, a landed projectile or a placed block comes from that spot. Every player in range hears it, including the one who ran the action.

Type ID: `apoli:play_sound`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `sound` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | The ID of the sound event to play. It can be a sound that only a resource pack's `sounds.json` defines, and players without that pack hear nothing. |
| `index` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | _optional_ | Which of the sound event's sound files to play, counting from `0` in the order `sounds.json` lists them. Leave it out to pick one at random, as Minecraft does. An index past the end of the list also picks at random. An expression reads the entity that ran the action. |
| `category` | [String](/docs/datapack/data-types/string) | `"block"` | The sound category, which decides which volume slider applies. Accepts `"master"`, `"music"`, `"record"`, `"weather"`, `"block"`, `"hostile"`, `"neutral"`, `"players"`, `"ambient"` or `"voice"`. |
| `volume` | [Float](/docs/datapack/data-types/float) | `1.0` | The volume of the sound. Above `1.0` it also stretches the range past 16 blocks, so `2.0` is heard up to 32 blocks away. |
| `pitch` | [Float](/docs/datapack/data-types/float) | `1.0` | The pitch of the sound. |

## Examples

```json
"entity_action": {
    "type": "apoli:raycast",
    "distance": 24,
    "entity": false,
    "block_action": {
        "type": "apoli:play_sound",
        "sound": "minecraft:block.amethyst_block.chime",
        "pitch": 1.4
    }
}
```

The chime plays where the ray meets a block, so players standing near that block hear it even when the caster is out of earshot.

```json
"entity_action": {
    "type": "apoli:block_action_at",
    "block_action": {
        "type": "apoli:play_sound",
        "sound": "minecraft:block.bell.use",
        "category": "record",
        "volume": 2.0
    }
}
```

A bell rings from the block at the entity's feet, on the Jukebox/Note Blocks slider, and carries 32 blocks.
