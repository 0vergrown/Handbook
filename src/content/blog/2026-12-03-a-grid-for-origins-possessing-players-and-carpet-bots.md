---
title: "A grid for origins, possessing players and Carpet bots"
description: "Origins 1.55.0 adds a grid screen for choosing an origin and an API for screens from other mods. Apoli 1.144.0 lets possession work on players, fixes firework rockets in fire_projectile, adds mod to expressions and gets along with Carpet's bots."
date: 2026-12-03
author: Overgrown
---

This is Apoli 1.144.0 and Origins 1.55.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. Origins gets the bigger origin screen people kept asking for, and a way for other mods to add screens without mixins. Apoli gets possession of players, two bug fixes from reports, and support for Carpet's fake players. Update both mods together, as usual.

## A grid for choosing origins

[Alternate Origin GUI](https://github.com/UltrusBot/AltOriginGui) by UltrusBot is one of the most popular Origins add-ons. It replaces the one-at-a-time choose screen with a panel that shows the whole layer as a grid, next to the usual origin window. It was made for Apace's Origins, and Alpha's Everything Addon has a port of it. Origins now has it built in, under the MIT License it was released with.

It's off by default. Set Selection Screen to Grid in the Origins config, from Mod Menu or Catalogue on Fabric or the Config button in NeoForge's mod list, or put `"selection_screen": "origins:grid"` in the config file. The panel has a search box that matches names and IDs, a sort button for impact, name and pack, and pages once a layer has more than 35 origins. When the window is too small for both the panel and the origin window, it quietly goes back to arrows.

The original drew the panel from one texture sheet. Here every piece is its own file, the same way the rest of the origin screen already works: background, border, four slot states, the impact markers with their hover versions, the random icon and the sort button. A layer's `custom_gui` theme can ship a `grid` folder to retexture the panel, and anything it leaves out comes from the default grid. The [custom GUI guide](/docs/datapack/origins/custom-gui#the-grid-screen) lists every file with its size and position.

## Screens from other mods

Custom origin screens come up a lot, and until now the only way to make one was to mixin into Origins' own screen. Origins 1.55.0 has a small registry for them instead. A mod registers a choose screen or a view screen under an ID, and it shows up in the Origins config next to Classic and Grid, on both loaders, with no config code of its own.

A choose screen gets an `OriginSelection` with everything it needs: the layer, the origins this player can pick in display order, the random pick, the title, and one call that sends the choice and moves on to the next layer. The classic and grid screens are open classes with protected hooks, so a layout that only changes the search or adds a panel can extend one and override a method or two. Buttons can go onto any Origins screen through Fabric's and NeoForge's own screen events. [Origins screens](/docs/addon/api/origins-screens) has the full API and examples.

If the factory for a screen throws, Origins logs it and opens the classic screen, so a broken add-on can't leave a player stuck without a way to choose.

## Possessing a player

[apoli:possess](/docs/datapack/bientity-actions/possess) refused players until now. It works on them now, in a different way from mobs. A player you possess keeps control of their own body, and you watch through their eyes like a spectator, with your own body following them unseen. You can't attack, mine or use items while you watch, and ordinary damage doesn't reach you.

The mind control part is left to data packs. Give the target an [apoli:prevent_key_press](/docs/datapack/powers/prevent_key_press) with the [apoli:possessed](/docs/datapack/entity-conditions/possessed) condition and they can only look around while someone is inside. The possess page ends with that power.

## Firework rockets in fire_projectile

A rocket fired with [apoli:fire_projectile](/docs/datapack/powers/fire_projectile) went off on its first tick, right in the shooter's face. There were two causes. A rocket made from its entity type has no fuse, because vanilla only sets one when the rocket comes from the item, so it burst at once. And rockets call their hit code every tick with a result that says they hit nothing, which Apoli took as a real miss: `bientity_action_on_miss` ran straight away and blocked the real one later, and `reflective` bounced the rocket off thin air on every tick.

Rockets now get the fuse vanilla would give them, which `LifeTime` in `tag` can still override. The miss action runs when a rocket bursts in the air, and only a real block hit bounces it. The [Firework rockets](/docs/datapack/powers/fire_projectile#firework-rockets) section has the fuse lengths and an example that leaves a blast wherever the rocket bursts.

## mod in expressions

FLD10 wrote `floor(resource(fld10:loop_timer)/20) mod 60` and got "unknown variable 'mod'". Expressions had `#` for the remainder, but `mod` is what most people reach for, so it's an operator now. It binds as tightly as `*` and `/`, so `10 mod 4 + 1` is `3`.

The report also crashed the server. That came from `apoli:function`, which used to read arguments with `use_expressions` while the action ran. Apoli already reads them when the pack loads, so a broken expression shows up as a load error for that power instead.

## Carpet bots

People use Carpet's `/player` bots to test origins with a second body, and `/reload` failed as soon as one was online, with "Reload failed; keeping old data". After a reload, Apoli sends every player the list of loaded powers. A bot has no client to agree on the chunked version of that packet, so it got the old single packet, and on 1.20.1 that packet is checked against the 1 MiB limit the moment it's built. A big modpack goes over it, and the error escaped the reload. Bots are skipped now, and a send that fails for one player is logged without stopping the reload for everyone else.

The rest of the bot support uses what was already there. `/apoli:key` presses a bot's keys on the server, the same way it does for mobs. Dev mode works on a bot, and the player who turned it on reads the commands the bot's powers run. With Carpet installed, `/apoli:dev_mode bots` toggles every bot at once. Bots never get the choose screen, `/origin gui` skips them, and they take origins from `/origin set` and `/origin random` like a mob does. The [Carpet page](/docs/compat/carpet/overview) covers all of it.

On Carpet's `/tick`: on 1.21.1 Carpet already uses vanilla's tick manager, which is the one Apoli's server scope drives, so there was nothing to hand over. On 1.20.1 vanilla has no tick rate at all, so the server scope of [apoli:tick_rate](/docs/datapack/entity-actions/tick_rate) and [apoli:modify_tick_rate](/docs/datapack/powers/modify_tick_rate) now goes through Carpet's `/tick` when Carpet is installed. Carpet only changes the whole server, so rates for one entity, chunk or dimension stay with Apoli.

## Smaller things

The gilded theme drew origin icons a pixel low on its name plate. A name plate can now say where its icon goes, in an `origins:name_plate` section of its `.mcmeta` file, and the gilded one moves it up by one.

On the Handbook side, the macros page showed a raw Markdown link where the link to `apoli:function` should have been. Every note box that opened with a link had the same problem, and all seven are fixed. Note box headings are no longer in capitals. The WoodWalkers section is now sorted into powers, actions and conditions like the other compat sections, and the bi-entity form of `apoli:switch_shape` has its own page.
