---
title: "GUI (Power Type)"
description: "Opens a menu built from data: images, text, text boxes, buttons, sliders, entity previews and item slots, with an optional player inventory."
navigation_title: "GUI"
---

Gives the player a menu built entirely from JSON. It opens with a key or from an action, and its `elements` list places images, text, text boxes, buttons, sliders, entity previews and item slots on the screen. The menu is a real Minecraft container, so slots sync, shift-clicking and the carried item work the same way they do in a chest.

Type ID: `apoli:gui`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | [Text Component](/docs/datapack/data-types/text-component) | _optional_ | The name drawn in the top-left corner of the menu. Without it, no title is drawn. |
| `key` | [Key](/docs/datapack/data-types/key) | `{"key": "key.apoli.primary_active"}` | The key that opens the menu. |
| `open_with_key` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether `key` opens the menu. With `false`, the power ignores `key`, and the menu only opens from [apoli:open_gui](/docs/datapack/entity-actions/open_gui). |
| `id` | [Identifier](/docs/datapack/data-types/identifier) | _the power's ID_ | The name the menu's saved items and slider values are stored under, and the name that conditions and actions use to find the menu. Two GUI powers with the same `id` share their storage. |
| `width` | [Integer](/docs/datapack/data-types/integer) | `176` | The width of the menu's box in GUI pixels. |
| `height` | [Integer](/docs/datapack/data-types/integer) | `166` | The height of the menu's box in GUI pixels. |
| `show_inventory` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Adds the player's inventory and hotbar at the bottom of the box, so items can be moved in and out of the menu's slots. |
| `inventory_x` | [Integer](/docs/datapack/data-types/integer) | `0` | Moves the player's inventory and hotbar this many GUI pixels to the right. |
| `inventory_y` | [Integer](/docs/datapack/data-types/integer) | `0` | Moves the player's inventory and hotbar this many GUI pixels down. |
| `show_vanilla_background` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Draws the plain gray panel that vanilla containers use behind the whole box, and a slot frame behind every slot. |
| `memory` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Saves the items in the slots and the slider values on the player, so the menu opens the way it was left. |
| `pause_game` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Pauses a singleplayer game while the menu is open. |
| `closeable` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Whether the player can close the menu with Esc, the inventory key or `key`. With `false`, it stays open until [apoli:close_gui](/docs/datapack/entity-actions/close_gui) or the server closes it. |
| `elements` | [Array](/docs/datapack/data-types/array) of GUI elements | `[]` | What the menu shows. Each entry is one of [Image](/docs/datapack/data-types/gui-image), [Text](/docs/datapack/data-types/gui-text), [Text Box](/docs/datapack/data-types/gui-text-box), [Tooltip](/docs/datapack/data-types/gui-tooltip), [Button](/docs/datapack/data-types/gui-button), [Slider](/docs/datapack/data-types/gui-slider), [Entity](/docs/datapack/data-types/gui-entity), [Slot](/docs/datapack/data-types/gui-slot) or [Slot Grid](/docs/datapack/data-types/gui-slot-grid), picked by its `type`. |

## Laying out the menu

The box is `width` by `height` pixels and sits in the middle of the screen, like a vanilla container. Every element is placed from one of nine anchor points on that box with `anchor`, and then moved by `x` and `y`. The same anchor also lines up the element itself, so an element with `"anchor": "center"` and no offset is centered in the box, and one with `"anchor": "bottom_right"` sits in the bottom-right corner.

| `anchor` | Point on the box |
| --- | --- |
| `top_left` (default) | The top-left corner. |
| `top`, `bottom` | The middle of the top or bottom edge. |
| `left`, `right` | The middle of the left or right edge. |
| `center` | The middle of the box. |
| `top_right`, `bottom_left`, `bottom_right` | The other three corners. |

An element's `relative_to` field picks whose points those are. It defaults to `panel`, the box. With `"relative_to": "screen"`, the element is placed from the same nine points on the whole screen instead, which suits a menu that covers the screen, such as a dialogue with its lines down the left side and a hint along the bottom edge.

Elements are drawn in the order of the list, so later entries cover earlier ones. Item slots and their items are drawn after every element, and the title and inventory label come last. With `show_inventory`, the inventory is centered across the box, its rows start 82 pixels above the bottom edge and the hotbar 24 pixels above it, which is the same layout as the vanilla inventory, so keep the bottom 94 pixels of a 166 pixel box free for it. `inventory_x` and `inventory_y` move it from there.

Every element takes a `condition`. The menu checks it on the server every tick while the menu is open, and an element whose condition fails is hidden: a hidden button or slider can't be used, and a hidden slot can't be clicked, though its item stays in it.

Positions and sizes take an [Expression](/docs/datapack/data-types/expression) as well as a number, and so do the colors and progress of images. The server works them out for the player while the menu is open and the menu follows their values. Every element also takes a `tooltip`, shown while the mouse is over it.

## Values in text

The text of a [Text](/docs/datapack/data-types/gui-text) element, the labels of buttons and sliders, and tooltips can show live values with `$(...)`:

| Token | Shows |
| --- | --- |
| `$(slider)` | In a slider's own label, its current value. |
| `$(slider:<id>)` | The value of the slider with that `id`. |
| `$(text_box:<id>)` | The text typed in the text box with that `id`. |
| `$(player)` | The name of the player who has the menu open. |
| `$(<expression>)` | The value of any [Expression](/docs/datapack/data-types/expression), worked out on the server for the player, such as `$(resource(example:mana))` or `$(health * 5)`. |

A token that can't be read is shown as it is. The actions of every element in the menu can also read the sliders and text boxes as the macro arguments `$(slider:<id>)` and `$(text_box:<id>)`, such as in the command of [apoli:execute_command](/docs/datapack/entity-actions/execute_command).

