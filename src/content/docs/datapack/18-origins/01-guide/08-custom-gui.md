---
title: Custom GUIs
description: "Give an origin or a whole layer its own look in the choose and view screens, texture the grid screen, and set which screen and theme a player sees."
---

The choose and view screens draw the origin window from a handful of textures: a background, a border, a name plate, the impact dots and the scroll bar. An origin or a layer can swap those textures with `custom_gui`, and it applies whenever that origin is on screen. The textures come from Origins' own themes or from a resource pack.

Players can also switch the choose screen to a grid that lists the whole layer at once. The grid draws its own panel beside the origin window, from a second set of textures in the same theme folders (see [The grid screen](#the-grid-screen)).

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

## Name plate icon position

The origin's icon sits 5 pixels in from the top left corner of the name plate. A name plate with a different frame can move it with an `origins:name_plate` section in the texture's `.mcmeta` file, which sits next to the image:

```json title="assets/example/textures/gui/choose_origin/ember/name_plate.png.mcmeta"
{
	"origins:name_plate": {
		"icon_x": 5,
		"icon_y": 4
	}
}
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `icon_x` | [Integer](/docs/datapack/data-types/integer) | `5` | How far the icon sits from the plate's left edge, in pixels. |
| `icon_y` | [Integer](/docs/datapack/data-types/integer) | `5` | How far the icon sits from the plate's top edge, in pixels. |

The position follows the name plate image that ends up on screen, so a resource pack that replaces a plate can ship its own `.mcmeta` with it. Origins' gilded plate sets `icon_y` to `4`, which centres the icon inside its frame.

## The grid screen

The grid screen is a layout for choosing an origin, based on [Alternate Origin GUI](https://github.com/UltrusBot/AltOriginGui) by UltrusBot and used under the MIT License. It puts a panel next to the usual origin window, holding:

- a search box that filters the layer by origin name or ID;
- a sort button that switches between Impact, Name and Pack (the namespace), each falling back to impact and then `order` for ties;
- a grid of 35 slots, seven across and five down, with each origin's icon and an impact marker in the slot's corner;
- page buttons and a page counter under the panel when the layer has more than 35 origins.

Clicking a slot shows that origin in the window on the right, and Select chooses it. When the layer allows a random origin, the random slot comes last whatever the sort.

The panel is 219 by 182 pixels and sits 10 pixels to the left of the 176 by 182 window, so the grid needs a GUI 405 pixels wide and 212 tall after scaling. On a smaller screen the panel is left out and the window gets the classic arrows, which step through the whole layer.

### Grid textures

The grid reads its textures from a `grid` folder inside a theme folder:

```txt title="assets/example/textures/gui/choose_origin/ember/grid/"
background.png
border.png
slot.png
slot_selected.png
slot_hovered.png
slot_selected_hovered.png
impact/none.png
impact/none_hovered.png
impact/low.png
impact/low_hovered.png
impact/medium.png
impact/medium_hovered.png
impact/high.png
impact/high_hovered.png
random.png
sort.png
sort_hovered.png
```

| File | Size | Drawn |
| --- | --- | --- |
| `background.png`, `border.png` | 219 by 182 | Under and over the panel. The search box has no frame of its own, so the background draws its field, with the text at 13, 12 and 167 pixels wide. |
| `slot.png` and its variants | 26 by 26 | Behind each origin. The first slot is at 12, 30, and the next ones follow every 28 pixels across and 27 down. `selected` is the origin on show, and `hovered` is under the mouse. |
| `impact/*.png` | 8 by 8 | In the top left corner of a slot, with the `_hovered` image while the mouse is over it. The random slot cycles through all four. |
| `random.png` | 13 by 16 | In the random slot, 6 pixels from the left and 5 from the top. |
| `sort.png`, `sort_hovered.png` | 26 by 13 | The sort button, at 184, 9. |

Positions are in pixels from the panel's top left corner. Each file comes from the first place that has it:

1. The theme folder named by the layer's `custom_gui`.
2. The theme that would show anyway, from the [`gui_theme`](#player-settings) setting or the season.
3. `origins:default/grid`.

Only Origins' default theme ships a grid, so the seasonal themes and the gilded theme use the default grid around their own origin window. An origin's own `custom_gui` changes the window while that origin is on show, but not the panel, since the panel shows the whole layer.

## Player settings

Which screen opens and which theme fills in the gaps are client settings, so each player picks their own. On Fabric they live in `config/origins.json` and in the config screen that Mod Menu and Catalogue open. On NeoForge they live in `config/origins-client.toml` and behind the Config button in the mod list.

| Setting | Default | Description |
| --- | --- | --- |
| `gui_theme` | `seasonal` | The theme used where neither the origin nor the layer sets a texture. `seasonal` goes by the date: `rainbow` in June, `hallow` in October, `frigid` from December 24 to 26, and `default` the rest of the year. `default`, `rainbow`, `hallow`, `frigid` and `gilded` always use that theme. |
| `selection_screen` | `origins:classic` | The screen for choosing an origin. `origins:classic` shows one origin at a time with arrows, and `origins:grid` is [the grid screen](#the-grid-screen). |
| `view_screen` | `origins:classic` | The screen that opens when a player looks at their own origins. |

```json title="config/origins.json"
{
	"gui_theme": "seasonal",
	"selection_screen": "origins:grid",
	"view_screen": "origins:classic"
}
```

Other mods can add screens of their own (see [Origins screens](/docs/addon/api/origins-screens)), and their IDs work in these settings too. An ID without a namespace is read as `origins:`, and an ID that no installed mod has added opens the classic screen. On Fabric, the config screen only shows the view screen setting once a mod adds a second view screen.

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
