---
title: "Double taps, armored clones and a centaur that gallops"
description: "Apoli 1.133.0: quick double taps always count in key sequences, clones wear armor and capes, overlays hide on invisible entities, and the centaur model moves like a horse."
date: 2026-11-17
author: Overgrown
---

This is Apoli 1.133.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. Origins 1.52.0 works with it as it is. Nothing changed on the network, so 1.133 still connects with 1.132, but the key fix needs both the client and the server updated.

Most of this came from a friend testing Elemental Bendings, plus a centaur bug I ran into myself.

## Double taps that count

Flash Step in lightningbending is X, X, and every so often it did nothing. The client reads the keyboard once per tick, twenty times a second. Tap fast enough and the key goes up and back down between two of those readings, so the game never saw the release and counted one long press. Two presses that reached the server in the same tick got folded into one as well.

Now the client counts every release a key goes through, even one that falls between two ticks, and tells the server about it. The server keeps a short log of each press and the tick it arrived on, and [`apoli:action_on_key_sequence`](/docs/datapack/powers/action_on_key_sequence) reads its presses from that log. Every tap is a press now, however fast you are.

## Clones that dress like you

Spiritual airbending has an astral projection. Your body stays behind meditating while your spirit flies off, and it felt wrong that the body was a bare clone while you kept your armor. Clones from [`apoli:summon_clone`](/docs/datapack/entity-actions/summon_clone) never drew armor at all, even though `inherit_equipment` had been copying it into their slots the whole time.

They draw it now, with slim armor arms on slim clones, and they wear your cape too, swinging with their own movement. A clone with its own texture skips the cape, and so does one wearing an elytra or one whose owner hides their cape. If you don't want armor on a clone, set `inherit_equipment` to `false`. In Elemental Bendings that makes for a neat detail: the body left behind is the real you, so it keeps your armor, and the spirit wears nothing.

## Invisible means invisible

Drink a potion of invisibility as a combustionbender and the third eye tattoo floated in the air on its own. Texture overlays from [`apoli:custom_model_render`](/docs/datapack/powers/custom_model_render) never checked whether their entity was invisible. They do now, on players, mobs, disguised players, clones and minions, and spectators see them faded like the rest of the body.

Sometimes you want the opposite, like glowing eyes that give away an invisible player. That's the new `visible_while_invisible` field. Texture overlays hide by default and geometry models stay, because some packs build their whole look from geometry on an invisible player.

## A centaur that moves like a horse

The centaur from [`apoli:modify_player_model`](/docs/datapack/powers/modify_player_model) had the same problem in a bigger way. Go invisible and the rider vanished, leaving the horse half standing on its own. Its texture is drawn in a layer of its own, and that layer kept going. It hides with the rest of the model now.

While I was in there I gave the horse half real horse movement. It walks with a horse's gait, gallops while you sprint, slows its legs in the water and rears up into a leap when you jump, front legs tucked and hind legs kicked back, then pitches forward as it comes down. The rider stays on the front of the horse and leans with it. All of it runs off movement every client already receives, and I checked it on a server with two players: the other player sees the same gallop you do.
