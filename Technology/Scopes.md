# Render Scopes

Scopes are how Armor Hider keeps track of *what* it's currently modifying and *where* in the render it is. There are two separate scope concepts, and they solve two different problems. All scope state is thread-local.

## Global render scope: which render phase

`GlobalRenderScope` has two values, `LEVEL_RENDER` and `ENTITY_RENDER`, and it answers "which part of the game's render loop are we in right now". Level render is the 3D world pass; entity render is the per-entity pass inside it. You can query these through `AhRenderManagementApi.isInLevelRender()` and `isInEntityRender()`.

The reason this matters is that Armor Hider hides equipment by making a player's item lookup return nothing during rendering. If that hiding leaked into non-render code, it would break things: a durability HUD would read the wrong item, elytra takeoff checks would misfire, shield blocking logic would get confused. So the equipment hiding is gated on the level-render phase. Outside of it (HUD, GUI, game logic) the real items are always visible. This is the "is the game in a level or entity render pass" concept the [[Essential Mod]] compatibility relies on.

The phase boundaries are set from mixins around `GameRenderer.renderLevel` (level scope) and the per-entity render dispatch (entity scope). Entering the entity phase, and leaving it, also clears any leftover per-concern scopes, which is a safety net for renders that get cancelled at their start and never reach their exit.

## Render scope: which concern

`RenderScope` is a different axis. Its values are `NONE`, `ARMOR_PIECE`, `ELYTRA`, `CAPE`, `OFFHAND`, `HEAD` and `ALL`. Each one is a rendering "concern" that Armor Hider tracks independently, and each has its own active modification context at a time.

The point of splitting them out is to keep the interception pipeline composable and decoupled. Because armor, cape, elytra, offhand and head each own a separate context:

- hiding the chest doesn't have to coordinate with the cape mixin, so the cape survives a hidden chest
- a transparent worn skull doesn't drag the helmet slot along with it
- the elytra follows its own opacity, separate from the chestplate

`RenderScope.of(slot, item)` maps an equipment slot plus item to the most specific scope (a chest slot holding an elytra maps to `ELYTRA`, head maps to `HEAD`, offhand to `OFFHAND`, and everything else to `ARMOR_PIECE`). `ALL` is the registry catch-all used by renderers that want to be consulted for any concern (the GeckoLib renderer registers there), and `NONE` is the sentinel.

## The scope context

When a scope is active it holds a `RenderScopeContext`: the scope, the carrier (the player being drawn), the resolved `SlotModification` (the per-slot decision about opacity, hiding and glint) and the bound `AhRenderModificationApi` that applies it.

One useful property is that the bound modification API is "pass-through safe". Every method on it short-circuits to the original value when the modification is empty, so downstream mixins can call it unconditionally without having to check whether anything is actually being modified. When no scope is active, an empty context is returned rather than null.

## Lifecycle and leak protection

Active scopes live in a thread-local map. A mixin enters a scope when it starts handling a piece and exits it when the piece is done. The tricky case is a render that's cancelled at its start (a full hide) and therefore never reaches its exit point. To keep a stale hide-scope from bleeding alpha 0 onto later submissions, the entity-boundary transitions bulk-clear any scopes still open, and the number of such clears is tracked as a diagnostic that the smoke tests watch. The armor-piece scope is legitimately entered more than once per piece, which the single-entry map handles cleanly.

For the bigger picture of how scopes fit into the interception flow, see [[Render Pipeline]]. For the developer-facing side, see [[Api Overview]].
