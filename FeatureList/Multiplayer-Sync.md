# Multiplayer Synchronization

## Server Communication Matrix

Your locally set preferences get sent to the server on change or join. Players joining a server will retrieve the
preference library from the server in order to apply other players' preferences on their client.

The following matrix shows how preferences are resolved depending on where the mod is installed:

| Mod on Server | Mod on Client | Behavior                                                                                                                                                                                                                                                                                                                                         |
|:---:|:---:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Yes | Yes | Full functionality. Your preferences are synced to the server and relayed to other players. You see other players' actual configured armor opacity.                                                                                                                                                                                              |
| Yes | No | No effect. The server stores preferences but the vanilla client cannot render transparency changes.                                                                                                                                                                                                                                              |
| No | Yes | Client-side only. Other players' preferences cannot be determined. Depending on the **"individual configuration"** settings: your own opacity settings are applied to all players or a global 'other player config' is used. Optionally, all others can be just rendered as with vanilla. Combat events will not be passed around in the server. |
| No | No | No effect. The mod is not present.             

The mod knows whether the server runs Armor Hider because a server that does sends a handshake shortly after you join. Until that handshake arrives, the client keeps its own outgoing packets queued rather than firing unknown payloads at what might be a vanilla server (which could get you kicked). If the handshake doesn't turn up within ten seconds, the client assumes vanilla and stops sending. On singleplayer or when you host a LAN world it shortcuts straight to full functionality. The full protocol is documented under [[Packets]].

## Configurations

When you change your settings, your client sends its config to the server, which stores it and re-broadcasts the whole updated library to everyone else. When you join, you receive the entire current library in one go, which is how you immediately see everyone who is already online with their own configured armor.

Not everything in your config travels to the server. The parts that describe how *you* choose to see *other* players (your per-player overrides, your global override and your item exclusion list) stay entirely on your own client and are never broadcast. Only the settings that describe how your own player should be drawn get shared. See [[Social Configuration]] for how those client-only overrides interact with what the server sends you.

Server-wide settings (the admin toggles) are part of the same library. When an operator changes one, it's broadcast to everyone so their clients apply the new baseline. See [[Advanced Settings]].

## Combat Events

Combat detection is synchronized too, so other players see your armor pop to visible when you're fighting, not just you. When your client detects a combat event it tells the server, the server re-stamps it with your authenticated identity (so events can't be forged for other players) and relays it to everyone else. Receiving clients only act on it if combat detection actually applies to that player, either because they've got it enabled for them or because the server forces it on. See [[Combat Detection]].

Combat events only travel when the server runs the mod. On a vanilla server (client-side only), other players won't receive your combat notifications.

Also see [[Packets]].
