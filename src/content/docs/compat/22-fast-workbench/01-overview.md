---
title: FastWorkbench and FastSuite
description: "How apoli:modify_crafting and power-gated recipes work through FastWorkbench's crafting grid and FastSuite's recipe matching."
---

[FastWorkbench](https://modrinth.com/mod/fastworkbench) takes over how crafting grids update, and [FastSuite](https://modrinth.com/mod/fastsuite) replaces the recipe manager with one that matches recipes on several threads. Both are performance mods by Shadows_of_Fire, and Apoli runs its crafting powers inside their code instead of beside it.

This integration is behaviour-gated and adds no types. Install either mod and [apoli:modify_crafting](/docs/datapack/powers/modify_crafting) and [apoli:recipe](/docs/datapack/powers/recipe) keep working as they do without it.

> [!NOTE]
> Both integrations are for NeoForge 1.21.1. The 1.20.1 versions of FastWorkbench and FastSuite are Forge mods, and Apoli has no Forge build.

## FastWorkbench

FastWorkbench replaces the vanilla code that looks up a recipe every time a grid slot changes. It collects the changes from one tick into a single update, keeps using the last recipe while it still matches, and handles shift-click crafting with its own loop and its own result slot.

Apoli hooks those replacements, so everything [apoli:modify_crafting](/docs/datapack/powers/modify_crafting) does still happens:

| Field | Where it runs with FastWorkbench |
| --- | --- |
| `result`, `item_action` | On the item FastWorkbench builds for the result slot, so the preview shows the changed item and that is the item the player takes. Shift-click crafting changes each crafted item the same way. |
| `item_action_after_crafting`, `entity_action`, `block_action` | When the player takes the result, by clicking or by shift-clicking. A shift-click runs them once for every item crafted. |
| `recipe`, `item_condition` | Checked against the recipe FastWorkbench has selected and the item it built. |

Power-gated recipes stay gated. FastWorkbench's recipe lookup goes through the same check as vanilla's, so a player without the [apoli:recipe](/docs/datapack/powers/recipe) power never sees its result, and a recipe FastWorkbench kept from an earlier update is dropped once the player can no longer craft it.

Because the hooks sit in FastWorkbench's batched update, Apoli does its work once per update, on the recipe FastWorkbench already has, instead of on every slot change.

## FastSuite

FastSuite splits the recipes of each type into lists that it matches in parallel. Apoli's recipe lookups for power-gated recipes go through the recipe manager, so FastSuite speeds them up with no extra setup.

Apoli adds the recipes of [apoli:recipe](/docs/datapack/powers/recipe) powers after the data packs load. FastSuite builds its lists the first time a recipe type is looked up, so Apoli clears them once it has added its recipes, and the next lookup builds them again with the power recipes included.
