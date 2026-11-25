---
title: "FastWorkbench, AppleSkin, spells, guns and vector maths"
description: "Apoli 1.139.0 makes crafting powers work with FastWorkbench and FastSuite, shows modified food in AppleSkin, adds types for Spell Engine and for Point Blank and TACZ guns, and teaches expressions to work with vectors."
date: 2026-11-25
author: Overgrown
---

This is Apoli 1.139.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. It started with a bug report about FastWorkbench and grew into a round of mod compatibility: AppleSkin, Spell Engine, and two gun mods, Vic's Point Blank and Timeless and Classics Zero. Expressions also learned to do vector maths. Update the client and the server together, because the network version changed.

## Crafting powers with FastWorkbench

The report was short: with FastWorkbench installed, `apoli:modify_crafting` did nothing, not even a power that only gives a point of experience per craft. I reproduced it on NeoForge with that exact power and got zero experience from a normal take and zero from a shift-click.

FastWorkbench replaces the vanilla code that updates a crafting grid. It batches every change in a tick into one update, reuses the last recipe while it still matches, and does shift-click crafting with its own result slot that never calls back into vanilla's. Apoli's crafting hooks sat in exactly the vanilla code FastWorkbench skips. Worse, the power-gated recipes of `apoli:recipe` were checked there too, so with FastWorkbench a player without the power could craft them.

Apoli now hooks FastWorkbench's own update and shift-click loop. The result override, `item_action`, the after-crafting actions and the recipe gate all work again, and since the hooks sit inside the batched update, Apoli does its work once per update on the recipe FastWorkbench already found. With FastSuite, the power recipes get its parallel recipe matching for free. Apoli clears FastSuite's recipe lists after it adds power recipes, so they're included when the lists are rebuilt. The [FastWorkbench and FastSuite](/docs/compat/fast-workbench/overview) page has the details.

While testing that, I found the same power misbehaving in vanilla. A shift-click hands the crafting slot an empty stack, because the item has already moved into the inventory, so an `item_condition` checking the crafted item always failed on shift-click. It now checks the item that was crafted.

## AppleSkin shows the real numbers

A food that `apoli:modify_food` doubles still showed its normal values in AppleSkin's tooltip and hunger preview. AppleSkin has an event for exactly this, and Apoli now fills it in with the same modifiers it uses when you eat. A tagged steak that a power doubles shows 16 hunger instead of 8. It works on all three versions, and the [AppleSkin page](/docs/compat/appleskin/overview) notes the one thing it can't do yet, which is items made edible by `apoli:edible_item`.

## Spell Engine

[Spell Engine](/docs/compat/spell-engine/overview) gets twelve types: powers that react when the holder casts a spell or a spell hits something, one for being hit by a spell, one that stops casting, one that skips cooldowns and item costs, and one that gives spells for as long as the power is active. There are actions to cast a spell and clear cooldowns, conditions for casting, cooldowns and known spells, and a damage condition for spell damage, so the existing damage powers cover "takes less damage from fire spells".

The question I spent longest on was whether Apoli should let you write whole spells in its own format. I don't think it should. Spell Engine already handles cast times, targeting, delivery, particles, the hotbar and spell books, and copying all of that would be slower and worse. What a pack wants from Apoli is the effect, so Apoli plugs into the two places Spell Engine leaves open. A spell's `CUSTOM` impact can name any `apoli:function`, and that function runs on each target. A spell's target conditions can use `apoli:power`, or an Apoli entity or bi-entity condition written straight into the spell file. You get Spell Engine's casting with Apoli's actions and conditions.

## Guns

The [gun types](/docs/compat/guns/overview) work with both Point Blank and TACZ. There are powers for gun damage dealt and taken, the headshot multiplier, fire rate, recoil, aiming, firing, and effects on each shot and where bullets hit blocks, plus conditions for aiming, for holding a gun and for gun damage. TACZ is NeoForge only, because it has no Fabric version.

Each type works through what the mod already does. TACZ posts events for its hits and shots, so damage, headshots and firing go through those, and its time between shots is changed where TACZ works it out on both sides. Point Blank has no events, and its source isn't public, so I read the released jars to find where it deals damage, times shots and applies recoil, and Apoli hooks those spots. Effects on the entity a bullet hits didn't need a new power at all: `apoli:action_on_hit` with the new `apoli:gun` damage condition already does it, headshots included.

## Vectors in expressions

[Expressions](/docs/datapack/data-types/expression#vectors) can build and combine vectors now. `pos`, `eye_pos`, `velocity` and `look` are vectors, with the usual `target_` and `actor_` prefixes, and there are `vec`, `length`, `normalize`, `dot`, `cross`, `distance` and friends. A field that wants a number takes anything that ends in one, like `length(velocity)` or `(look * 2).y`, and fields that take a vector, including a new `vector` field on `apoli:add_velocity`, take the whole thing as one string. A dash in the direction you look is now `"vector": "look * 1.5"`.

Under the hood the vector maths is worked out when the power loads, so a vector expression costs about the same as writing the three parts by hand. The one catch was randomness: `look * rUni(1, 2)` would have rolled a different number for each part and bent the direction, so a random value a vector uses more than once is now rolled once for the whole vector.

## Testing

I tested FastWorkbench, FastSuite, AppleSkin, Spell Engine, Point Blank and TACZ with the released jars on a NeoForge server, and Spell Engine, Point Blank and AppleSkin again on Fabric 1.20.1, where those mods ship older builds. Fake players crafted and cast spells, the gun tests went through each mod's own damage and firing code, and the numbers came out where they should, such as a Point Blank headshot going from 10.5 to 28 damage with a doubled base and one extra headshot multiple. With FastWorkbench installed and the new hooks turned off, the same test gave zero experience again, which is how I know the fix and the bug line up.
