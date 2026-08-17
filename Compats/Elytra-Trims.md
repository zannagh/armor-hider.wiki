# Elytra Trims Compatibility

## Game and compat versions

| Game Version     | Fabric         | NeoForge                                       |
| ---------------- | -------------- | ---------------------------------------------- |
| 1.20.x           | 9K6nhsb4/3.9.3 | n/a                                            |
| 1.21.0 / 1.21.1  | KOEvdSw7/3.9.3 | 7mqA6CJO/3.9.3                                 |
| 1.21.2 / 1.21.3  | KOEvdSw7/3.9.3 | 7mqA6CJO/3.9.3                                 |
| 1.21.4 - 1.21.8  | QklJxw1S/4.5.7 | 1.21.4: n/a<br />1.21.5-8: RMLnPwtS/4.5.7       |
| 1.21.9 - 1.21.10 | iLC0LP3D/4.5.7 | GxM8lsm4/4.5.7                                 |
| 1.21.11          | Nzd1iQCn/4.6.2 | u2w6bgX3/4.6.2                                 |
| 26.1.0 - 26.1.2  | NLOF6eKu/4.7.3 | wgUBgHvL/4.7.3                                 |
| 26.2             | tKGLQKLD/4.8.2 | kHpKqNuJ/4.8.2                                 |

## Description

Elytra Trims lets you apply armor trims and other decorations to the elytra. When it's installed, its own pipeline owns how the elytra looks, so Armor Hider steps back and doesn't apply its per-piece opacity to it. You can still fully hide the elytra, but partial transparency is left to Elytra Trims to avoid the visual glitches described below.

## Known Issues

When Elytra Trims is installed, the elytra can currently not be rendered semi-transparent. Instead, Armor Hider will fully hide the Elytra when the opacity is set to 0%, but otherwise not interfere with it.

This is due to the elytra otherwise rendering with visual artifacts (solid blue trims, ...).

## Technical Details

There's no dedicated mixin for Elytra Trims. The behaviour is handled inside `ArmorHiderElytraRenderer`: when Elytra Trims is present and the elytra isn't fully hidden, the renderer returns an ignore result and does not enter the elytra scope, collapsing the options to "fully hide or leave alone". Full hide still cancels the wings layer render. The head and submit-collector mixins also carry Elytra-Trims-aware checks so their opacity isn't applied to Elytra Trims' own layer submissions.
