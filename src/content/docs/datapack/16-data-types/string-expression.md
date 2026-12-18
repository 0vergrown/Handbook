---
title: "String Expression (Data Type)"
description: "Text with ${...} parts that Apoli fills in from the entity each time the text is used."
navigation_title: "String Expression"
---

A [String](/docs/datapack/data-types/string) that can contain `${...}`. Each time the text is used, Apoli replaces every `${...}` with the value of the expression inside it, read from the entity the text belongs to. Everything outside `${...}` stays as written.

```json
"command": "say ${name} has ${example:mana} mana"
```

For a player named Steve who has 12 in the `example:mana` resource, this runs `say Steve has 12 mana`.

To keep a literal `${` in the text, put a backslash in front of it. Inside a JSON string that is written `\\${`.

## Where it works

These fields fill in `${...}`:

- Commands: `command` of [apoli:execute_command](/docs/datapack/entity-actions/execute_command) (also the [bi-entity](/docs/datapack/bientity-actions/execute_command) and [block](/docs/datapack/block-actions/execute_command) versions), [apoli:execute_towards_sun](/docs/datapack/entity-actions/execute_towards_sun), [apoli:execute_towards_moon](/docs/datapack/entity-actions/execute_towards_moon), the [entity](/docs/datapack/entity-conditions/command) and [block](/docs/datapack/block-conditions/command) `command` conditions, and `command_at_hit` and `command_along_ray` of [apoli:raycast](/docs/datapack/entity-actions/raycast).
- Selectors: `selector` of [apoli:selector_action](/docs/datapack/entity-actions/selector_action) and [apoli:modify_camera](/docs/datapack/powers/modify_camera).
- Text shown in game: `text` of [apoli:print](/docs/datapack/entity-actions/print) and [apoli:text](/docs/datapack/entity-actions/text), `text` and `texts` of [apoli:tooltip](/docs/datapack/powers/tooltip), `text` of [apoli:modify_label_render](/docs/datapack/powers/modify_label_render), `title` of [apoli:inventory](/docs/datapack/powers/inventory), `message` of [apoli:prevent_sleep](/docs/datapack/powers/prevent_sleep) and [apoli:prevent_spawn_point](/docs/datapack/powers/prevent_spawn_point), and the title, texts, tooltips and text box hints of an [apoli:gui](/docs/datapack/powers/gui) screen.
- Names: the `name` and `description` of a power, the names of keys defined by powers, the names and descriptions in a [skill tree](/docs/datapack/skill-tree/skill-tree), and with Origins, the names and descriptions of origins, the names of layers and the text of badges.
- IDs and lookups: `id` of [apoli:save_location](/docs/datapack/entity-actions/save_location), [apoli:teleport_to_location](/docs/datapack/entity-actions/teleport_to_location) and [apoli:has_location](/docs/datapack/entity-conditions/has_location), `objective` and `name` of [apoli:scoreboard](/docs/datapack/entity-conditions/scoreboard), `command_tag` and `command_tags` of [apoli:has_command_tag](/docs/datapack/entity-conditions/has_command_tag), `criterion` and `criteria` of [apoli:advancement](/docs/datapack/entity-actions/advancement), `player_name` of [apoli:disguise_as](/docs/datapack/entity-actions/disguise_as), `text` of [apoli:text_box](/docs/datapack/entity-conditions/text_box) and `name` of the [apoli:name](/docs/datapack/damage-conditions/name) damage condition.
- Function arguments: text values in `arguments` of [apoli:run_function](/docs/datapack/entity-actions/run_function).
- Translations: a translatable [Text Component](/docs/datapack/data-types/text-component) whose translation in the language file contains `${` is filled in too, so a language file can use it. A dedicated server doesn't load resource packs, so this works in text the client fills, which is names and GUI texts and titles. In commands and messages, which the server fills, it only works in singleplayer.

Actions and conditions read the entity they run on. In a bi-entity context they read the actor, and the `actor_` and `target_` prefixes on any variable pick a side, so `${target_name}` is the target's name. GUI texts are worked out on the server for the player who has the screen open, and they update while it stays open. A template from a language file is the exception: the server can't see it, so the player's client fills it. Names shown in the game's own menus, such as power names, key names, skill trees and the Origins names and badges, are filled in on each player's client for that player.

