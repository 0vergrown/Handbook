---
title: "Shader packs, darkness mods and a crash with Sinew"
description: "Apoli 1.136.0 makes night vision, apoli:shader and modify_fog get along with Iris, Chloride, Polytone and Vista, and fixes a startup crash with Sinew."
date: 2026-11-24
author: Overgrown
---

This is Apoli 1.136.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. It's a compatibility release. Most of it came out of reports about rendering mods, and the last fix is a crash at startup next to Sinew. Packs don't need any changes.

## Night vision with shader packs and darkness mods

[apoli:night_vision](/docs/datapack/powers/night_vision) used to work by brightening the lightmap, the small texture the game uses to light the world. That's fine in vanilla, but most shader packs never look at that texture. They light the world themselves and read a `nightVision` value that Iris and Oculus fill in by asking the game how strong the player's night vision is. Apoli never answered that question, so with a shader pack on, the power did nothing.

It answers it now, so the strength you set shows up in shader packs the way the Night Vision effect does.

Two other mods had the same blind spot. Chloride's True Darkness pulls the lightmap back down to its own darkness target unless the player has the Night Vision effect, so any mode other than Vanilla undid the power. Chloride now stands down while the power is active, like it does for the effect. Polytone's custom lightmaps replace the game's lightmap code completely, and they now pick up the power's strength too.

## apoli:shader next to Vista

The report here came with a video of the shader flickering and smearing, but only when [apoli:shader](/docs/datapack/powers/shader) applied it. The same shader file through another mod looked fine.

The game has one slot for a post-processing effect, and Apoli used to put its shader in that slot and put it back whenever something replaced it. Vista uses Moonlight to manage that slot, and every tick Moonlight wraps whatever is in it inside a new combined effect. Apoli saw an effect it didn't recognise twenty times a second and rebuilt its shader from scratch each time, and that rebuild is the flicker in the video.

Apoli now keeps its shader to itself and draws it right after whatever is in the game's slot. Nothing can knock it out any more, and the two effects stack. Spectating a creeper while a shader power is active shows both the creeper view and your shader, and Vista's viewfinder lenses work the same way.

That changes what `toggleable` means. With `false`, F4 used to block every post effect from toggling. Now it only keeps the power's shader on, and F4 still toggles everything else.

## Fog colour with shader packs

[apoli:modify_fog](/docs/datapack/powers/modify_fog) now sets its colour before anything reads it. Iris takes a snapshot of the fog colour to paint the sky, and depending on the order mods loaded in, that snapshot could happen before Apoli changed the colour. Now it always sees the power's colour, and so do the `fogColor`, `fogStart` and `fogEnd` uniforms packs read.

A lot of popular packs, Complementary Reimagined, Photon and Bliss among them, build their own overworld fog and sky and ignore the game's fog colour. With those packs the colour won't show in the overworld, and nothing on Apoli's side can change that. Packs that use the vanilla values, like MakeUp Ultra Fast for its horizon or Solas for modded fog, follow the power.

## The Sinew crash

Sinew and Apoli both changed the same number in the player's movement code: how much using an item slows you down. The tool both mods used lets only one mod change a given spot, so whichever loaded second was skipped. Sinew requires its changes to apply, so being skipped crashed the game at startup.

Apoli now adjusts that number in a way that doesn't lock anyone else out. Sinew's change runs first and Apoli's runs on the result, whichever mod loads first. I also went through the rest of Apoli for spots that locked other mods out the same way and changed all of them, with the same behaviour as before: bee anger, the phasing in-wall overlay and sprint swimming speed everywhere, plus gravity, entity reach and the crafting result on 1.20.1.

While I was in the bee code I also fixed a 1.20.1 slip where [apoli:prevent_bee_anger](/docs/datapack/powers/prevent_bee_anger) ran its `bientity_action` for every bee, even the ones its conditions didn't calm. It now runs only for the bees the power kept calm, like it already did on 1.21.1.
