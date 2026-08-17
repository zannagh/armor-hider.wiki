# Fabric Resource Loader
## Game and compat versions

| Game Version     | Compatibility Version |
| ---------------- | --------------------- |
| 1.20.x           |                       |
| 1.21.0 / 1.21.1  |                       |
| 1.21.2 / 1.21.3  |                       |
| 1.21.4 - 1.21.8  |                       |
| 1.21.9 - 1.21.10 |                       |
| 1.21.11          |                       |
| 26.1.0 - 26.1.2  |                       |
| 26.2             |                       |

## Description

This is purely a development compatibility. If Fabric API is not present, the mod's assets will not be loaded into the game's resources, leading to missing icons.

The compatibility tests whether Fabric resource loader is present and if not, manually loads the mod assets into the game.

## Known Issues

None

## Technical Details

When `fabric-resource-loader-v0` is absent, a client mixin appends an `ArmorHiderModPackSource` to the pack repository's list of sources (before it's made immutable). That source mounts the mod jar's `assets` directory as a forced, top-priority built-in pack, `armor-hider:builtin`, so the GUI sprites load. When Fabric API's resource loader is present, this is a no-op, since the loader already mounts mod jars as resource packs.
