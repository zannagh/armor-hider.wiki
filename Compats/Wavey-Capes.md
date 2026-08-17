# Wavey Capes Compatibility
## Game and compat versions

| Game Version     | Fabric                                              | NeoForge                                            |
| ---------------- | --------------------------------------------------- | --------------------------------------------------- |
| 1.20.x           | aoyyskwv/1.9.2                                       | n/a                                                 |
| 1.21.0 / 1.21.1  | EcKyPvJR/1.9.2                                       | uuX7ce0R/1.9.2                                      |
| 1.21.2 / 1.21.3  | EcKyPvJR/1.9.2                                       | uuX7ce0R/1.9.2                                      |
| 1.21.4 - 1.21.8  | 1.21.4: EcKyPvJR/1.9.2<br />1.21.5-8: TJiebQCb/1.9.2 | 1.21.4: vjiRyyU7/1.9.2<br />1.21.5-8: C8nMaFFH/1.9.2 |
| 1.21.9 - 1.21.10 | XbBsWRV9/1.9.2                                       | U1F8UD8y/1.9.2                                      |
| 1.21.11          | lGSZdVwH/1.9.2                                       | aurAWvjX/1.9.2                                      |
| 26.1.0 - 26.1.2  | K4cdp1K2/1.9.2                                       | n/a                                                 |
| 26.2             | cp2elfPy/1.10.2                                      | n/a                                                 |

## Description

Wavey Capes replaces the vanilla cape with a physics-simulated one. Armor Hider needs to hide that cape and pull it back onto the body when your armor is hidden, the same way it handles the vanilla cape. This compat makes that work with Wavey Capes' custom cape layer.

## Known Issues

None

## Technical Details

A pseudo mixin on Wavey Capes' `CustomCapeRenderLayer` enters the cape scope on the layer's render (or submit), and wraps the pose translation to zero out the cape's offset when it should be hidden, moving it back onto the body. This mirrors Armor Hider's handling of the vanilla cape layer, which does the same scope entry, offset zeroing and elytra-wing bypass.
