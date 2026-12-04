---
title: "Prevent Picture (Power Type)"
description: "Keeps the holder out of pictures."
navigation_title: "Prevent Picture"
---

Keeps the holder out of pictures, like a vampire that never shows up on film. It can hide them from the image, leave them out of the picture's records, or both.

Type ID: `apoli:prevent_picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only applies to pictures where this passes, with whoever takes the picture as the actor and the holder as the target. |
| `hide` | [Boolean](/docs/datapack/data-types/boolean) | `true` | The holder isn't drawn in the image. |
| `subject` | [Boolean](/docs/datapack/data-types/boolean) | `true` | The holder isn't recorded as being in the picture, so the types in this section and Exposure's own records of who is in a picture don't see them. |
| `taken_from` | [Boolean](/docs/datapack/data-types/boolean) | `true` | [apoli:take_picture](/docs/compat/exposure/take_picture) can't take a picture through the holder's eyes, unless it places the camera with `x`, `y`, `z` or `dimension`. |

## Examples

```json
{
  "type": "apoli:prevent_picture",
  "subject": false
}
```

The holder never shows up in pictures, but powers that react to being pictured still find them.
