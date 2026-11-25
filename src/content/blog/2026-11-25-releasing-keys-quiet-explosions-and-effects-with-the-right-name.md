---
title: "Releasing keys, quiet explosions and effects with the right name"
description: "Apoli 1.138.0 makes the explode actions silent, lets key releases work on keys a player is holding, fixes custom effects showing the wrong name and icon, and reviews the station and advancement powers."
date: 2026-11-25
author: Overgrown
---

This is Apoli 1.138.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. Most of it is fixes for things people ran into on their own servers, plus one change to how explosions work and a closer look at the two community pull requests that added station powers and `apoli:action_on_advancement`. Update the client and the server together, because the way custom effects are sent changed.

## Explosions are only the blast now

The three `apoli:explode` actions used to play the vanilla explosion sound and throw the vanilla explosion particles every time. That was fine until you wanted a fire blast that crackles, or a sonic boom with no smoke at all, and there was no way to switch the default off.

Now the action is just the explosion: blocks break, entities take damage and get knocked back, fires start if you asked for them, and that's it. You add the sound and the particles yourself with `apoli:play_sound` and `apoli:spawn_particles` next to it. The [entity](/docs/datapack/entity-actions/explode), [bi-entity](/docs/datapack/bientity-actions/explode) and [block](/docs/datapack/block-actions/explode) pages each end with an example that puts the vanilla look back, so a pack that liked the old behaviour needs three extra lines.

Knockback on players still works the way it did. The vanilla explosion packet was what pushed the player on their own screen, so Apoli now sends that push on its own.

## Letting go of a key

`/apoli:key release` and `apoli:force_key_pressed` with `release: true` only ended a forced hold. If the player was holding the key themselves, nothing happened, which made `apoli:key release @p key.use` useless for the obvious job of interrupting someone eating or drawing a bow.

A release now lets go of the key on the player's client too. It stays up while they keep holding the button, key repeat included, and works again as soon as they let go and press it. The [action page](/docs/datapack/entity-actions/force_key_pressed) has the eating example.

`apoli:prevent_key_press` had the opposite problem. Whenever a block started or ended it let go of every key on the keyboard, so a power that only blocked jumping also stood you up from sneaking and stopped you mid-swing. It now only touches the keys it blocks, and when the block ends it throws away the presses that queued up instead of firing them all at once.

## Custom effects with the wrong name and icon

This one came in as "players get the right effect but the inventory shows a different one", with no way to reproduce it. The effect itself really was right. The name and icon were wrong because the client and the server disagreed about which number stood for which custom effect.

Effects travel over the network as a number, and Apoli registers custom effects on each side separately, so each side counts them in its own order. Two common things knock the order out of line. A server that runs `/reload` after adding an effect whose name sorts before the existing ones gives it the next free number, while anyone who joins afterwards counts it first. And playing the same pack in singleplayer before joining a server leaves the effects registered on your client in a different order. I reproduced the first case: the server applied Effect B and the client drew Effect A.

The server now sends each effect's number along with it, and the client moves its effects to match. The reporter was on 1.124.0, so this is new in 1.138.0 and older versions still have it.

## Smaller fixes

`attribute[...]` in an [expression](/docs/datapack/data-types/expression) treated an attribute ID that isn't registered as a load error, so the whole field was dropped and the power printed nothing. It reads `0` now, as the page always said, and the log warns once so a typo still gets noticed.

A projectile that spawns overlapping an entity now hits it on its first tick. Vanilla's projectile collision only notices an entity when the projectile flies into it from outside, so anything standing on the spot a projectile started from was safe. Elemental Bendings' Earth Kick showed it best: kick the block a mob is standing on, and the rock came up through the mob's legs and flew off without touching it.

Translucent models under a shader pack depend on the pack, and some packs keep every entity opaque until you turn on a setting for it. Bliss calls it Translucent Entities and ships with it off, and with it off even a vanilla slime looks solid. With it on, the texture's own transparency worked but the `alpha` field didn't, because Bliss ignores opacity that comes from the tint. Apoli now bakes `alpha` into a copy of the texture whenever a shader pack is running, which I checked with Bliss and Rethinking Voxels. The [Render Type](/docs/datapack/data-types/render-type#with-shader-packs) page has the details.

## The two pull requests

[apoli:action_on_advancement](/docs/datapack/powers/action_on_advancement) needed very little. It hooks the moment an advancement is completed, which is the right place for it, and NeoForge already uses its own advancement event. It now skips its setup entirely for players who don't have the power. Recipe unlocks count as advancements, so a power with no filter runs for every recipe a player unlocks.

The station powers, [apoli:furnace](/docs/datapack/powers/furnace) and [apoli:brewing_stand](/docs/datapack/powers/brewing_stand), were already built on vanilla's screens, recipes and fuel, so I kept that and fixed a few things around it. A furnace could stack a cooked item onto a different-looking stack of the same item, which vanilla doesn't allow. Every save of a station's contents also sent the whole inventory to the player's client, which never reads it, every few seconds while it cooked. That packet is gone. The furnace also no longer looks up its recipe twice on the ticks where its input changes or an item finishes, and a player with a station power no longer allocates anything every tick just to check whether it exists. Neither power had a page, and neither did [apoli:station_state](/docs/datapack/entity-conditions/station_state), so all three have one now.
