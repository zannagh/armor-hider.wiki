# Luck Perms Compatibility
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

Luck Perms is a permissions plugin. Armor Hider uses it, when it's present on the server, to decide who is allowed to change the server-wide admin settings (see [[Advanced Settings]]). This gives operators a way to grant admin access to specific players or groups rather than only to server operators.

The permission node is `armorhider.admin`. A player holding it is treated as having full permission; otherwise Armor Hider falls back to their normal operator level.

## Known Issues

None

## Technical Details

On the mod (Fabric/NeoForge server) side, `LuckPermsHook` maps the `armorhider.admin` node to a permission level (4 if held, otherwise 0) and is isolated so it only class-loads when Luck Perms is actually present. It's called from `ServerUtil.getPermissionLevelForPlayer`, which short-circuits if the player's vanilla operator level is already high enough and only queries Luck Perms otherwise. The resolved level is sent to the client in the permission packet, and the client's admin controls unlock at level 3 and above.

The Paper plugin has its own equivalent (`PermissionResolver` and its own `LuckPermsHook`) that detects Luck Perms at enable time and resolves permission through the operator status, Bukkit's permission check, and the Luck Perms API.
