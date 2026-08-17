# Render Pipeline

This page walks through how Armor Hider actually changes what you see, from the game deciding to draw a player down to a specific armor piece coming out hidden, faded or recolored. It's aimed at other devs. For the pieces referenced here, see also [[Scopes]], [[Render Types]] and [[Api Overview]].

The short version: Armor Hider mixes into the render layers, and at each one it asks a registered interceptor what to do. The interceptor resolves the player's config for that slot into a decision, and downstream mixins read that decision to hide the piece, scale its color's alpha and swap in a translucent render type, or toggle its glint.

## Getting the player's identity to the render

Since Minecraft 1.21.2 the live entity is no longer available once the render state has been extracted, so Armor Hider has to carry identity on the render-state object itself.

`IdentityCarrier` is a duck interface injected onto `Player` (all versions) and onto the player render state (1.21.2+). It exposes the things the pipeline needs without holding the entity: the player name, the worn head item, whether the player is flying, blocking or invisible, and the per-slot modifications. Its methods are namespaced (`armorHider$...`) to avoid colliding with vanilla `LivingEntity` methods, which in a remapped production environment would throw at runtime.

When the render state is built (`extractRenderState`), Armor Hider copies the carrier from the live entity onto the state. Only player render states carry identity; everything else is filtered out with an `instanceof` check at each mixin.

## Phases and scopes

Two kinds of scope frame the work, both covered in detail in [[Scopes]]:

- The global render *phase* (`LEVEL_RENDER` / `ENTITY_RENDER`), set from mixins around `renderLevel` and the per-entity dispatch. Equipment hiding only applies during level render, so HUDs and game logic still see the real items.
- The per-concern render *scope* (`ARMOR_PIECE`, `ELYTRA`, `CAPE`, `OFFHAND`, `HEAD`), one active modification context per concern.

## The interception registry

Interceptors are `AhRenderer` implementations keyed by scope. When a render mixin fires, it asks the registry for the renderer matching its scope. Resolution goes: the lowest-priority renderer registered for that exact scope, then the lowest-priority renderer registered for `ALL` as a catch-all, then a no-op renderer so the result is never null. Lower numeric priority wins, and ties resolve in registration order. The default priority is 1000, so registering below that overrides a built-in.

The built-in interceptors, all registered at the default priority, are the item/armor-piece renderer, the cape renderer, the elytra renderer, the offhand renderer, the head renderer, and the GeckoLib renderer (which registers on `ALL`). Each one encodes the scope-specific short-circuits, for example:

- the cape renderer only suppresses the cape when the chest is hidden, the item is an elytra and the player is flying
- the elytra renderer ignores the elytra while flying (the wings are the flight indicator), steps back entirely when [[Elytra Trims]] is present, and on a full hide only cancels rather than entering the scope (a leaked hide-scope would turn later submissions invisible, which bites especially on NeoForge)
- the offhand renderer ignores an empty hand, and ignores a shield while blocking if "show shield when blocking" is on
- the head renderer works off the worn head item, not the helmet slot

## The interceptor contract

Each renderer's `intercept(...)` returns a `RenderInterceptionResult` with three meaningful outcomes:

1. **Ignore.** Vanilla proceeds untouched.
2. **Intercept without cancel.** The caller enters the scope and the underlying render still runs, with modifications applied.
3. **Intercept and cancel.** The renderer has already cancelled the mixin callback (the piece is fully hidden), so the caller bails without entering a scope.

The `AbstractArmorHiderRenderer` base class implements the default logic: an empty modification means ignore; a hide means cancel and intercept; anything else means intercept without cancel. It also runs any conditional suppressors first (see below).

## The per-slot decision

Everything resolves opacity through one place: `SlotModification.of(playerName, slot, stack)`. This is where the config actually gets read. It:

- resolves the `PlayerConfig` for that player through the client config manager (which walks the [[Social Configuration]] precedence chain)
- short-circuits to empty when the mod is globally disabled, the config disables Armor Hider, the name is blank, or "disable for others" applies to a non-local player
- reads the per-slot opacity from the config
- applies combat detection, which raises the opacity toward fully visible during a combat window (this happens *before* the hide decision is derived, so a 0% piece un-hides during combat)
- layers on item-specific rules: excluded items are left alone, a worn skull is left alone if the head-block toggle is off, and a plain (non-armored) elytra worn in the chest slot follows its own decoupled elytra opacity and glint

Out of it come a few derived booleans that the rest of the pipeline keys off:

- `shouldHide` when the piece is effectively at zero opacity
- `needsTranslucency` when the piece is genuinely faded (below roughly full opacity)
- `needsModification` when it's faded *or* its glint is toggled off

The distinction between `needsTranslucency` and `needsModification` matters. The render-type swap onto the depth-write-disabled translucent pipeline only happens on `needsTranslucency`. A fully opaque piece that only has its glint turned off stays on the normal depth-writing armor type, because putting it on the translucent type would make it read see-through under a shaderpack. Glint suppression is applied separately.

## The three visual outcomes

Once a scope is entered, the downstream mixins query the active scope and call into the bound modification API:

- **Hide.** The interceptor cancelled the render callback at the start; nothing draws.
- **Translucent.** The color's alpha is scaled down and the render type is swapped to one of Armor Hider's no-depth-write translucent types (see [[Render Types]]).
- **Recolor / glint.** The "has foil" query is answered with the inverse of the glint toggle, turning the enchantment glint on or off.

## A worked example

For vanilla armor on a current version, the flow through the equipment mixins is roughly:

1. At the start of the equipment layer render, the scope is resolved from the item, the interceptor is consulted, and the scope is entered.
2. Each armor piece enters and exits the armor-piece scope around its own render.
3. The "has foil" expression is redirected to the glint decision.
4. The call that resolves the armor's cutout render type is wrapped to resolve the (optionally vanilla-fallback) texture and swap to the translucent armor type.
5. The armor-trim render type is wrapped the same way.
6. The model submission's color is passed through the transparency scaling (and, in combat with "use vanilla model" on, the vanilla model is substituted).
7. The render order is nudged so elytra and skull draw in the right order relative to the body.

## Conditional suppression

Some situations call for Armor Hider to step back and let the game render as if it weren't hooked at all. That's what conditional suppressors do. The invisibility handling is the main one: an `InvisibilitySuppressor` is registered on `ALL`, and it suppresses interception when the player is invisible and either the server enforces "armor while invisible" globally or the player's own config says to respect invisibility. When a suppressor matches, the renderer returns an empty modification and vanilla draws normally.

## Supporting machinery

A few pieces sit alongside the core flow:

- **Color math.** `ColorMath` isolates the ARGB arithmetic behind the version split (a vanilla `ARGB` helper on newer versions, manual bit-twiddling on older ones). `DefaultColorTransformer` is the built-in `AhColorTransformer` and can be replaced through the API.
- **Vanilla texture fallback.** For the combat "use default model" feature, `VanillaArmorTextureManager` swaps a resource-pack-overridden armor texture back to the pristine vanilla one by pulling the bottom-of-stack resource and registering it as a dynamic texture, cached and invalidated on resource reload.
- **Shader dithering.** Under an Iris shaderpack, alpha blending breaks, so on the affected versions faded armor is instead drawn opaque with a screen-door dither baked into its alpha. See [[Iris]].
- **After-terrain deferral.** On newer versions the no-depth-write translucent submissions are collected and deferred until after translucent terrain is drawn, so water, ice and glass drawn afterwards can't overdraw parts of a faded piece that aren't backed by an opaque body pixel.
