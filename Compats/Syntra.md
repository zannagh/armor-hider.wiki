# Syntra Compatibility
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

This isn't a rendering feature, it's an environment adaptation. Syntra (Sinytra Connector) lets you run Forge/NeoForge mods on a Fabric client. In that setup some of the bytecode Armor Hider hooks into has been patched by the connector, which breaks one of Armor Hider's mixins. When Armor Hider detects that it's running under the connector, it drops that mixin so the game still starts cleanly.

## Known Issues

None

## Technical Details

Detection is by the presence of the connector's mod launcher class. When found, Armor Hider's client mixin plugin sets a flag and excludes the humanoid armor layer render mixin, whose `@WrapOperation` targets don't match the Forge-patched bytecode. Everything else works as normal.