## Writing an expression

Inside `${...}` you can write:

- Text in quotes, `'like this'` or `"like this"`. Single quotes are easier inside JSON. A backslash keeps the next character as it is, and `\n` and `\t` give a new line and a tab.
- A variable from the [table below](#variables).
- A resource ID, such as `example:mana`. It reads the text of an [apoli:string_resource](/docs/datapack/powers/string_resource), and the value of any other resource or cooldown, as in a numeric [Expression](/docs/datapack/data-types/expression).
- A function call, such as `upper(name)`. See [Functions](#functions).
- `+`, which joins parts into one piece of text. When every part is a number, it adds them instead.
- A comparison or `&&` and `||`. See [Comparisons](#comparisons).
- Anything else, which is read as a numeric [Expression](/docs/datapack/data-types/expression) with all of its variables and functions. So `${health}` shows the entity's health and `${floor(health / 2)}` its full hearts.

Numbers are shown without trailing zeros, such as `20` and `2.5`. Use `format(value, decimals)` to show a fixed number of decimals.

## Variables

| Variable | Value |
| --- | --- |
| `name` | The entity's name. |
| `display_name` | The entity's name as shown in chat, with team colours and prefixes. |
| `uuid` | The entity's UUID. |
| `type` | The entity type's ID, such as `minecraft:player`. |
| `dimension` | The ID of the dimension the entity is in, such as `minecraft:overworld`. |
| `biome` | The ID of the biome at the entity's position. |
| `message` | The chat message being sent, inside the actions and conditions of [apoli:action_on_sending_message](/docs/datapack/powers/action_on_sending_message). Elsewhere it is empty. |
| `mainhand_item` / `offhand_item` | The ID of the item in that hand, or empty if the hand is empty. |
| `mainhand_name` / `offhand_name` | The name of the item in that hand, including a name given in an anvil. |
| `powers` | The IDs of the entity's powers, sorted and separated by `, `. Sub-powers of an [apoli:multiple](/docs/datapack/powers/multiple) power are left out. |
| `all_powers` | The same, with sub-powers included. |
| `power_names` | The names of the entity's powers that have a name and aren't hidden, separated by `, `. |

With the Origins mod installed, Origins adds:

| Variable or function | Value |
| --- | --- |
| `screen_power_names` | On the origin selection screen, the names of the powers of the origin being shown. Elsewhere it is the same as `power_names`. |
| `origin(layer)` | The ID of the player's origin on that layer, such as `origin('origins:origin')`. It is empty if the layer has no origin. |
| `origin_name(layer)` | The name of the player's origin on that layer. |

## Functions

Positions count from `0`. A negative position counts back from the end, so `-1` is the last character. Functions that take a pattern use a Java regular expression, and a pattern with a mistake matches nothing.

| Function | Result |
| --- | --- |
| `upper(text)` / `lower(text)` | The text in capitals, or in lower case. |
| `trim(text)` | The text without spaces at the start and end. |
| `reverse(text)` | The text backwards. |
| `str(value)` | The value as text. |
| `quote(text)` | The text in double quotes, with `"` and `\` escaped, ready to go into a command. |
| `length(text)` | How many characters the text has. |
| `substring(text, start)` / `substring(text, start, end)` | The part of the text from `start` up to, but not including, `end`. Positions out of range are moved to the nearest end. |
| `break(text, n)` / `break(text, n, separator)` | The `n`th piece of the text when it is cut at every `separator`, which is `,` unless given. The first piece is `1` and the last is `-1`. Spaces around the piece are removed. |
| `replace(text, pattern, with)` | The text with every match of the pattern replaced. `$1` in `with` puts back the first group of the match. |
| `replace_text(text, find, with)` | The text with every `find` replaced, read as plain text and not as a pattern. |
| `filter(text, pattern)` | Every match of the pattern, joined together. `filter(name, '[0-9]')` keeps the digits. |
| `find(text, pattern)` / `find(text, pattern, group)` | The first match of the pattern, or one of its groups. Empty when nothing matches. |
| `count(text, pattern)` | How many times the pattern matches. |
| `index_of(text, part)` | The position where `part` first appears, or `-1`. |
| `contains(text, part)` / `starts_with(text, part)` / `ends_with(text, part)` | `1` if it does, otherwise `0`. |
| `equals(a, b)` | `1` if both are the same text, otherwise `0`. |
| `matches(text, pattern)` | `1` if the whole text matches the pattern, otherwise `0`. |
| `char(code, ...)` | The characters with those Unicode codes. `char(9829)` is a heart. |
| `code(text)` / `code(text, position)` | The Unicode code of the character at that position, which is the first unless given, or `0` past the end. |
| `repeat(text, times)` | The text repeated. |
| `pad_left(text, width)` / `pad_right(text, width)` | The text padded with spaces on the left or the right until it is `width` characters long. A third argument pads with other text, as in `pad_left(level, 3, '0')`. |
| `number(text)` | The text read as a number, or `0` if it isn't one. |
| `format(number, decimals)` | The number with exactly that many decimals, from `0` to `16`. |
| `if(condition, a, b)` | `a` if the condition is true, otherwise `b`. Empty text, `0` and `false` count as false. |
| `translate(key, ...)` | The translation of `key`. Any further arguments fill the translation's `%s` slots. Text shown in game appears in each player's own language, and inside a command it is the English text. |
| `gui_text(gui, box)` | What the player typed into the text box `box` of the [apoli:gui](/docs/datapack/powers/gui) power `gui`. |
| `nbt(path)` | The value at an NBT path of the entity, as in `/data get entity`. |
| `storage(id, path)` | The value at an NBT path of a command storage, as in `/data get storage`. |

`nbt` and `storage` read the server's data, so they give empty text where text is filled in on the client, such as power names.

## Comparisons

`==` (or `=`) and `!=` (or `<>`) compare two values as text, unless both are numbers. `<`, `<=`, `>` and `>=` compare them as numbers. A comparison gives `1` when it holds and `0` when it doesn't, and `&&` and `||` join comparisons.

```json
"text": "${if(example:title == '', name, example:title + ' ' + name)}"
```

This shows the player's name, with the text of the `example:title` string resource in front of it when that isn't empty.

## In numeric expressions

A numeric [Expression](/docs/datapack/data-types/expression) can call some of these functions with square brackets. Each argument is written like the inside of `${...}`.

| Function | Same as |
| --- | --- |
| `str_length[text]` | `length(text)` |
| `str_number[text]` | `number(text)` |
| `char_code[text]` / `char_code[text, position]` | `code(...)` |
| `str_index[text, part]` | `index_of(text, part)` |
| `str_count[text, pattern]` | `count(text, pattern)` |
| `str_matches[text, pattern]` | `matches(text, pattern)` |
| `str_contains[text, part]` | `contains(text, part)` |
| `str_equals[a, b]` | `equals(a, b)` |

So `str_length[example:nickname]` is the number of characters in the `example:nickname` string resource, and works anywhere an expression does.

## The value fields of string resources

The text fields of [apoli:string_resource](/docs/datapack/powers/string_resource), [apoli:set_string_resource](/docs/datapack/entity-actions/set_string_resource) and the [apoli:string](/docs/datapack/entity-conditions/string) condition take either a string with `${...}` or an object with one `expression` field. The object holds an expression without the `${` and `}` around it, so `{"expression": "upper(name)"}` gives the same result as `"${upper(name)}"`.

A mistake in one of these fields stops the power from loading, and the log names the problem. In every other field, a `${...}` with a mistake is shown as it is written, and Apoli logs a warning once.

## Examples

```json
"entity_action": {
    "type": "apoli:print",
    "text": "${display_name} is in ${dimension} holding ${if(mainhand_item == '', 'nothing', mainhand_name)}"
}
```

This prints, for example, `Steve is in minecraft:overworld holding Diamond Sword`.

```json
"entity_action": {
    "type": "apoli:execute_command",
    "command": "title @s actionbar \"Mana ${pad_left(example:mana, 3, '0')}\""
}
```

This shows the `example:mana` resource above the hotbar, padded to three digits, such as `Mana 042`.
