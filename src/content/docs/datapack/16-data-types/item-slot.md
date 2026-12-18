---
title: "Item Slot (Data Type)"
description: "A string that names a slot of an entity's or container's inventory."
navigation_title: "Item Slot"
---

A [String](/docs/datapack/data-types/string) that names a slot of an entity's or a container's inventory.

> [!TIP]
> Use the `container.<slot_number>` slots for the slots of an [apoli:inventory](/docs/datapack/powers/inventory) power.

## Slots

| Name | Valid `<slot_number>` | Mapped index |
| --- | --- | --- |
| `armor.chest` | | 102 |
| `armor.feet` | | 100 |
| `armor.head` | | 103 |
| `armor.legs` | | 101 |
| `container.<slot_number>` | 0 to 53 | 0 to 53 |
| `enderchest.<slot_number>` | 0 to 26 | 200 to 226 |
| `horse.<slot_number>` | 0 to 14 | 500 to 514 |
| `horse.armor` | | 401 |
| `horse.saddle` | | 400 |
| `hotbar.<slot_number>` | 0 to 8 | 0 to 8 |
| `inventory.<slot_number>` | 0 to 26 | 9 to 35 |
| `player.crafting.<slot_number>` | 0 to 3 | 500 to 503 |
| `player.cursor` | | 499 |
| `villager.<slot_number>` | 0 to 7 | 300 to 307 |
| `weapon.mainhand` | | 98 |
| `weapon.offhand` | | 99 |
| `weapon` | | 98 |

## Player screen slots

`player.cursor` is the item a player holds on the mouse cursor while a screen is open. `player.crafting.0` to `player.crafting.3` are the four slots of the 2×2 crafting grid in the player's inventory screen. Both only hold items while the screen is open, because closing it moves their items back into the inventory. Apoli accepts both names on 1.20.1 as well, where the `/item` command has neither.

The crafting grid shares indices 500 to 503 with `horse.0` to `horse.3`. On a player they are the crafting grid, and on a horse, donkey or llama they are its chest slots.

## Examples

```json
"slot": "weapon.mainhand"
```

This is the entity's main hand slot.

```json
"slot": "player.cursor"
```

This is the item on the player's cursor while a screen is open, such as a sword picked up in the inventory and not yet put down.

```json
"slots": [
    "container.0",
    "container.1",
    "container.2",
    "container.3",
    "container.4",
    "container.5",
    "container.6",
    "container.7",
    "container.8"
]
```

These are slots 0 to 8 of a container. They can also stand for a player's hotbar slots 0 to 8, since those map to the same indices.
