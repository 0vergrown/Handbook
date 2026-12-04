---
title: Carpet
description: "How Apoli and Origins treat Carpet's fake players, dev mode for bots, and Carpet's /tick on Minecraft 1.20.1."
---

[Carpet](https://github.com/gnembon/fabric-carpet) on Fabric and its NeoForge port, [Carpet: NeoForged](https://github.com/chililisoup/neoforge-carpet), add fake players: bots spawned with `/player <name> spawn` that the server treats as real players. They are a quick way to test powers and origins on a second body without a second account. Apoli and Origins recognise these bots on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1.

This integration is behaviour-gated and adds no types. The one command it adds, `apoli:dev_mode bots`, is only registered when Carpet is installed.

## Bots in Apoli

A bot holds and runs powers like any player, and every power, action and condition treats it as one. The differences come from the bot having no game client:

- Apoli doesn't send the list of loaded powers to bots, since they have no client to use it.
- [`apoli:key`](/docs/datapack/commands/key) and [`apoli:force_key_pressed`](/docs/datapack/entity-actions/force_key_pressed) press a bot's keys on the server, the way they do for a mob, so its [`apoli:action_on_key_press`](/docs/datapack/powers/action_on_key_press) powers fire without a client to report the key.

```mcfunction
player Bot spawn
apoli:key press Bot key.origins.primary_active
```

This spawns a bot and makes it use its primary ability.

## Dev mode for bots

[`apoli:dev_mode`](/docs/datapack/commands/dev-mode) works on a bot. A bot has no chat to read, so the player who turns dev mode on for it reads for it: the commands its powers run are echoed to that player with the bot's name in front, as in `[Bot] /say hello`. The bot's cooldowns read `0` like anyone else's in dev mode, and outlines and report lines go to every real player with dev mode on in that dimension, as they always do.

```mcfunction
apoli:dev_mode Bot
apoli:dev_mode bots
```

`apoli:dev_mode bots` toggles every Carpet bot on the server at once. It turns dev mode on for all of them, or off when they all have it already, and the player who runs it reads their commands. With no bots online it fails with a message.

## Origins on bots

A bot holds origins exactly like a player. It has no screen to choose with, so it gets them the way a [mob](/docs/datapack/commands/origin#mobs) does: from `/origin set`, `/origin random` or an action such as [origins:grant_origin](/docs/datapack/origins/grant_origin).

- A bot never gets the choose origin screen. When it joins, layers with a default or automatically chosen origin fill in as usual, and the rest stay empty.
- `/origin gui` skips bots and leaves their origins alone. Run on nothing but bots, it fails and points to `/origin set`.
- An Orb of Origin used by a bot clears its origins as it would for anyone, and the bot has no screen to pick new ones. An orb that carries an origin sets that origin directly, so it works on a bot.

```mcfunction
origin set Bot origins:origin origins:avian
origin random Bot origins:origin
```

The first line makes the bot an Avian, and the second rerolls it to a random origin.

## Carpet's /tick on Minecraft 1.20.1

Minecraft 1.20.1 has no tick rate of its own, and Carpet adds one with its `/tick` command. With Carpet installed, `scope: server` in [`apoli:tick_rate`](/docs/datapack/entity-actions/tick_rate) and `target: server` in [`apoli:modify_tick_rate`](/docs/datapack/powers/modify_tick_rate) drive Carpet's tick rate, freezing, stepping and sprinting, the same way they drive vanilla's `/tick` on 1.21.1. Without Carpet, the server scope does nothing on 1.20.1 and logs a warning once.

On Minecraft 1.21.1, Carpet and its NeoForge port use vanilla's tick manager, which is the one Apoli drives there anyway, so Carpet's `/tick` and Apoli's server scope always agree.

Carpet's `/tick` only changes the whole server. For a single entity, a chunk or a dimension, use Apoli's [`/tick entity` and `/tick chunk`](/docs/datapack/commands/tick) or the powers and actions above.
