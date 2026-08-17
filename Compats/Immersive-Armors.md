# Immersive Armors Compatibility
## Game and compat versions

| Game Version     | Fabric              | NeoForge            |
| ---------------- | ------------------- | ------------------- |
| 1.20.x           | mGE2GYeN/1.7.2+1.20.1 | n/a               |
| 1.21.0 / 1.21.1  | 4m0lwLNO/1.7.6+1.21.1 | B2YtQYCh/1.7.6+1.21.1 |
| 1.21.2 / 1.21.3  | n/a                 | n/a                 |
| 1.21.4 - 1.21.8  | n/a                 | n/a                 |
| 1.21.9 - 1.21.10 | n/a                 | n/a                 |
| 1.21.11          | n/a                 | n/a                 |
| 26.1.0 - 26.1.2  | De0vtARW/1.8.1+26.1.2 | 1zKCa66X/1.8.1+26.1.2 |
| 26.2             | 8gIhM6R2/1.8.1+26.2 | hga2z8pc/1.8.1+26.2 |

## Description

Immersive Armors replaces the vanilla equipment layer with its own, drawing each armor set as a list of custom pieces. Because it cancels the vanilla layer, Armor Hider's normal armor hooks never see these items, so this compat routes hiding, opacity and glint control into Immersive Armors' own piece pipeline instead.

## Known Issues

On versions before 26.1, the cape piece keeps its full opacity (it can't be faded), though full hiding still works.

## Technical Details

Two pseudo mixins do the work. One targets the individual piece types (layer, model, gear, cape, item pieces) and opens and closes an armor-piece scope around each piece's render, kept self-contained so it survives the ordering race against Immersive Armors' own cancel, and swaps the hardcoded cutout render type to translucent for gear and cape pieces. The other targets the shared base piece and owns the two common levers: fading the piece's packed color and swapping the cutout render type to translucent, plus suppressing both the intrinsic glint and the item glint. Between them they cover the float-color, packed-color and submit-collector rendering eras across versions.
