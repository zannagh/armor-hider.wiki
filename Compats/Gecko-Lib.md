# Gecko Lib Compatibility
## Game and compat versions

| Game Version     | Fabric                                                    | NeoForge                                                  |
| ---------------- | --------------------------------------------------------- | --------------------------------------------------------- |
| 1.20.x           | V5QnDeov/4.2.2                                             | n/a                                                       |
| 1.21.0 / 1.21.1  | dnJdtm0u/4.9.2                                             | tPkJmim6/4.9.2                                            |
| 1.21.2 / 1.21.3  | 11VBhLU2/4.5.8                                             | UvKZBX05/4.5.8                                            |
| 1.21.4 - 1.21.8  | 1.21.4: HFSs3Co0/4.8.5<br />1.21.5-8: k4Azk0wN/5.2.2       | 1.21.4: eQtABRub/4.8.5<br />1.21.5-8: KPEgpbCC/5.2.2       |
| 1.21.9 - 1.21.10 | 7qjQQSWv/5.3-alpha-3                                       | xji1VqGU/5.3-alpha-3                                      |
| 1.21.11          | G1BvHQDL/5.4.5                                             | FpONDAt3/5.4.5                                            |
| 26.1.0 - 26.1.2  | yUpAp23B/5.5                                               | ScUAwGRA/5.5                                              |
| 26.2             | GdrAq4td/5.5.2                                             | Y5jWG02T/5.5.2                                            |

## Description

GeckoLib is an animation library that a lot of mods use to draw custom armor. That armor is rendered through GeckoLib's own renderer rather than the vanilla armor layer, so without this compat Armor Hider wouldn't be able to touch it. With the compat, GeckoLib armor obeys hiding, opacity and glint control just like vanilla armor.

GeckoLib is also the backing library for [[Fantasy Armor]], which is why that compat only takes effect when GeckoLib is present too.

## Known Issues

None

## Technical Details

The work happens in a pseudo mixin on GeckoLib's `GeoArmorRenderer` (the class moved package in newer GeckoLib versions, which the preprocessor accounts for). On current versions it injects the per-piece render and delegates to `AhGeckoLibRenderer`, which enters the armor-piece scope and applies transparency by mutating GeckoLib's per-slot render-color data ticket, pushing and popping the original color on a per-player stack. It also swaps in the translucent armor render type when a piece is faded. Older versions use shadowed fields for the current slot, stack and entity, modify the render color variable directly, and wrap `hasFoil()` for the glint toggle.

`AhGeckoLibRenderer` registers against the `ALL` scope, so it's consulted as a fallback for any slot GeckoLib draws. It's also the reference implementation for the render interception API, see [[Api Overview]].
