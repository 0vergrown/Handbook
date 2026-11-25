---
title: "Menus from JSON, and themed origin screens"
description: "Apoli 1.137.0 adds apoli:gui for building menus in a data pack, Origins 1.53.0 lets origins and layers change the look of their screens, and five bugs are fixed."
date: 2026-11-24
author: Overgrown
---

This is Apoli 1.137.0 and Origins 1.53.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. There are two features, menus built from data and themed origin screens, and a batch of fixes that mostly came from people running real packs. Update the client, the server and Origins together, because both mods changed what they send over the network.

## Menus with apoli:gui

[apoli:gui](/docs/datapack/powers/gui) is a power that opens a menu you describe in JSON. A list of elements puts [images](/docs/datapack/data-types/gui-image), [buttons](/docs/datapack/data-types/gui-button), [sliders](/docs/datapack/data-types/gui-slider), [entity previews](/docs/datapack/data-types/gui-entity) and [item slots](/docs/datapack/data-types/gui-slot) on a box in the middle of the screen, and the player's inventory can sit underneath like it does in a chest.

I didn't want to write a fake inventory, so the menu is a real Minecraft container. The slots are vanilla slots, which means syncing, shift-clicking, dragging and the item on the cursor all behave the way players expect without Apoli redoing any of it. Buttons go through the same packet the enchanting table uses for its three choices. Everything the server has to tell the screen, like which elements are visible and how full a progress bar is, rides on the same synced data a furnace uses for its flame and arrow. The only packet of my own is the one that carries a slider's position.

Conditions on elements are checked on the server every tick while the menu is open, so you can hide a button until the player has enough of a resource, or gray it out with `press_condition`. Buttons can run an action when pressed, every tick while held, and when let go.

Sliders were the part I spent the longest on. When one moves, its value is the `slider` variable in any expression and `$(slider)` in a command, so `"command": "attribute @s minecraft:generic.scale base set $(slider)"` does what it looks like. [apoli:slider](/docs/datapack/entity-conditions/slider) reads the value later, from anywhere.

With `memory` on, which is the default, the items in the slots and the slider values are saved on the player and come back the next time the menu opens.

### Reading and changing slots

There's an `apoli:item_in_gui` condition and an `apoli:change_item_in_gui` action, but they aren't new types. Apoli already had a condition and an action that read and change a power's inventory, so the GUI's slots plug into those, and the two new IDs are aliases for [apoli:inventory](/docs/datapack/entity-conditions/inventory) and [apoli:inventory_action](/docs/datapack/entity-actions/inventory_action) aimed at a menu. Everything those types could do to an inventory power, like counting, replacing, modifying or dropping, works on a menu too. `inventory_types` on the condition also takes a single value now, instead of only a list.

[apoli:open_gui](/docs/datapack/entity-actions/open_gui) opens a menu from any trigger, so an item or a block can open one. It's another name for `apoli:open_station`, which now opens GUI powers as well as station powers.

## Themed origin screens

Origins has had seasonal themes for a while: rainbow in June, hallow in October, frigid at Christmas. Now an origin or a layer can pick its own with `custom_gui`. Name a theme, like `"custom_gui": "origins:frigid"`, or swap single pieces such as the border, the name plate or the impact dots. An origin's choice wins over its layer's, and the layer's wins over the season.

The textures can come from a resource pack, and missing pieces fall back one level at a time, so a theme that only draws a new background and border still gets working scroll bars. `impact_name` changes the word in the impact tooltip, for origins that want something stronger than "High". The details are on the [Custom GUIs](/docs/datapack/origins/custom-gui) page.

## Fixes

### Custom models that jittered

Some [apoli:custom_model_render](/docs/datapack/powers/custom_model_render) geometry shook in place, worse during moves, and it only happened in some packs. The packs where it happened draw the same model twice: once for the body and once for a glowing layer on top. Apoli timed each model's animation per model, so the two powers shared one clock, and each one restarted the clip for the other every frame. The clip never got past its first fraction of a second, which is what the shaking was. Each power keeps its own clock now, and two powers that pick the same clip at the same time still play it in step.

### Arachnid cobwebs and water

The Arachnid's webbing places a temporary cobweb with [apoli:ghost_block](/docs/datapack/block-actions/ghost_block). Ghost blocks already refused mining, explosions and pistons, but flowing water could still wash them away, and a washed-away cobweb dropped string like a real one. Put a mob in a water stream and you had a free string farm. Water and lava now flow around ghost blocks, and when a ghost block expires, the fluids next to it flow into the gap.

### Riptide with ignore_fluid

[apoli:ignore_fluid](/docs/datapack/powers/ignore_fluid) hides water from the entity's movement, and a Riptide trident checks whether the player is in water, so it refused to work. The trident sees the water again, and the power still ignores it for everything else.

### Fireballs that stopped mid-air

On 1.20.1, a fireball or small fireball fired with [apoli:fire_projectile](/docs/datapack/powers/fire_projectile) slowed to a stop a couple of seconds after leaving. Fireballs keep pushing themselves forward every tick, and the way Apoli spawned them on 1.20.1 left that push at zero, so only the air drag was left. They get the same push a ghast's fireball gets now. On 1.21.1 they were already fine.

### First-person hand particles

Particles with `model_part` set to a hand show up at the hand on your own screen in first person. That position ignored poses from [apoli:modify_player_model](/docs/datapack/powers/modify_player_model) animations, so with an animated arm the particles appeared somewhere next to it. In a test with a fist-raising animation the old spot was about a tenth of a block off. They now go where the hand is actually drawn, animation included.

## Before you update

- Update the client, the server and Origins together.
- A ghost block now stops fluids. A pack that relied on water clearing ghost blocks needs another way to remove them, such as a shorter duration.
