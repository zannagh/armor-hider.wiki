# First Person Model Compatibility
## Game and compat versions

| Game Version     | Fabric         | NeoForge |
| ---------------- | -------------- | -------- |
| 1.20.x           | n/a            | n/a      |
| 1.21.0 / 1.21.1  | n/a            | n/a      |
| 1.21.2 / 1.21.3  | n/a            | n/a      |
| 1.21.4 - 1.21.8  | n/a            | n/a      |
| 1.21.9 - 1.21.10 | 8kR5GIsh/2.7.2 | n/a      |
| 1.21.11          | EqDE0uC5/2.7.2 | n/a      |
| 26.1.0 - 26.1.2  | PBg45FeB/2.7.2 | n/a      |
| 26.2             | 6sgz2HEq/2.7.2 | n/a      |

## Description

First Person Model draws your own body in first person instead of just floating hands. It does this by cancelling several of the vanilla render layers (head, wings, held item) for the camera player. Armor Hider hooks into those same layers, so without this compat it could enter a render scope that then never gets cleaned up (because First Person Model's cancel skips the point where Armor Hider would normally exit the scope), leaking a transparency or color change into the rest of the frame.

The compat prevents that. It mirrors First Person Model's cancel conditions so Armor Hider simply doesn't enter a scope for a layer that's about to be discarded. There's no visible feature here, it just keeps the two mods from stepping on each other.

This compat is Fabric only.

## Known Issues

None

## Technical Details

`FirstPersonCompat` reproduces First Person Model's suppression conditions: whether the entity is the first-person body, whether the head layer is suppressed (always, for the camera entity), whether the wings layer is suppressed (only while visually swimming, used by the elytra mixin) and whether the held-item layer is suppressed (both arms hidden and not looking down). These guards can be toggled as a group and are counted by a game test so regressions are caught.
