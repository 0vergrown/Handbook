---
title: "Picture (Item Condition Type)"
description: "Checks what an Exposure picture shows and where it was taken."
navigation_title: "Picture"
---

Checks an Exposure picture: what it shows, who took it, and where. It fails for items without a picture, and reads the first photograph of stacked photographs and the newest frame of developed film.

Type ID: `apoli:picture`

> [!NOTE]
> This type needs [Exposure](https://modrinth.com/mod/exposure) and doesn't exist without it.

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `film` | [String](/docs/datapack/data-types/string) | _optional_ | `color` or `black_and_white`. |
| `selfie` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | Whether the picture is a selfie. |
| `taken_by_holder` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | Whether the item's holder took the picture. |
| `dimension` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Dimensions the picture was taken in. |
| `biome` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Biomes the picture was taken in. |
| `structure` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Structures the picture was taken inside. One of them is enough. |
| `entity_type` | [Identifier](/docs/datapack/data-types/identifier) or [Array](/docs/datapack/data-types/array) of Identifiers | _optional_ | Passes when the picture shows an entity of one of these types. |
| `has_center` | [Boolean](/docs/datapack/data-types/boolean) | _optional_ | Whether the camera pointed at a block within 100 blocks. |
| `comparison` | [Comparison](/docs/datapack/data-types/comparison) | _optional_ | Compares the number of entities in the picture with `compare_to`. |
| `compare_to` | [Integer](/docs/datapack/data-types/integer) or [Expression](/docs/datapack/data-types/expression) | `1` | The number to compare with. |

## Examples

```json
"item_condition": {
  "type": "apoli:picture",
  "entity_type": "minecraft:ender_dragon",
  "taken_by_holder": true
}
```

This passes for a picture of the Ender Dragon that the holder took themselves.