## Opening and closing

The menu opens when the player presses `key`. Any other trigger can open it with [apoli:open_gui](/docs/datapack/entity-actions/open_gui), which takes the power's ID or its `id` in `power`. With `open_with_key` set to `false`, the key does nothing for this power and actions are the only way to open the menu.

The player closes the menu with Esc or the inventory key, and with `key` when the menu was opened by it. [apoli:close_gui](/docs/datapack/entity-actions/close_gui) closes it from an action, such as a button's `action_on_press`. The server closes it when the player loses the power or its condition stops passing.

Setting `closeable` to `false` turns off Esc, the inventory key and `key`, so the menu stays up until something runs `apoli:close_gui`. That's how you make a dialog the player has to answer: give each choice a button that does its work and then closes the menu.

> [!NOTE]
> A menu that can't be closed still goes away when the player dies or leaves the game. If the answer matters, check for it and open the menu again, for example from an [apoli:action_over_time](/docs/datapack/powers/action_over_time) power whose condition passes until the player has chosen.

## Saved items and sliders

With `memory`, the items in the slots, the slider values and the text in text boxes are saved on the player under `id` every time they change, and they are back the next time the menu opens. When the player loses the power, the saved items go back into their inventory. The items stay through death.

Without `memory`, the slots start empty and the sliders start at their `start_value` each time. Closing the menu gives the items in its slots back to the player, the way a crafting table does, and drops any that don't fit.

Conditions and actions read and change the slots through the inventory types:

| Type | What it does with the menu |
| --- | --- |
| [apoli:item_in_gui](/docs/datapack/entity-conditions/item_in_gui) | Checks the items in the menu's slots. |
| [apoli:change_item_in_gui](/docs/datapack/entity-actions/change_item_in_gui) | Changes, replaces or drops the items in the menu's slots. |
| [apoli:slider](/docs/datapack/entity-conditions/slider) | Compares a slider's value. |
| [apoli:text_box](/docs/datapack/entity-conditions/text_box) | Checks the text typed in a text box. |
| [apoli:gui_open](/docs/datapack/entity-conditions/gui_open) | Checks whether the player has the menu open. |
| [apoli:gui_slot](/docs/datapack/entity-conditions/gui_slot) | Counts the items in a named slot of the open menu. |
| [apoli:modify_gui_slot](/docs/datapack/entity-actions/modify_gui_slot) | Sets, adds, takes or clears the items in a named slot of the open menu. |
| [apoli:gui_slot_action](/docs/datapack/entity-actions/gui_slot_action) | Runs an item action on the items in a named slot of the open menu. |
| [apoli:gui_craft](/docs/datapack/entity-actions/gui_craft) | Crafts, smelts or cuts from named slots of the open menu with the game's recipes. |

A slot's address is `container.N`, where `N` counts the slots in the list from `0`, with every cell of a [slot grid](/docs/datapack/data-types/gui-slot-grid) counting as one. Images, buttons and the other elements don't count. While the menu is open these types work on the live menu, and while it is closed they work on the saved copy. The named slot types only work while the menu is open, and find slots by their `id` instead of their number.

> [!NOTE]
> A slider's value reaches its actions two ways: as the `slider` variable in any [Expression](/docs/datapack/data-types/expression), and as `$(slider)` in the `command` of [apoli:execute_command](/docs/datapack/entity-actions/execute_command).

## Examples

```json
{
	"type": "apoli:gui",
	"title": "Pouch",
	"show_vanilla_background": true,
	"key": {
		"key": "key.apoli.secondary_active"
	},
	"elements": [
		{ "type": "apoli:slot", "x": 61, "y": 34 },
		{ "type": "apoli:slot", "x": 79, "y": 34 },
		{ "type": "apoli:slot", "x": 97, "y": 34 }
	]
}
```

This gives the player a three-slot pouch on the secondary key, drawn like a vanilla container. Its items are kept between openings.

```json
{
	"type": "apoli:gui",
	"title": "Size",
	"show_inventory": false,
	"show_vanilla_background": true,
	"height": 60,
	"elements": [
		{
			"type": "apoli:slider",
			"id": "size",
			"anchor": "center",
			"y": 6,
			"min": 0.5,
			"max": 2,
			"step": 0.1,
			"start_value": 1,
			"text": "Size: $(slider)",
			"action_on_slide": {
				"type": "apoli:execute_command",
				"command": "attribute @s minecraft:generic.scale base set $(slider)"
			}
		}
	]
}
```

This opens a small panel with one slider that sets the player's scale between 0.5 and 2 in steps of 0.1, and `$(slider)` carries the value into both the label and the command.

```json
{
	"type": "apoli:gui",
	"title": "A stranger asks your name",
	"open_with_key": false,
	"closeable": false,
	"show_inventory": false,
	"show_vanilla_background": true,
	"height": 70,
	"elements": [
		{
			"type": "apoli:button",
			"text": "Tell them",
			"anchor": "center",
			"x": -42,
			"action_on_press": {
				"type": "apoli:and",
				"actions": [
					{
						"type": "apoli:execute_command",
						"command": "tag @s add told_name"
					},
					{
						"type": "apoli:close_gui"
					}
				]
			}
		},
		{
			"type": "apoli:button",
			"text": "Stay quiet",
			"anchor": "center",
			"x": 42,
			"action_on_press": {
				"type": "apoli:close_gui"
			}
		}
	]
}
```

This dialog has no key, so it only opens from [apoli:open_gui](/docs/datapack/entity-actions/open_gui), and Esc doesn't close it. Both buttons close it, and the first one also tags the player.
