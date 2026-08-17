# Technical Details

This section is aimed at other devs and at anyone curious about how Armor Hider is built under the hood. It's split across a few pages; this one is the overview and the home for the cross-cutting bits (the multi-version build and the compat framework).

## Multi-version build

Armor Hider is a single source tree that builds for Fabric and NeoForge across a wide range of Minecraft versions (1.20.1 and the 1.21.x line through the 26.x snapshots). Multi-version support is handled by [Stonecutter](https://stonecutter.kikugie.dev/), which preprocesses the sources with comment-guarded blocks like `//? if >=1.21.5 {` so a given variant only compiles the code that fits it. The checked-in file always shows one active version, with the others living in commented-out blocks.

Because the render pipeline in particular has changed a lot between versions, you'll see the same feature implemented several different ways behind these guards. [[Render Types]] is a good concrete example of how much the branching adds up.

There's a matching build-time flag for each supported compat mod, set when that mod's version is pinned for the variant being built. Those flags drive `//? if mekanism { ... }` style guards, so a compat's code only compiles into a build that actually has the mod to compile against.

## Networking

Armor Hider syncs your settings and combat events in multiplayer without depending on any loader networking API. It injects its own payload types straight into vanilla's codec registries and gates outgoing traffic behind a handshake so it never risks getting kicked by a vanilla server. There's also a fully independent Paper plugin that re-implements the same wire protocol over Bukkit plugin messaging.

The full protocol (channels, packets, the handshake, serialization and the Paper specifics) is documented at [[Packets]], and the user-facing behavior at [[Multiplayer Sync]].

## Rendering

Armor Hider draws armor and equipment transparent or hidden by mixing into the render layers and, at each one, consulting a registered interceptor that turns the player's config into a per-slot decision. That decision drives one of three outcomes: hide the piece, scale its color's alpha and swap in a translucent render type, or toggle its glint.

The full walkthrough is at [[Render Pipeline]]. The scope system that keeps it composable is at [[Scopes]], and the custom render types (with their per-version implementations) are at [[Render Types]].

## Compat framework

Compatibility with other mods is gated in two independent layers.

The **build-time** layer is the Stonecutter compat flags described above: a compat's source only compiles into a variant that pins the mod.

The **runtime** layer is `CompatManager`, which detects which of the pinned compats are actually installed. Two things make it careful about this. First, detection is done by probing for a class as a *resource* (looking for the `.class` file) rather than loading it, because it runs during mixin-plugin bootstrap where loading Minecraft classes, or some other mods, too early is unsafe. `CompatManager` deliberately imports no Minecraft classes and uses its own standalone logger for the same reason. Second, it runs in two passes: a class-load-free resource probe at mixin time, then a later gap-fill that's allowed to actually load classes but skips anything the resource probe already found. This is why some mods (Iris on NeoForge in particular) are never class-loaded early, which would otherwise break client startup.

Detection keys off a class name (or several) per compat, not a loader mod id, so the same code works on Fabric and NeoForge. Compats that need real setup rather than just a flag (Entity Model Features and Iris) register a `CompatInitializer` that returns a result instead of throwing, and those are run later at client init.

The mixins themselves are the third piece. Compat mixins are marked `@Pseudo` with `require = 0`, so if the target mod (or a method it moved) isn't there, the mixin silently becomes a no-op instead of crashing the game. On top of Stonecutter's compile-time filtering, the mixin config plugins additionally only return the compat mixins whose classes actually exist, and drop specific ones in awkward environments (for example the humanoid armor layer mixin is dropped under the Sinytra Connector, see [[Syntra]]).

For the developer-facing extension points (registering your own combat detection, renderers, color transformers), see the [[Api Overview]].
