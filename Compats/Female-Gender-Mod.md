# Female Gender Mod Compatibility
## Game and compat versions

| Game Version     | Fabric                                                              | NeoForge         |
| ---------------- | ------------------------------------------------------------------- | ---------------- |
| 1.20.x           | nYZ0oktX/1.20-3.0.1                                                  | n/a              |
| 1.21.0 / 1.21.1  | kJmjQvAS/3.2.1+1.21                                                  | kKffHCGl/3.2.2   |
| 1.21.2 / 1.21.3  | kJmjQvAS/3.2.1+1.21                                                  | kKffHCGl/3.2.2   |
| 1.21.4 - 1.21.8  | 1.21.4: T31mEfNe/4.3.3+1.21.4<br />1.21.5-8: Z3yx6MPE/4.3.4+1.21.7   | n/a              |
| 1.21.9 - 1.21.10 | wV4whY0G/5.0.0-Beta.2+1.21.10                                        | n/a              |
| 1.21.11          | W7WJBV1r/5.0.0-Beta.3+1.21.11                                       | n/a              |
| 26.1.0 - 26.1.2  | VI0GA2EF/5.0.0-Beta.4+26.1                                          | n/a              |
| 26.2             | BGSsrIlj/5.0.0-Beta.4+26.2                                          | n/a              |

## Description

Female Gender Mod (Wildfire's) draws breast armor as a separate layer from the vanilla chestplate. This compat applies chest hiding, opacity and glint control to that breast armor, along with its armor trims, so it fades and hides together with the rest of the chest slot rather than staying behind.

It also handles a subtle physics detail: when the chest is fully hidden, the breast physics would normally still be damped as if a rigid plate were worn, so the compat forces the mod's own "armor physics override" on in that case, letting the jiggle behave as if unarmored.

## Known Issues

None

## Technical Details

A pseudo mixin on `GenderArmorLayer` (called `GenderLayer` on pre-1.21 versions) injects the breast-armor and armor-trim renders to enter and exit the scope and cancel on hide, wraps the opaque-color call to apply transparency, and swaps the cutout and trim render types to translucent. On current versions it also routes the worn item through the [[Armored Elytra]] compat so an armored elytra still draws breast armor.

A separate physics mixin forces the mod's armor-physics override on when the chest is fully hidden. Older monolithic layer versions are handled by a legacy mixin that wraps the chest item lookup to return empty when hidden (so the breast body is drawn but the inline breast armor is skipped, without a partial fade on that build). Which set of mixins compiles is chosen by the build depending on the mod's API generation.
