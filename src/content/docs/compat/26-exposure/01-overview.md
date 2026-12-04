---
title: Exposure
description: "Powers, actions and conditions for Exposure's cameras and photographs, and pictures taken by a power."
---

[Exposure](https://modrinth.com/mod/exposure) adds cameras, film and photographs. Apoli's types react to pictures taken with an Exposure camera, take pictures without one, and act on the places and entities a photograph shows.

These types are registration-gated: they only exist with Exposure loaded, and without it a power that uses them fails to load.

| Mod | Fabric 1.20.1 | Fabric 1.21.1 | NeoForge 1.21.1 |
| --- | --- | --- | --- |
| Exposure | Yes | Yes | Yes |

## Types

| Type | Kind | What it does |
| --- | --- | --- |
| [`apoli:action_on_picture`](/docs/compat/exposure/action_on_picture) | Power | Runs actions when the holder takes a picture. |
| [`apoli:action_when_pictured`](/docs/compat/exposure/action_when_pictured) | Power | Runs actions when the holder appears in someone's picture. |
| [`apoli:prevent_picture`](/docs/compat/exposure/prevent_picture) | Power | Keeps the holder out of pictures. |
| [`apoli:action_on_picture_click`](/docs/compat/exposure/action_on_picture_click) | Power | Runs actions on what the holder clicks in a photograph. |
| [`apoli:take_picture`](/docs/compat/exposure/take_picture) | Entity action | Takes a picture from any entity's view or any spot. |
| [`apoli:picture_action`](/docs/compat/exposure/picture_action) | Entity action | Runs actions on the entities and places a held picture shows. |
| [`apoli:teleport_to_picture`](/docs/compat/exposure/teleport_to_picture) | Entity action | Teleports the entity to the place a held picture shows. |
| [`apoli:update_picture`](/docs/compat/exposure/update_picture) | Item action | Takes a picture again so it shows the place as it is now. |
| [`apoli:pictured`](/docs/compat/exposure/pictured) | Bi-entity condition | Checks whether the target is in the actor's picture. |
| [`apoli:picture`](/docs/compat/exposure/picture) | Item condition | Checks what a picture shows and where it was taken. |

## What a picture remembers

Every picture taken with an Exposure camera or [apoli:take_picture](/docs/compat/exposure/take_picture) records where it was taken from and which way the camera faced, the block the camera pointed at up to 100 blocks away, called its center, and the living entities in the frame, nearest first. An Exposure camera records up to 10 of them and [apoli:take_picture](/docs/compat/exposure/take_picture) up to 16. The types on this page read those records, so a photograph keeps working as a link to that place and those entities long after it was taken.

An entity in a picture is found again by its UUID. It has to still be loaded somewhere on the server for actions to reach it.

While actions from [apoli:picture_action](/docs/compat/exposure/picture_action), [apoli:teleport_to_picture](/docs/compat/exposure/teleport_to_picture) and [apoli:action_on_picture_click](/docs/compat/exposure/action_on_picture_click) run, [expressions](/docs/datapack/data-types/expression) can read these variables:

| Variable | Value |
| --- | --- |
| `picture_x`, `picture_y`, `picture_z` | The position the action is about, such as the spot `at` names or the entity that was clicked. |
| `picture_age` | How many real seconds ago the picture was taken. |
| `picture_subjects` | How many entities the action found in the picture. |

## Who draws the image

The server can't draw pictures, so a player's game draws them and sends the image back. [apoli:take_picture](/docs/compat/exposure/take_picture) asks the player whose view it uses, or the holder, or the nearest player within view distance of the spot. When no player is close enough the picture fails, and it also fails when the image hasn't come back within 10 seconds, plus 3 more for each extra picture taken at once.
