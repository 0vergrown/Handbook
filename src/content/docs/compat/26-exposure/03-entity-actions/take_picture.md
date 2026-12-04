---
title: "Take Picture (Entity Action Type)"
description: "Takes an Exposure picture from the entity's view, another entity's view or any spot, and gives the photograph to the entity."
navigation_title: "Take Picture"
---

Takes a picture and gives it to the entity, without a camera. The picture can be taken from the entity's eyes, from another entity's eyes, or from any spot, and it counts as the entity's picture for [apoli:action_on_picture](/docs/compat/exposure/action_on_picture) and [apoli:action_when_pictured](/docs/compat/exposure/action_when_pictured).

Type ID: `apoli:take_picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity` | [String](/docs/datapack/data-types/string) | _the entity_ | A target selector for the entity whose view is used, such as `"@e[type=minecraft:parrot,limit=1,sort=nearest]"`. The first entity it finds counts. |
| `x`, `y`, `z` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _the view entity's position_ | Puts the camera at this spot. A coordinate left out is taken from the view entity's feet. |
| `dimension` | [Identifier](/docs/datapack/data-types/identifier) | _the view entity's dimension_ | Takes the picture in this dimension. |
| `offset` | [Vector](/docs/datapack/data-types/vector) | _optional_ | Moves the camera from the view entity's eyes, or from `x`, `y` and `z`. |
| `space` | [Space](/docs/datapack/data-types/space) | `"world"` | The space `offset` is read in. |
| `pitch` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _the view entity's pitch_ | The camera's up and down angle. |
| `yaw` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | _the view entity's yaw_ | The camera's left and right angle. |
| `facing_entity` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Turns the camera to face the view entity. |
| `selfie` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Moves the camera up to 1.8 blocks in front of the view entity and turns it around, like a camera held at arm's length. |
| `film` | [String](/docs/datapack/data-types/string) | `"color"` | `color` or `black_and_white`. |
| `filter` | [Identifier](/docs/datapack/data-types/identifier) | _optional_ | A filter from Exposure's filter list, such as `exposure:blue_pane`. |
| `fov` | [Float](/docs/datapack/data-types/float) or [Expression](/docs/datapack/data-types/expression) | `70` | The field of view in degrees, from 1 to 150. |
| `flash` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Fires Exposure's flash at the camera, when the camera is in an air block. |
| `size` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | _the film's size_ | The width and height of the image in pixels, from 1 to 2048. |
| `result` | [String](/docs/datapack/data-types/string) | `"photograph"` | What the entity gets: `photograph` gives one photograph per picture, `stacked_photographs` one stack of them, `film` adds the pictures to the film in a camera in its inventory, and `none` gives nothing. |
| `needs_camera` | [Boolean](/docs/datapack/data-types/boolean) | `false` | Fails unless the entity carries an Exposure camera. |
| `slot` | [Item Slot](/docs/datapack/data-types/item-slot) | _optional_ | Puts the result in this slot when it's empty, instead of anywhere in the inventory. |
| `instant` | [Boolean](/docs/datapack/data-types/boolean) | `true` | Gives photographs straight away and takes them back if the image fails. `false` waits for the image first. Film always waits. |
| `pictures` | [Array](/docs/datapack/data-types/array) of [Objects](/docs/datapack/data-types/object) | _optional_ | Takes one picture per entry. Each entry can change any of the fields from `entity` to `selfie`, and `film`, `filter`, `fov` and `flash`, for its picture. |
| `count` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `1` | Without `pictures`, how many pictures to take, up to 64. |
| `bientity_action` | [Bi-entity Action Type](/docs/datapack/bientity-actions) | _optional_ | Runs on each entity in the pictures once they're taken, with the entity that took them as the actor. |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only entities that pass this get `bientity_action`. |
| `success_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity once the pictures are taken. |
| `fail_action` | [Entity Action Type](/docs/datapack/entity-actions) | _optional_ | Runs on the entity when no picture could be taken. |

Expressions in these fields can read `picture_index`, which counts the pictures being taken from `0`, so one action can take a row of pictures at different angles. `result` set to `film` needs a camera with room on its film, and the pictures use that film instead of `film` and `size`.

> [!NOTE]
> A player's game draws the image ([Who draws the image](/docs/compat/exposure/overview#who-draws-the-image)), so the picture fails when no player is near the spot. A player can keep their view from being used with [apoli:prevent_picture](/docs/compat/exposure/prevent_picture).

## Examples

```json
"entity_action": {
  "type": "apoli:take_picture",
  "selfie": true,
  "flash": true
}
```

This takes a selfie with the flash and gives the entity the photograph.

```json
"entity_action": {
  "type": "apoli:take_picture",
  "entity": "@e[type=minecraft:parrot,limit=1,sort=nearest]",
  "result": "stacked_photographs",
  "count": 4,
  "yaw": "picture_index * 90",
  "pitch": 0
}
```

This takes four pictures through the eyes of the nearest parrot, one facing each way, and gives them as one stack.
