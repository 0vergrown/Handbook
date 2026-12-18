---
title: Textures and assets in a data pack
description: "A data pack can carry its own textures and resource pack files, and Apoli sends them to every player."
---

A data pack can carry the textures and resource pack files it needs, so an origin or a power ships as one pack and players have nothing else to install. Apoli sends the files from the server to each player when they join and after `/reload`. A player who already has a file doesn't download it again.

There are two kinds, and each has its own folder in the pack.

| Folder | Holds | On the player's game |
| --- | --- | --- |
| `data/<namespace>/textures/` | PNG textures | Registered as textures named `<namespace>:textures/...`, with no resource reload. |
| `assets/`, next to `data/` | Anything a resource pack holds | Loaded as an always-on resource pack, with a resource reload. |

```txt
my_pack/
├── pack.mcmeta
├── data/
│   └── mypack/
│       ├── powers/
│       └── textures/
│           └── entity/
│               └── ember_skin.png
└── assets/
    └── mypack/
        ├── geo/
        │   └── tail.geo.json
        └── textures/
            └── entity/
                └── tail.png
```

## Data pack textures

A PNG at `data/mypack/textures/entity/ember_skin.png` is the texture `mypack:textures/entity/ember_skin.png`. It works anywhere a power draws a texture by its ID, such as the `texture_location` of [apoli:custom_model_render](/docs/datapack/powers/custom_model_render), the `sprite_location` of a [HUD bar](/docs/datapack/data-types/hud-render) and the texture of an [apoli:overlay](/docs/datapack/powers/overlay).

```json
{
  "type": "apoli:custom_model_render",
  "texture_location": "mypack:textures/entity/ember_skin.png",
  "render_as_overlay": true
}
```

This draws `data/mypack/textures/entity/ember_skin.png` over the holder's skin, with no resource pack involved.

A texture that a resource pack or the game already has under the same ID is left alone, so the resource pack wins.

> [!WARNING]
> A few parts of Apoli read the PNG file from the resource packs instead of drawing the texture by its ID. They don't find data pack textures, so put those images in the pack's `assets` folder.
>
> - The `texture` of an [apoli:custom](/docs/datapack/data-types/custom-particle) particle. The particle is cut from the file, so a data pack texture draws nothing.
> - Animated textures. The `.png.mcmeta` file is read from the resource packs.
> - The size of a texture `icon`. With a data pack texture the size is assumed to be 16 by 16 pixels and the log says so, so only a 16 by 16 image is drawn correctly. Origins reads badge sprite sizes the same way.
> - The `fallback` of a HUD bar. The check only looks at resource packs, so a data pack texture counts as missing and a fallback that exists is drawn instead.

## Data pack assets

The `assets` folder of a data pack is sent to players and loaded on their game as a resource pack named "Data pack assets". It holds anything a resource pack can: models, sounds, language files, fonts, animated textures, and the `.geo.json` models and animations of [apoli:custom_model_render](/docs/datapack/powers/custom_model_render).

```json
{
  "type": "apoli:custom_model_render",
  "mode": "geometry",
  "model_location": "mypack:tail",
  "texture_location": "mypack:textures/entity/tail.png"
}
```

This draws `assets/mypack/geo/tail.geo.json` from the data pack's `assets` folder, textured with `assets/mypack/textures/entity/tail.png`.

- Every enabled data pack that is a folder or a zip file on the server's disk is read, wherever it was loaded from: the world's `datapacks` folder, or a folder that a mod for global data packs adds. The game's own packs and packs inside a mod's jar aren't. A pack installed as a mod loads its files on its own, as [Packs installed as mods](#packs-installed-as-mods) explains.
- Symbolic links inside the `assets` folder are skipped.
- When two data packs hold the same file, the later pack wins, as it does for data.
- The pack sits above the player's own resource packs, so its files replace files of the same name in them, and the player can't turn it off in the pack menu.
- A file path is `<namespace>/<path>`, made of characters an ID allows, and at most 256 characters. A file with any other name is skipped with a warning.
- The game reloads resources the first time a player joins with a new set of files, as it does when a resource pack is switched on. After that it reloads only when the set of files changes.

