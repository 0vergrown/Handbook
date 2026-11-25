---
title: "Borrowing a mob for a while"
description: "Apoli 1.135.0 adds possession: a player dives into a mob, steers it, sees through its eyes and fights with its attacks."
date: 2026-11-18
author: Overgrown
---

This is Apoli 1.135.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. It adds one new action, [apoli:possess](/docs/datapack/bientity-actions/possess), and the pieces you need around it.

## Why possession

Ghostfreak in Azmuth's Creation has always had a Possession move, and it was the move I liked least. The best a data pack could do was sit you on the mob's back and make it stumble around and pick fights for a few seconds. You were a passenger, and it looked like one. I'd been playing with Requiem and loved how possession works there: you stop being yourself and become the mob for a while. I wanted that feel in Apoli, built on the same systems everything else uses.

## What happens when you possess something

Run `apoli:possess` with a player as the actor and a mob as the target, and the player disappears into the mob. The mob walks where you walk and looks where you look, your camera sits at its eyes, and you take on its size, so a spider can't squeeze through a one block gap and a chicken can. The mob's own brain switches off while you're in there.

Hits meant for you land on your host instead, and knockback the host takes pushes you both. Mobs stop treating you as a target, your crosshair passes straight over your own host, and other players see only the mob. Your punches come out as the mob's own attack, so possessing a cave spider poisons what you bite and an iron golem still throws people into the air. A pig has no attack of its own, so inside one you're back to your fists.

It ends when the time you gave it runs out, when either of you dies, unloads, changes dimension or logs out, or when something runs [apoli:end_possession](/docs/datapack/entity-actions/end_possession) on either side. An `end_action` runs when it ends, whatever ended it, with you as the actor and the host as the target. Ghostfreak uses that to fling the host away when he lets go.

## Checking it from a pack

[apoli:possessing](/docs/datapack/entity-conditions/possessing) and [apoli:possessed](/docs/datapack/entity-conditions/possessed) tell you which side of a possession an entity is on, and the [bi-entity apoli:possessing](/docs/datapack/bientity-conditions/possessing) checks a specific pair. The pairing is synced to clients, so all three work in visual powers too.

The host only lends you its body. Your walking speed, your jump and your flight stay yours, so if you want a possessed bat to fly or a possessed fish to swim properly, give those with powers that check `apoli:possessing` and the host's type. That keeps the engine small and leaves the rules for each mob to your pack.
