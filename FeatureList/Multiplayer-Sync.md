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

## Configurations

## Combat Events

Also see [[Packets]].
