# Figura Compatibility
## Game and compat versions

| Game Version     | Fabric | NeoForge             |
| ---------------- | ------ | -------------------- |
| 1.20.x           | n/a    | n/a                  |
| 1.21.0 / 1.21.1  | n/a    | yXFi1fed/0.1.5+1.21.1 |
| 1.21.2 / 1.21.3  | n/a    | yXFi1fed/0.1.5+1.21.1 |
| 1.21.4 - 1.21.8  | n/a    | n/a                  |
| 1.21.9 - 1.21.10 | n/a    | n/a                  |
| 1.21.11          | n/a    | n/a                  |
| 26.1.0 - 26.1.2  | n/a    | n/a                  |
| 26.2             | n/a    | n/a                  |

## Description

Figura lets players use custom avatars. Armor Hider's Figura compatibility is small and mostly exists to keep the [[Mekanism]] under-armor body redraw from fighting with a Figura avatar. When a Figura avatar is active, Armor Hider makes sure head rendering is enforced correctly and lets Figura own the parts of the model it's responsible for.

## Known Issues

None

## Technical Details

`FiguraCompat` exposes `shouldEnforceHeadRendering(slot, ...)`, which returns true when Figura is present, the slot is the head, and the supplied checks pass. There's no dedicated mixin; the result is consumed by `MekanismRenderCompat` to decide whether to skip the vanilla under-armor pass and delegate the head to Figura.
