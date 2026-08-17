# Armored Elytra Compatibility
## Game and compat versions

| Game Version     | Fabric         | NeoForge |
| ---------------- | -------------- | -------- |
| 1.20.x           | n/a            | n/a      |
| 1.21.0 / 1.21.1  | n/a            | n/a      |
| 1.21.2 / 1.21.3  | n/a            | n/a      |
| 1.21.4 - 1.21.8  | n/a            | n/a      |
| 1.21.9 - 1.21.10 | n/a            | n/a      |
| 1.21.11          | n/a            | n/a      |
| 26.1.0 - 26.1.2  | n/a            | n/a      |
| 26.2             | IbMR9Ie6/1.14.1 | n/a     |

## Description

Armored Elytra combines a chestplate and an elytra into a single worn elytra item, storing the chestplate's data inside it. The mod swaps the chestplate back in when the vanilla armor layer draws, but [[Female Gender Mod]] reads the raw worn item, sees a plain elytra, and skips breast armor, so the breast armor would disappear. This compat teaches Armor Hider to recognise the stored chestplate so Female Gender Mod's breast armor is still drawn and then fades with your chest opacity.

## Known Issues

None

## Technical Details

`ArmoredElytraCompat` decodes the chestplate stored in the elytra's custom data and returns it in place of the elytra, but only when the Armored Elytra mod is actually installed (otherwise a plain elytra would wrongly be treated as chest armor). The Female Gender Mod mixins call into this so their asset and config lookups see the underlying chestplate.
