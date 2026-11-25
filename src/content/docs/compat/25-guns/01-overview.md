---
title: Guns
description: "Gun damage, headshots, aiming, fire rate, recoil and shot effects for Vic's Point Blank and Timeless and Classics Zero."
---

[Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) and [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) (TACZ) add firearms. Apoli registers one set of types that works with both, and each type acts through the mod's own systems: TACZ's gun events and property cache, and Point Blank's damage, aiming and firing code.

These types are registration-gated: they exist when either mod is loaded, and without both of them a power that uses them fails to load.

| Mod | Fabric 1.20.1 | Fabric 1.21.1 | NeoForge 1.21.1 |
| --- | --- | --- | --- |
| Vic's Point Blank | Yes | Yes | Yes |
| Timeless and Classics Zero | No | No | Yes |

TACZ has no Fabric version, and its 1.20.1 version is a Forge mod.

## Types

| Type | Kind | What it does |
| --- | --- | --- |
| [`apoli:modify_gun_damage`](/docs/compat/guns/modify_gun_damage) | Power | Changes the damage of the holder's guns. |
| [`apoli:modify_gun_damage_taken`](/docs/compat/guns/modify_gun_damage_taken) | Power | Changes gun damage the holder takes. |
| [`apoli:modify_head_shot_damage`](/docs/compat/guns/modify_head_shot_damage) | Power | Changes the headshot multiplier of the holder's guns. |
| [`apoli:modify_gun_fire_rate`](/docs/compat/guns/modify_gun_fire_rate) | Power | Changes how fast the holder's guns fire. |
| [`apoli:modify_gun_recoil`](/docs/compat/guns/modify_gun_recoil) | Power | Changes the recoil of the holder's guns. |
| [`apoli:prevent_aim`](/docs/compat/guns/prevent_aim) | Power | Stops the holder from aiming down sights. |
| [`apoli:prevent_gun_fire`](/docs/compat/guns/prevent_gun_fire) | Power | Stops the holder from firing. |
| [`apoli:action_on_gun_fire`](/docs/compat/guns/action_on_gun_fire) | Power | Runs actions on each shot the holder fires. |
| [`apoli:action_on_gun_block_hit`](/docs/compat/guns/action_on_gun_block_hit) | Power | Runs actions where the holder's bullets hit a block. |
| [`apoli:aiming`](/docs/compat/guns/aiming) | Entity condition | Checks whether the entity is aiming a gun. |
| [`apoli:gun`](/docs/compat/guns/gun) | Item condition | Checks whether an item is a gun. |
| [`apoli:gun`](/docs/compat/guns/gun_damage) | Damage condition | Checks whether damage came from a gun. |

## Bullet hits

Gun damage is normal damage, so the existing hit types already react to it. Use [apoli:action_on_hit](/docs/datapack/powers/action_on_hit), [apoli:action_when_hit](/docs/datapack/powers/action_when_hit) or [apoli:modify_damage_taken](/docs/datapack/powers/modify_damage_taken) with the [apoli:gun](/docs/compat/guns/gun_damage) damage condition to run effects on the entity a bullet hits, or to resist bullets.

```json title="data/my_pack/powers/incendiary_rounds.json"
{
  "type": "apoli:action_on_hit",
  "damage_condition": { "type": "apoli:gun", "headshot": true },
  "bientity_action": {
    "type": "apoli:target_action",
    "action": { "type": "apoli:set_on_fire", "duration": 4 }
  }
}
```

This sets anything the holder headshots on fire for four seconds.

## Where each mod is hooked

| Type | Point Blank | TACZ |
| --- | --- | --- |
| Damage and headshot powers | The base damage and headshot multiplier in its hit code, before distance falloff | The base damage and headshot multiplier in its hurt event, before the armor piercing split |
| `apoli:modify_gun_fire_rate` | The rounds per minute the client uses to time shots | The time between shots, worked out the same way on the client and the server |
| `apoli:modify_gun_recoil` | The recoil multiplier of the camera and gun kick when a shot starts | The recoil multiplier of the camera kick |
| `apoli:prevent_aim` | The client, when aiming starts | Aiming on both sides, and an aim already held is released |
| `apoli:prevent_gun_fire` | The client, when the trigger is pulled | Its shoot event, on both sides |
| `apoli:action_on_gun_fire` | The server, once per shot it accepts | Its post-fire event on the server |
| `apoli:action_on_gun_block_hit` | Bullets and projectiles that hit a block | Bullets that hit a block |

> [!NOTE]
> Point Blank decides when a gun fires on the client and the server trusts it, so fire rate, recoil, aiming and fire prevention for Point Blank run on the client. The holder's client sees the power because Apoli syncs powers to every player.
