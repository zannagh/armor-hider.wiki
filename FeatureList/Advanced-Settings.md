# Advanced Settings

Advanced Settings are accessible through 'Other Settings' on Armor Hider's configuration page.

<p align="center">
<img width="545" height="642" alt="image" src="https://github.com/user-attachments/assets/7331eccc-d0c7-47ce-9bfa-f6f1fc604f38" />
</p>

## Local Settings

Regardless of permission level, the 'Other Settings' screen holds a few settings that only affect your own client:

* **Disable Armor Hider features**: The persisted master switch for the whole mod. This is the setting that stays disabled across restarts, unlike the temporary 'K' toggle (see [Keybinds](https://github.com/zannagh/armor-hider/wiki/Configuration#keybinds)).
* **Settings location**: A three-way cycle that controls where the settings screen can be opened from - a button in the vanilla Options screen (the default), embedded directly into the Skin Customization screen, or hidden entirely so the screen is only reachable via the keybind.
* **Debug logging**: Enables time-limited debug logging, useful when you're reporting an issue and want to attach logs.

## Administration

For hosts, these settings require moderator/operator permissions (for compatibility reasons, the mod only checks for permission level >= 3) and are applied server-wide, overriding individual player preferences. If you don't have the required permission level, the admin buttons are shown but greyed out.

* **Armor in combat (server)**: Forces combat detection server-wide - when enabled, armor is always shown for any player in combat, overriding each player's individual combat detection setting - useful for PvP servers
* **Force Armor Hider off for all players**: Forces Armor Hider to be disabled for all players on the server (especially useful when you're running a PvP server and don't want people to hide other players' armors)
* **Armor while invisible (server)**: enforces that armor is rendered when a player has the invisible effect to prevent competitive advantage
* **Individual player configs**: Allows administrators to enable or disable whether connected clients can use the application of individual configurations (both the client-side global and per-player configs) to override how the client sees other players. This is allowed by default.

Permission level is resolved from the player's operator level, or via [[Luck Perms]] (node `armorhider.admin`) if it's installed. On singleplayer or when hosting a LAN world you always have full permission.

## Iris Compatibility

When Iris is present, the 'Other Settings' screen also exposes controls for how partially transparent armor is drawn under a shaderpack. Shaders tend to break normal alpha blending, so Armor Hider falls back to a screen-door dithering technique instead. You can pick the mode and tune it:

* **Iris transparency mode**: None (keep the old translucent path), Dithering (a single static stipple pattern) or Temporal Dithering (the pattern shifts every frame so the shaderpack's anti-aliasing smooths it into a clean fade). Temporal Dithering is the default.
* **Dithering scale**: how fine the stipple grain is.
* **Dithering phases**: how many frames the temporal pattern cycles through.
* **Resolution cap**: an upper bound on the generated texture size, to keep memory in check with HD resource packs.

For the details on why this is needed, see [[Iris]].

<p align="center">
<img width="563" height="631" alt="image" src="https://github.com/user-attachments/assets/e003af10-930d-4b77-86e5-a36c61ce23c6" />
</p>