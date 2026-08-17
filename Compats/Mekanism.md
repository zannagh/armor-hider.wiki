# Mekanism Compatibility
## Game and compat versions

| Game Version     | Fabric | NeoForge             |
| ---------------- | ------ | -------------------- |
| 1.20.x           | n/a    | n/a                  |
| 1.21.0 / 1.21.1  | n/a    | 5KzzycBT/10.7.19.85  |
| 1.21.2 / 1.21.3  | n/a    | n/a                  |
| 1.21.4 - 1.21.8  | n/a    | n/a                  |
| 1.21.9 - 1.21.10 | n/a    | n/a                  |
| 1.21.11          | n/a    | n/a                  |
| 26.1.0 - 26.1.2  | n/a    | n/a                  |
| 26.2             | n/a    | n/a                  |

## Description

Mekanism draws its MekaSuit and custom armor through its own renderer, so this compat makes that armor obey Armor Hider's hiding and opacity. There's an extra wrinkle here: the MekaSuit is a full-body model that sits over the player, so simply fading or hiding it would reveal a hole where the body underneath isn't drawn. To avoid that, Armor Hider redraws the player's body parts underneath the suit when it's faded, so you see the body through the transparency instead of empty space.

This compat is NeoForge only.

## Known Issues

None

## Technical Details

A pseudo mixin on `MekanismArmorLayer` enters the armor-piece scope around `renderArmorPart`, calls the under-armor body fill-in when the piece is faded, cancels on full hide, and reroutes the MekaSuit's buffer to a translucent render type. A second mixin on the MekaSuit render scales the piece color's alpha by the configured transparency.

The under-armor pass (`MekanismRenderCompat`) only redraws the body parts that were actually hidden this frame, to avoid doubled or offset arms, and slightly shrinks the chest and head meshes so they don't flicker through the smaller MekaSuit mesh. If [[Figura]] is present and the player has an avatar, the vanilla under-armor pass is suppressed and only the head draw is delegated to Figura where appropriate.
