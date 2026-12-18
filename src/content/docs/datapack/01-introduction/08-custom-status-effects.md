---
title: Custom status effects
description: Define new status effects in a data pack. While an entity has one, it holds the powers the effect lists.
---

A data pack can add its own status effects. Each one is a real status effect with its own ID, so `/effect give`, potions, [`apoli:apply_effect`](/docs/datapack/entity-actions/apply_effect) and the [`apoli:status_effect`](/docs/datapack/entity-conditions/status_effect) condition all accept it. While an entity has the effect, it also holds the powers the effect lists.

## Defining an effect

Put a file in `data/<namespace>/effects/<name>.json`. The file's path is the effect's ID, so `data/example/effects/frenzy.json` defines `example:frenzy`.

```json
{
    "type": "beneficial",
    "powers": [
        "example:frenzy_speed",
        "example:frenzy_strength"
    ],
    "r": 0.85,
    "g": 0.15,
    "b": 0.1,
    "name": "Frenzy"
}
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `type` | [String](/docs/datapack/data-types/string) | _required_ | The effect's category: `beneficial`, `harmful` or `neutral`, written in lower case or all upper case (`HARMFUL`). It sets the colour of the effect's line in potion tooltips and which row the effect sits in on the HUD. |
| `powers` | [Array](/docs/datapack/data-types/array) of [Identifier](/docs/datapack/data-types/identifier) | _required_ | The powers an entity holds while it has the effect. An empty array makes an effect with no powers. |
| `amplifier_powers` | [Object](/docs/datapack/data-types/object) | _optional_ | Powers that take the place of `powers` from a given level upwards. Each key is an amplifier written as a string from `"0"` to `"255"`, where `"0"` is level I and `"1"` is level II, and each value is an [Array](/docs/datapack/data-types/array) of [Identifier](/docs/datapack/data-types/identifier). See [Powers by level](#powers-by-level). |
| `r` | [Float](/docs/datapack/data-types/float) | `0` | Red part of the effect's colour, from `0` to `1`. |
| `g` | [Float](/docs/datapack/data-types/float) | `0` | Green part of the effect's colour, from `0` to `1`. |
| `b` | [Float](/docs/datapack/data-types/float) | `0` | Blue part of the effect's colour, from `0` to `1`. |
| `name` | [String](/docs/datapack/data-types/string) | _optional_ | The effect's display name, used as plain text everywhere. Leave it out to use a translation instead (see [Name and icon](#name-and-icon)). |
| `icon` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | A different sprite for the effect's icon (see [Name and icon](#name-and-icon)). |
| `loading_priority` | [Integer](/docs/datapack/data-types/integer) | `0` | When more than one data pack has a file with this ID, the one with the highest `loading_priority` is used. On a tie, the pack that loads later wins. |

The colour tints the effect's particles and any potion that carries it. Values outside the range from `0` to `1` are clamped, and leaving all three out gives black.

## Using it

Once the data pack is loaded, the effect works anywhere Minecraft expects a status effect:

```mcfunction
effect give @s example:frenzy 30 1
effect clear @s example:frenzy
give @s minecraft:potion[potion_contents={custom_effects:[{id:"example:frenzy",duration:600}]}]
```

The last command gives a potion of the effect. To make that potion in a brewing stand, add a [brewing recipe](/docs/datapack/introduction/brewing-recipes#potions-that-grant-powers) for it.

In an Apoli action, use it like any other [Status Effect Instance](/docs/datapack/data-types/status-effect-instance):

```json
{
    "type": "apoli:apply_effect",
    "effect": {
        "effect": "example:frenzy",
        "duration": 200,
        "amplifier": 0
    }
}
```

## How the powers are granted

- When the effect is applied, the entity is granted each power in `powers` (or the list from `amplifier_powers` for the effect's level), with the source `apoli:effect/<namespace>/<path>`, so `example:frenzy` grants from `apoli:effect/example/frenzy`. Mobs get them too, even if they had no powers before. The source is separate from every power ID, so a power that happens to share the effect's ID keeps its own grants when the effect ends.
- When the effect ends, those powers are revoked. That covers the effect running out, milk, `/effect clear`, [`apoli:clear_effect`](/docs/datapack/entity-actions/clear_effect) and death. A player who respawns does not keep them.
- Only the effect's own grant is removed. If an origin, a command or another effect also granted the same power, the entity keeps it.
- Applying the effect again while it is active follows Minecraft's usual rules: a stronger or longer instance replaces the current one. The powers are not granted a second time, unless the level changes and `amplifier_powers` lists other powers for the new level.
- A power ID that does not exist is skipped, and the log says which effect listed it.

## Powers by level

`amplifier_powers` gives an effect different powers at different levels. The entity holds the list under the highest key that isn't above the effect's amplifier, and below the lowest key it holds `powers`.

```json title="data/example/effects/wounded.json"
{
    "type": "harmful",
    "powers": [
        "example:wounded_slowness"
    ],
    "amplifier_powers": {
        "1": [
            "example:wounded_slowness",
            "example:wounded_bleeding"
        ]
    },
    "r": 0.55,
    "g": 0.05,
    "b": 0.05,
    "name": "Wounded"
}
```

Wounded I (amplifier `0`) grants `example:wounded_slowness`, and Wounded II and every level above it grant both powers.

The powers follow the effect's level as it changes. A stronger instance switches to its list straight away, and when it runs out and a weaker instance that was still running underneath takes over, the entity goes back to the weaker list. A power listed for both levels stays granted through the switch, so its added and removed actions don't run again. Each list replaces `powers` for its levels, so repeat any power that the higher levels should keep, as the example does with `example:wounded_slowness`.

The [apoli:status_effect](/docs/datapack/entity-conditions/status_effect) condition can also read the level from inside a power with `min_amplifier`. Apoli sends every entity's effects to the players around it, so that works in powers checked on the client too, such as the ones that change how the entity looks. Use `amplifier_powers` when each level should hold different powers, and the condition when one power only needs to check the level.

## Name and icon

With no `name`, the effect's name comes from the translation key `effect.<namespace>.<path>`, for example `effect.example.frenzy`. Add that key to a resource pack's language file to name and translate the effect. With `name` set, that text is shown everywhere (the inventory, potion tooltips, `/effect` messages) and the translation key is not used.

The icon is drawn from the status effect sprite sheet, which reads `assets/<namespace>/textures/mob_effect/`. With no `icon`, the sprite is the one named after the effect, so `example:frenzy` uses `assets/example/textures/mob_effect/frenzy.png`. Set `icon` to use a different sprite from the same folder. For example, `"icon": "example:rage"` uses `assets/example/textures/mob_effect/rage.png`, which is handy when several effects should share one picture. The textures come from a resource pack on each player's client, because the data pack only runs on the server.

## Reloading

Effect files load with the rest of the data pack, before functions, powers, loot tables and advancements are read. Any of those can refer to a custom effect by ID, even on the first start.

`/reload` rebuilds the whole set. Every custom effect that is active on a loaded entity is removed first, along with the powers it granted. If an effect should outlast a reload, apply it again afterwards. While a reload is running, and until every connected player has received the new list, custom effects can't be applied. The attempt fails the same way it does for an immune mob. If the reload fails, the previous set of effects is put back.

## Multiplayer

The server sends its custom effects to each player's client when they join and after every `/reload`. Players don't need the data pack. They only need a resource pack if you use custom icons or translations. Every player must run the same Apoli version as the server.

## Turning it off

Server owners who don't want data packs adding status effects can switch the feature off in `config/apoli-effects.json`:

```json
{
    "enabled": false
}
```

With `enabled` set to `false`, `effects` folders are ignored and nothing is registered. The file is created with `"enabled": true` on first start. The setting is read once, so restart the server after changing it.

> [!NOTE]
> A custom effect costs exactly what its powers cost. The same powers granted by an origin cost the same, and the effect adds nothing per tick on top. The only extra work happens during `/reload`, which checks every loaded entity once for custom effects to remove, and only when custom effects exist.

> [!WARNING]
> Minecraft 1.20.1 saves active effects by number, not by name. Custom effects are numbered in ID order after every other status effect. Adding or removing an effect file, or a mod that adds status effects, can shift those numbers, and an entity saved with one custom effect may then load with its neighbour. On 1.20.1, clear custom effects (or wait for them to run out) before changing the set. Minecraft 1.21 saves effects by name and is not affected.
