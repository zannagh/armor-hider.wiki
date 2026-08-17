# Social Configuration

<img height="550" alt="image" src="https://github.com/user-attachments/assets/e5e6c57e-abcd-4576-937a-123300c2f631" />

Social Configuration is about how *other* players look *to you*. Everything on this screen is purely client-side: it changes what your own game draws, and it never affects how anyone else sees you or how you see yourself. You reach it through the "Individual Player Config" button on the main configuration screen.

At the top there's a horizontally scrollable bar of player heads. The first entry is always the "Global configuration", which applies across every server. After it come the heads of players currently online, but only when you're connected to a server that runs Armor Hider and allows individual configs (an admin can turn this off, see [[Advanced Settings]]). Selecting a head gives you an enable/disable switch for that player, a live preview and the full opacity panel, all bound to that one player's override.

## Global configuration

The global configuration entry has three toggle rows on top of its own opacity panel:

* **Other Players: Adjust / Vanilla** decides whether Armor Hider touches other players at all. Set to "Vanilla", everyone else is drawn exactly as the game normally would and the finer controls below stop mattering. The default is "Adjust".
* **Unknown: My Config / Global** decides how players whose settings you can't determine are drawn. This is mainly players who don't run the mod. "My Config" draws them using your own settings, "Global" draws them using the global override panel. The default is "My Config".
* **Use Global Config For Others: ON / OFF** applies the global override to everyone, even players whose own settings the server has told you about. The default is OFF.

## Per-player overrides

If the server allows it, you can also pin an override to a specific player. That override wins over everything else for that player, so you can, for example, always see one particular friend's armor at full opacity regardless of your global settings or what they've configured for themselves.

Per-player overrides are stored per server, so an override you set on one server won't bleed into another. The global override, on the other hand, is server independent and follows you everywhere.

## How a player's appearance is resolved

When Armor Hider draws another player it walks through the following, in order, and uses the first one that applies:

1. If it's you, your own local settings are used.
2. If you've set "Other Players: Vanilla", or the server has disabled individual configs, other players are drawn as the server describes them or as plain vanilla. Your controls below are inert.
3. If the server allows individual configs and you've set a per-player override for that player, the override is used.
4. If "Use Global Config For Others" is on, the global override is used, even over a config the server sent for that player.
5. Otherwise, if the server sent you that player's own configured settings, those are used.
6. For an unknown player, the "Unknown" row decides: "My Config" copies your own settings onto them, "Global" uses the global override.

This is also why the layered behaviour depends on where the mod is installed. On a server without the mod there's no way to learn other players' real preferences, so steps 5 and 6 fall back to your own settings or your global override. See [[Multiplayer Sync]] for the full matrix.
