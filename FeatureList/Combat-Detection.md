# Combat Detection

With combat detection enabled, your armor automatically becomes visible when you take or deal damage.

At the moment combat is detected, the armor snaps to fully opaque and then fades linearly back to your configured opacity over the next 10 seconds. Any fresh combat event resets that window, so as long as you keep fighting your armor stays visible. This works even if a slot is set to 0% opacity - it un-hides for the duration of combat and hides again once the window runs out.

**Enabled Combat Detection**
![CombatDetection](https://github.com/user-attachments/assets/00f191e3-3997-4b83-ac41-7c169aae9d52)

**Disabled Combat Detection**
![NoCombatDetection](https://github.com/user-attachments/assets/fd7af6a4-8f5d-4a42-99bb-57804bc7ecca)

The server admin (if the server you're playing on is running the mod) can enforce combat detection to be used for everyone.

Futhermore, if the server is running the mod, combat events are fully synchronized. If you encounter combat, all other players using Armor Hider receive a "Combat Notification" from the server. Additionally, if the server itself encounters a combat event for one of the players, it sends a similar "Combat Notification" to all players.
