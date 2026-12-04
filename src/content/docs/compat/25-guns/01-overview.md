---
title: Guns
description: "Gun damage, headshots, aiming, fire rate, recoil, handling, reloads, ammo and shot effects for Vic's Point Blank and Timeless and Classics Zero."
---

[Vic's Point Blank](https://modrinth.com/mod/vics-point-blank) and [Timeless and Classics Zero](https://modrinth.com/mod/timeless-and-classics-zero) (TACZ) add firearms. Apoli registers one set of types that works with both, and each type acts through the mod's own systems: TACZ's gun events and property cache, and Point Blank's damage, aiming and firing code.

These types are registration-gated: they exist when either mod is loaded, and with neither of them a power that uses them fails to load. The two melee types only exist with TACZ, because Point Blank guns have no melee attack to hook.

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
| [`apoli:modify_gun`](/docs/compat/guns/modify_gun) | Power | Changes the spread, aim time, bullet speed, range and other handling of the holder's guns, and can save ammo. |
| [`apoli:prevent_gun_fire`](/docs/compat/guns/prevent_gun_fire) | Power | Stops the holder from firing. |
| [`apoli:prevent_gun_reload`](/docs/compat/guns/prevent_gun_reload) | Power | Stops the holder from reloading. |
| [`apoli:prevent_gun_melee`](/docs/compat/guns/prevent_gun_melee) | Power | Stops the holder's melee attacks with guns. TACZ only. |
| [`apoli:action_on_gun_fire`](/docs/compat/guns/action_on_gun_fire) | Power | Runs actions on each shot the holder fires. |
| [`apoli:action_on_gun_block_hit`](/docs/compat/guns/action_on_gun_block_hit) | Power | Runs actions where the holder's bullets hit a block. |
| [`apoli:action_on_gun_hit`](/docs/compat/guns/action_on_gun_hit) | Power | Runs actions on each entity the holder's bullets hit. |
| [`apoli:action_on_gun_kill`](/docs/compat/guns/action_on_gun_kill) | Power | Runs actions on each entity the holder kills with a gun. |
| [`apoli:action_on_gun_reload`](/docs/compat/guns/action_on_gun_reload) | Power | Runs actions when the holder starts or finishes reloading. |
| [`apoli:action_on_gun_melee`](/docs/compat/guns/action_on_gun_melee) | Power | Runs actions on the holder's melee attacks with guns. TACZ only. |
| [`apoli:refill_ammo`](/docs/compat/guns/refill_ammo) | Entity action | Loads rounds into the gun the entity holds. |
| [`apoli:refill_ammo`](/docs/compat/guns/refill_ammo_item) | Item action | Loads rounds into a gun item. |
| [`apoli:aiming`](/docs/compat/guns/aiming) | Entity condition | Checks whether the entity is aiming a gun. |
| [`apoli:reloading_gun`](/docs/compat/guns/reloading_gun) | Entity condition | Checks whether the entity is reloading a gun. |
| [`apoli:gun`](/docs/compat/guns/gun) | Item condition | Checks whether an item is a gun, and its fire mode, rounds and attachments. |
| [`apoli:gun_ammo`](/docs/compat/guns/gun_ammo) | Item condition | Checks whether an item is gun ammo. |
| [`apoli:gun`](/docs/compat/guns/gun_damage) | Damage condition | Checks whether damage came from a gun. |

## Bullet hits

Gun damage is normal damage, so the existing hit types already react to it. Use [apoli:action_on_hit](/docs/datapack/powers/action_on_hit), [apoli:action_when_hit](/docs/datapack/powers/action_when_hit) or [apoli:modify_damage_taken](/docs/datapack/powers/modify_damage_taken) with the [apoli:gun](/docs/compat/guns/gun_damage) damage condition to run effects on the entity a bullet hits, or to resist bullets. [apoli:action_on_gun_hit](/docs/compat/guns/action_on_gun_hit) and [apoli:action_on_gun_kill](/docs/compat/guns/action_on_gun_kill) do the same for the shooter with gun and headshot filters built in.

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
| `apoli:modify_gun` | Hip and aiming spread, the range used for damage falloff, knockback, the speed of slow projectiles such as rockets, and ammo use when the server accepts a shot | Its property cache, which covers every stat, and ammo use when a shot is fired |
| `apoli:prevent_gun_fire` | The client, when the trigger is pulled | Its shoot event, on both sides |
| `apoli:prevent_gun_reload` | The reload request, on the client and the server | Its reload event, on both sides |
| `apoli:prevent_gun_melee`, `apoli:action_on_gun_melee` | Not hooked | Its melee event |
| `apoli:action_on_gun_fire` | The server, once per shot it accepts | Its post-fire event on the server |
| `apoli:action_on_gun_block_hit` | Bullets and projectiles that hit a block | Bullets that hit a block |
| `apoli:action_on_gun_hit`, `apoli:action_on_gun_kill` | Its hit code on the server, after the damage | Its hurt and kill events on the server |
| `apoli:action_on_gun_reload` | The server, when the reload starts and when it ends with rounds loaded | Its reload and finish reload events on the server |

> [!NOTE]
> Point Blank decides when a gun fires on the client and the server trusts it, so fire rate, recoil, aiming and fire prevention for Point Blank run on the client. The holder's client sees the power because Apoli syncs powers to every player.
