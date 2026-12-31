# Desk lamp

One adjustable desk lamp for Blender, with a bendy neck and a cone shade.

![A black desk lamp that is on, and a red one that is off](images/preview.jpg)

- **Poseable:** height, reach and the angle of the head
- **Bendy neck:** with every ring modelled in Hero
- **Complete:** a hollow shade with a bulb inside, and a switch on the base
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Desk lamp.blend`, or append the **Desk lamp** object to your scene. Select it and change the settings in its **Desk lamp** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Paint** and **Inside** go with [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), **Neck** with [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel), **Bulb** with [Light cover](https://github.com/StoryUniverseStudio/light-cover), and **Switch** with [Plastic](https://github.com/StoryUniverseStudio/plastic).

It stands on the table, and the origin is under the middle of the base. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Height | To the top of the neck |
| Reach | How far the neck leans forward |
| Head tilt | 0 points straight down |
| Shade width | Across the open end |
| Shade length | Top to bottom |
| Base width | Across the foot |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed edges, for materials that show wear |
| Paint, Neck, Inside, Bulb, Switch | The materials |
| Detail | Hero, Standard or Background |

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "lamp:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Lamp | 150 mm × 338 mm × 365 mm | As you would leave it |
| Lamp low | 150 mm × 373 mm × 285 mm | Bent over a page |
| Lamp upright | 150 mm × 276 mm × 455 mm | With its head turned out |

Sizes are X × Y × Z.

Names, sizes and origins match at every level, so you can swap one level for another.

## Where the design comes from

It's a common kind from the 1990s and 2000s. The sizes are estimates, and it isn't a copy of any maker's. It's made to go with [Dorm room](https://github.com/StoryUniverseStudio/dorm-room).

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Powder coat](https://github.com/StoryUniverseStudio/powder-coat), [Zinc-plated steel](https://github.com/StoryUniverseStudio/zinc-plated-steel), [Light cover](https://github.com/StoryUniverseStudio/light-cover) and [Plastic](https://github.com/StoryUniverseStudio/plastic).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.1:** at Background, flat faces now look flat, instead of catching the light as if they were curved. Hero and Standard are the same as before
- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
