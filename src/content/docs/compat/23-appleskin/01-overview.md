---
title: AppleSkin
description: "AppleSkin's food tooltips and hunger preview show the values apoli:modify_food gives."
---

[AppleSkin](https://modrinth.com/mod/appleskin) shows how much hunger and saturation a food restores, in its tooltip and as a preview on the hunger bar. Apoli passes the changes from [apoli:modify_food](/docs/datapack/powers/modify_food) to AppleSkin, so those numbers match what the player gets when they eat.

This integration is behaviour-gated and adds no types. It works on Fabric 1.20.1, Fabric 1.21.1 and NeoForge 1.21.1.

## What changes

AppleSkin asks for the food values of an item each time it draws a tooltip or the hunger preview. Apoli answers with the values after the holder's `apoli:modify_food` powers apply their `food_modifiers` and `saturation_modifiers`, with the same `item_condition` and power `condition` checks as eating. Food a power doesn't touch shows AppleSkin's usual numbers.

```json title="data/my_pack/powers/kindness_food.json"
{
  "type": "apoli:modify_food",
  "item_condition": {
    "type": "apoli:nbt",
    "nbt": "{IsKindnessFood: 1b}"
  },
  "food_modifiers": [
    { "operation": "multiply_base_multiplicative", "value": 1 }
  ],
  "saturation_modifiers": [
    { "operation": "multiply_base_multiplicative", "value": 1 }
  ]
}
```

This doubles the nutrition and saturation of food with that tag, and AppleSkin shows the doubled values for those items, such as 16 hunger for a steak that normally gives 8.

> [!NOTE]
> On 1.20.1, `saturation_modifiers` change the food's saturation modifier, which Minecraft multiplies by the nutrition to work out the saturation. A power that doubles both therefore gives four times the saturation, and AppleSkin shows that amount. On 1.21.1 the modifiers change the saturation directly.

## What it doesn't cover

Items made edible by [apoli:edible_item](/docs/datapack/powers/edible_item) aren't food to AppleSkin, so it shows no tooltip or preview for them.