An assets pack that only adds files of its own stays loaded after the player leaves. One that replaces other files, such as a vanilla texture or any language file, is removed when the player joins a server that sends no assets, within ten seconds of joining, so it doesn't follow them to the next server.

If a resource reload fails while the pack is loaded, Apoli drops the pack so the game can recover, and doesn't apply it again until the game restarts.

## Packs installed as mods

A data pack can also be turned into a mod, for example with Modrinth's "Package as mod" option, and installed in the `mods` folder. On a game that has the mod, the mod loader loads the jar's `assets` folder like any other mod's. Apoli also loads the PNGs in the jar's `data/<namespace>/textures/` folders under the same IDs a data pack texture gets, so `data/mypack/textures/entity/ember_skin.png` inside the jar is still `mypack:textures/entity/ember_skin.png`. A resource pack or another mod with a texture of the same ID still wins.

These files load with the rest of the game's resources when it starts. The server never sends them, so nothing is downloaded or cached for them and they cause no extra resource reload. They are ordinary resources on that game, so the parts of Apoli in the warning under [Data pack textures](#data-pack-textures) find them too.

Players who don't have the mod get none of these files. To reach those players, put the pack in the world's `datapacks` folder too, or in any other folder the server loads data packs from.

When the same pack is both in the `datapacks` folder and installed as a mod on a player's game, the server still sends its list, and the player's game checks each file against what it already has:

- A data pack texture whose ID the game already has is skipped, as for any resource pack, and the copy in the mod is used.
- An asset file is skipped when the copy the game would use right now has exactly the same contents, whether it comes from the mod or from a resource pack. When every file is skipped, the server's files need no "Data pack assets" pack and no resource reload.
- An asset file with different contents is downloaded and loaded on top, as usual. A `.mcmeta` file is always downloaded along with the file it belongs to.

## Limits

| Limit | Textures | Assets |
| --- | --- | --- |
| One file | 2 MB | 16 MB, up to the total in the [server config](#server-config) |
| Number of files | 1024 | 4096, up to 16384 in the server config |
| All files together | 32 MB | 64 MB, up to 250 MB in the server config |
| Name | 200 characters for the whole ID | 256 characters for the path |
| Image size | 4096 by 4096 pixels | |

The server skips a file that is too big or has too long a name, and writes a warning in its log. Once the files reach the number or total size limit, the rest are left out, with one warning. An empty file is skipped without one. On the player's game, all data pack textures together may use about 48 million pixels, which is roughly 190 MB of video memory. A texture that would go past that is skipped and the game's log says so.

## How the files travel

The server lists its files with a SHA-1 hash for each one. The client asks only for the files it doesn't have in its cache, and the server sends them in 30 KB chunks, a few at a time for each player so a slow connection isn't flooded. The list goes out when a player joins and after `/reload`.

The cache lives in the game folder, in `apoli-texture-cache` for textures and `apoli-asset-cache` for assets. Files are named by their hash, so deleting a cache folder only makes the next join download the files again.

## Server config

`config/apoli-pack-assets.json` on the server turns either part off and sets the asset limits. The server creates it with the defaults the first time it starts, and adds any setting the file is missing.

```json title="config/apoli-pack-assets.json"
{
  "data_pack_textures": true,
  "data_pack_assets": true,
  "data_pack_assets_max_total_mb": 64,
  "data_pack_assets_max_file_mb": 16,
  "data_pack_assets_max_files": 4096
}
```

The total can be 1 to 250 MB, one file 1 MB up to the total, and the number of files 1 to 16384. A value outside those ranges is moved inside them, with a warning in the log. Players download up to 250 MB and 16384 files from a server, so a higher setting on the server doesn't need a change on their side.

The file is read once when the server starts, so a change needs a restart. When a part is off, players are sent an empty list for it, and anything they already received from this server for that part is dropped.
