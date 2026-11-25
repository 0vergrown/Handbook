---
title: "Particles that point where they go"
description: "Apoli 1.134.0: custom particles can lie flat or point along their flight, and stretch into streaks, which is how lightning in Elemental Bendings finally shoots."
date: 2026-11-17
author: Overgrown
---

This is Apoli 1.134.0, on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1. Nothing changed on the network, and a client still on 1.133.0 simply draws the new particles facing the camera.

## Lightning made of dots

Lightningbending in Elemental Bendings never looked like lightning. Every bolt was a chain of small glowing dots laid along a jagged path, because every particle in the game faces the camera. You can't draw a line segment with a quad that always turns to look at you, so the only way to make a line was to pack dots close together.

## Two new facings

[Custom particles](/docs/datapack/data-types/custom-particle) already had `camera` and `vertical`. Now `facing` also takes `horizontal`, which lays the quad flat on the ground and shows it from above and below, and `velocity`, which points the texture's top edge the way the particle is flying and turns it around that line to face you. A `velocity` particle keeps its last direction after it stops, and one that never moves falls back to facing the camera.

The other half is `stretch`, which makes the quad longer than it is wide. A tall texture with `"facing": "velocity"` and a matching `stretch` is a streak: a spark that points along its arc as it falls, or a bolt that points where it's going.

Particles drawn along a [raycast](/docs/datapack/entity-actions/raycast) don't move, but they now take the line's direction too. Space them about one streak apart and they join into one continuous beam instead of a row of dots.

## Lightning that shoots

That's what Elemental Bendings uses now. Lightning Bolt sends a bright head racing from your fingertips at whatever you aim at, timed to land exactly on it, and when it gets there the whole jagged channel flashes and the hit lands at the same moment. Thunderclap throws five heads out in a fan before its forks crack open, Chain Lightning's hops travel from creature to creature, and Lightning Stream pours heads down its own beam.
