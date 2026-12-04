---
title: "GUI Entity (Data Type)"
description: "An entity preview in an apoli:gui menu: a new entity of a type, the player, or an entity found by a selector or an entity set."
navigation_title: "GUI Entity"
---

Draws a living entity inside an [apoli:gui](/docs/datapack/powers/gui) menu, the way the inventory screen draws the player. The entity can be a new one made from `entity_type`, or one that is already in the world, found with `selector` or `set`.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | [Identifier](/docs/datapack/data-types/identifier) | _required_ | `apoli:entity`. |
| `entity_type` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | Draws a new entity of this type that exists only on the player's screen. |
| `equipment` | [Array](/docs/datapack/data-types/array) of objects | `[]` | Items put on the `entity_type` entity. Each object has a `slot` (`mainhand`, `offhand`, `head`, `chest`, `legs` or `feet`) and an `item` ([Item Stack](/docs/datapack/data-types/item-stack)). |
| `selector` | [String](/docs/datapack/data-types/string) | _optional_ | A target selector, run as the player who has the menu open. The first entity it finds in the player's dimension is drawn. `"@s"` draws the player with everything they are wearing. |
| `set` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | An [apoli:entity_set](/docs/datapack/powers/entity_set) power of the player. The first member in the player's dimension is drawn. |
| `nbt` | [NBT](/docs/datapack/data-types/nbt) | _optional_ | Data put on the `entity_type` entity, such as a name, a size or its attributes. |
| `follow_mouse` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Turns the entity's head and body toward the mouse. When `false`, it faces forward. |
| `scale` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _fits the box_ | How many GUI pixels one block takes. Without it, the entity is sized to fit inside `width` by `height`. |
| `show_scale` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Draws the entity bigger or smaller by its scale, such as from the `minecraft:generic.scale` attribute, instead of fitting every entity to the box. |
| `fit_scale` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `1` | With `show_scale`, the entity scale that fills the box. A larger number leaves room for bigger entities. |
| `x` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The horizontal offset from the anchor, in GUI pixels. |
| `y` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `0` | The vertical offset from the anchor, in GUI pixels. |
| `anchor` | [String](/docs/datapack/data-types/string) | `"top_left"` | The point on the menu's box the preview is placed from (see [Laying out the menu](/docs/datapack/powers/gui#laying-out-the-menu)). |
| `relative_to` | [String](/docs/datapack/data-types/string) | `"panel"` | `panel` places the preview from the menu's box and `screen` from the whole screen. |
| `width` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `50` | The width of the preview's box in GUI pixels. The entity is cut off at its edges. |
| `height` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `70` | The height of the preview's box in GUI pixels. |
| `gui_scale_lock` | [Integer](/docs/datapack/data-types/integer) | `0` | When above `0`, the preview is sized as if the player's GUI scale were this number. `0` follows the player's setting. |
| `condition` | [Entity Condition Type](/docs/datapack/entity-conditions) | _optional_ | While this fails, the preview is hidden. |
| `tooltip` | [Text Component](/docs/datapack/data-types/text-component) or [Array](/docs/datapack/data-types/array) of Text Components | `[]` | Lines shown next to the mouse while it's over the element. They can hold [`$(...)` values](/docs/datapack/powers/gui#values-in-text). |

When more than one source is given, `set` wins over `selector`, and `selector` wins over `entity_type`. The server looks up the `selector` and `set` entity again every 10 ticks while the menu is open.

> [!NOTE]
> Only living entities are drawn. An entity found by `selector` or `set` also has to be close enough to the player to be loaded on their game, and `equipment` only applies to the `entity_type` entity. `minecraft:player` can't be made from `entity_type`, so use `"selector": "@s"` to show the player.

## Examples

```json
{
	"type": "apoli:entity",
	"entity_type": "minecraft:husk",
	"anchor": "right",
	"x": -8,
	"follow_mouse": false,
	"equipment": [
		{ "slot": "mainhand", "item": { "id": "minecraft:iron_sword" } }
	]
}
```

This draws a husk holding an iron sword near the right edge of the menu, facing forward.

```json
{
	"type": "apoli:entity",
	"selector": "@s",
	"x": 8,
	"y": 8
}
```

This draws the player near the top-left corner, wearing their armor and holding their items, and turning to follow the mouse.
