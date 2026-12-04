---
title: "See Invisible (Power Type)"
description: "Lets the holder see invisible entities, drawn see-through."
navigation_title: "See Invisible"
---

Lets the holder see invisible entities. Each invisible entity that matches one of the sources is drawn see-through for the holder, the way invisible teammates are, and other players still can't see it.

Type ID: `apoli:see_invisible`

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `source` | Source or [Array](/docs/datapack/data-types/array) of Sources | `"any"` | Which invisible entities the holder sees, from the table below. |
| `opacity` | [Float](/docs/datapack/data-types/float) | `0.5` | How solid a revealed entity looks, from `0` (not drawn) to `1` (fully solid). |
| `bientity_condition` | [Bi-entity Condition Type](/docs/datapack/bientity-conditions) | _optional_ | Only entities that pass this are revealed, with the holder as the actor and the invisible entity as the target. |

A source is a string or an object:

| String | Object | Reveals |
| --- | --- | --- |
| `"any"` | `{"type": "any"}` | Every invisible entity. |
| `"effect"` | `{"type": "effect"}` | Entities made invisible by the Invisibility effect or an `Invisible` tag. |
| | `{"type": "effect", "effect": "<id>"}` | Entities that have this effect, such as a modded invisibility effect. |
| `"<power id>"` | `{"type": "power", "power": "<power id>"}` | Entities on which this power is active. |
| `"#<tag>"` | `{"type": "power_tag", "tag": "<tag>"}` | Entities on which a power with this [tag](/docs/datapack/introduction/powers#tagging-powers) is active. |

When several of the holder's powers reveal the same entity, the lowest `opacity` wins.

## Examples

```json
{
  "type": "apoli:see_invisible"
}
```

The holder sees every invisible entity at half opacity.

```json
{
  "type": "apoli:see_invisible",
  "source": "effect",
  "opacity": 0.25,
  "bientity_condition": {
    "type": "apoli:distance",
    "comparison": "<=",
    "compare_to": 8
  }
}
```

The holder faintly sees entities hidden by the Invisibility effect when they're within 8 blocks.

```json
{
  "type": "apoli:see_invisible",
  "source": ["#example.stealth", "example:shadow_step"]
}
```

The holder sees entities using any power tagged `example.stealth`, and entities using `example:shadow_step`, but nothing else that's invisible.
