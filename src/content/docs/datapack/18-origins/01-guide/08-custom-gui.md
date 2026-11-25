---
title: Custom GUIs
description: "Give an origin or a whole layer its own look in the choose and view screens, from a built-in theme or textures in a resource pack."
---

The choose and view screens draw the origin window from a handful of textures: a background, a border, a name plate, the impact dots and the scroll bar. An origin or a layer can swap those textures with `custom_gui`, and it applies whenever that origin is on screen. The textures come from Origins' own themes or from a resource pack.

## Where the look comes from

The screen fills in each texture from the first place that has it:

1. The origin's `custom_gui`.
2. The layer's `custom_gui`.
3. The seasonal theme that would show anyway (the normal one most of the year).

Inside one `custom_gui`, a piece named on its own wins over the theme named in `background`. A texture file that doesn't exist is skipped, so a theme that only ships a background and a border still gets its scroll bar and impact dots from the next place in the list.

## Fields

`custom_gui` is either a theme ID on its own, such as `"custom_gui": "origins:frigid"`, or an object with these fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `background` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | A theme folder, which supplies every piece it has, or with `.png` at the end, a background image on its own. |
| `border` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The border drawn over the window, 176 by 182 pixels. |
| `name_plate` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The plate behind the origin's icon and name, 150 by 26 pixels. `nameplate` works too. |
| `scroll_bar` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | The scroll bar handle, 6 by 27 pixels. Without `.png`, it also names a folder that holds `slot.png` (the 8 by 134 track) and `pressed.png` (the handle while it is dragged). `scrollbar` works too. |
| `impact` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | With `.png`, one 28 by 8 image drawn instead of the impact dots at every level. Without it, a folder with `none.png`, `low.png`, `medium.png` and `high.png`. |
| `impact_name` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The text after "Impact:" in the tooltip over the impact dots, in place of the level's name. |

The window is 176 by 182 pixels, and a `background` image is drawn at that size.

## Texture paths

Every ID is a path inside `assets/<namespace>/textures/gui/choose_origin/`. `border` and `name_plate` can leave `.png` off, so `origins:frigid/border` and `origins:frigid/border.png` both mean `assets/origins/textures/gui/choose_origin/frigid/border.png`. For `background`, `scroll_bar` and `impact` the ending matters: with `.png` the ID is one image, and without it the ID is a folder. A path that starts with `textures/` is read from the namespace's root instead, for textures kept somewhere else.

A theme folder holds the same files as Origins' own themes:

```txt title="assets/example/textures/gui/choose_origin/ember/"
background.png
border.png
name_plate.png
scroll_bar.png
scroll_bar/slot.png
scroll_bar/pressed.png
impact/none.png
impact/low.png
impact/medium.png
impact/high.png
```

Origins ships five themes that any pack can name: `origins:default`, `origins:rainbow`, `origins:hallow`, `origins:frigid` and `origins:gilded`. The textures are client-side, so they can come from the mod, a resource pack, or a pack's own `assets` folder for the players who have it.

## Examples

```json title="data/example/origins/ice_mage.json"
{
	"icon": "minecraft:blue_ice",
	"impact": 2,
	"custom_gui": "origins:frigid"
}
```

This shows the Ice Mage in the frigid theme, whatever the layer or the season uses.

```json title="data/example/origins/pyromancer.json"
{
	"icon": "minecraft:blaze_powder",
	"impact": 3,
	"custom_gui": {
		"background": "example:ember",
		"name_plate": "origins:gilded/name_plate",
		"impact": "example:ember/impact/extreme.png",
		"impact_name": "Extreme"
	}
}
```

This draws the Pyromancer with the `example:ember` theme from a resource pack and the gilded name plate. It also replaces the impact dots with one `extreme.png` image, and the tooltip reads "Impact: Extreme".

```json title="data/example/origin_layers/class.json"
{
	"origins": ["example:ice_mage", "example:pyromancer", "example:druid"],
	"custom_gui": "origins:hallow"
}
```

This gives the whole class layer the hallow theme. The Druid uses it because it sets no `custom_gui` of its own, while the Ice Mage and the Pyromancer keep theirs.
