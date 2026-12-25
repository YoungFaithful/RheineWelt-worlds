# RheineWelt worlds

Baked 3D worlds ("world packs") for [RheineWelt](https://github.com/YoungFaithful/RheineWelt),
an open-world driving game engine for the browser. The first region is
Düsseldorf, id `de-0211-duesseldorf`.

The packs are not stored in git: they are files of this repository's releases.

## Get a world

In a checkout of the `RheineWelt` repository:

```sh
pnpm world:get
```

This fetches the pack that `regions/<id>/region.json` names there, checks each
part against its checksum and unpacks it into `worlds/<id>/`. While `world` in
that file is `null`, no pack has been released for the region.

## Layout of a release

One release per region and version, with the tag `<region>/v<version>`:

| File | Contents |
|---|---|
| `pack.json` | list of the parts, each with address, size and SHA-256 checksum |
| `centre.tar.gz` | the first four tiles of 500 m |
| `overview.tar.gz` | the far view |
| `sounds.tar.gz` | the sounds of the world |
| `full-*.tar.gz` | the whole city, only in releases that include it |

A published release is never changed or deleted: newer packs may point to its
parts. The format is described in `tools/world/README.md` of the `RheineWelt`
repository.

## Data sources and licences

| What | Source | Licence |
|---|---|---|
| Map-derived data: roads, paths, water, land use, street furniture, names, and what is made from them | © OpenStreetMap contributors, https://www.openstreetmap.org/copyright, extract by Geofabrik, https://download.geofabrik.de | ODbL 1.0, text in [LICENSE](LICENSE) |
| Terrain, buildings, aerial photos, height above ground, airborne laser points | Geobasis NRW, https://www.opengeodata.nrw.de/produkte/geobasis/ | Datenlizenz Deutschland – Zero – Version 2.0, https://www.govdata.de/dl-de/zero-2-0 |
| Landmark models | own work, no third-party geometry; sources in `landmarks/<name>/CREDITS.txt` in the pack | see `NOTICE.md` in the `RheineWelt` repository |
| Lettering on generated shop signs | Aileron typeface by Dot Colon | CC0 1.0 (as stated on the designer's page) |
| Sounds | recordings by many authors, and own work | each file under its own licence: CC0 1.0, CC BY 3.0, CC BY 4.0 or own work |

The sound pack lists every file with source, author and licence in
`licences.json`, and the credit lines that CC BY requires in
`CREDITS-audio.md`. Both lie inside `sounds.tar.gz`. All recordings were
changed.

Whoever shows or passes on a world must name its sources:

> © OpenStreetMap contributors, ODbL 1.0; Geobasis NRW, dl-de/zero-2-0

The full list is `CREDITS.md` in the `RheineWelt` repository.
