# Fantasy Armor Compatibility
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

Fantasy Armor draws its custom chest armor through GeckoLib. When Armor Hider hides or modifies the chest, the player's arms could be left invisible as a side effect. This compat forces the arms back on so they don't disappear.

Because Fantasy Armor renders through GeckoLib, this compat only takes effect when [[Gecko Lib]] is present as well.

## Known Issues

None

## Technical Details

`FantasyArmorCompat` sets the player model's left and right arm and sleeve parts visible again whenever the chest slot is being modified, and resets them afterwards. The compat is gated so that it only activates when both Fantasy Armor and GeckoLib are detected.
