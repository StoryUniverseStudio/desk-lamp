# Desk lamp: notes for AI agents

One adjustable desk lamp for Blender, with a bendy neck and a cone shade. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Desk lamp.blend` | One adjustable object |
| `asset.json` | The version. [Format](https://github.com/StoryUniverseStudio/asset-format) |

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Desk lamp.blend", link=False) as (src, dst):
    dst.objects = ["Desk lamp"]
lamp = dst.objects[0]
bpy.context.scene.collection.objects.link(lamp)

modifier = lamp.modifiers["Desk lamp"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Reach"]).value = 0.2
getattr(modifier.properties.inputs, ids["Head tilt"]).value = 0.2
lamp.update_tag()
```

## What to rely on

- **Origin:** under the middle of the base. The neck leans towards -Y.
- **Material slots:** `Paint`, `Neck`, `Inside`, `Bulb`, `Switch`. **UVs:** `UVMap`, in metres. **Attributes:** `wear`, on points, 0 to 1.
- Units are metres.

## Known traps

- **There's no cord.** [Power cord](https://github.com/StoryUniverseStudio/power-cord) can make one.

## Change it

The script is `desk-lamp/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Render it lit, from the front and from below the shade, at all three detail levels.
