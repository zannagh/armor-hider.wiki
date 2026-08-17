# Entity Model Features / Entity Texture Features Compatibility

## Game and compat versions

### Entity Model Features (EMF)

| Game Version     | Fabric                                                                            | NeoForge                                                                            |
| ---------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1.20.x           | HLnLv1St/3.2.4-fabric-1.20.1                                                       | n/a                                                                                 |
| 1.21.0 / 1.21.1  | NLDNY8vg/3.2.4-fabric-1.21                                                         | PAYgk63v/3.2.4-neoforge-1.21                                                        |
| 1.21.2 / 1.21.3  | NLDNY8vg/3.2.4-fabric-1.21                                                         | PAYgk63v/3.2.4-neoforge-1.21                                                        |
| 1.21.4 - 1.21.8  | 1.21.4: egL7U2Fa/3.2.4-fabric-1.21.4<br />1.21.5-8: rPlvbW7d/3.2.4-fabric-1.21.6   | 1.21.4: mSdGwbUW/3.2.4-neoforge-1.21.4<br />1.21.5-8: hcT0GN6Q/3.2.4-neoforge-1.21.6 |
| 1.21.9 - 1.21.10 | q5SsVEBz/3.2.4-fabric-1.21.9                                                       | vMgQCRmK/3.2.4-neoforge-1.21.9                                                      |
| 1.21.11          | CWZPvNbk/3.2.4-fabric-1.21.11                                                      | VMJ8kjqR/3.2.4-neoforge-1.21.11                                                     |
| 26.1.0 - 26.1.2  | 3AWXQABp/3.2.4-fabric-26.1                                                         | hABUrVHX/3.2.4-neoforge-26.1                                                        |
| 26.2             | xQeW3qQB/3.2.6-fabric-26.2                                                         | QxbPFvdn/3.2.5-neoforge-26.2                                                        |

### Entity Texture Features (ETF)

| Game Version     | Fabric                                                                        | NeoForge                                                                        |
| ---------------- | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| 1.20.x           | v0btz5GE/7.1-fabric-1.20.1                                                     | n/a                                                                             |
| 1.21.0 / 1.21.1  | udcdeUXw/7.1-fabric-1.21                                                       | YEMROAHv/7.1-neoforge-1.21                                                      |
| 1.21.2 / 1.21.3  | udcdeUXw/7.1-fabric-1.21                                                       | YEMROAHv/7.1-neoforge-1.21                                                      |
| 1.21.4 - 1.21.8  | 1.21.4: sXFmuZiZ/7.1-fabric-1.21.4<br />1.21.5-8: LhiABkEc/7.1-fabric-1.21.6   | 1.21.4: prVeAFlr/7.1-neoforge-1.21.4<br />1.21.5-8: JiMUYWyZ/7.1-neoforge-1.21.6 |
| 1.21.9 - 1.21.10 | yW674mc9/7.1-fabric-1.21.9                                                     | N8Hz5j7v/7.1-neoforge-1.21.9                                                    |
| 1.21.11          | rAQimlSn/7.1-fabric-1.21.11                                                    | 4czwwryO/7.1-neoforge-1.21.11                                                   |
| 26.1.0 - 26.1.2  | pzW03Rc5/7.1-fabric-26.1                                                       | J8nN7dGg/7.1-neoforge-26.1                                                      |
| 26.2             | HLCBKYFD/7.1.1-fabric-26.2                                                     | NrV7O0NJ/7.1.1-neoforge-26.2                                                    |

## Description

Entity Model Features (EMF), together with Entity Texture Features (ETF) and packs like Fresh Animations, lets players use custom entity models and animations. That creates two problems for Armor Hider.

First, when a custom model is in use and body armor is hidden, the seam where a custom model's arms meet the torso can become visible in a way it wouldn't with the vanilla model. To handle that, this compat adds a "hidden model behaviour" setting (shown on the main screen only when EMF is installed) with three options:

* **Keep** leaves the custom model alone. This is the default.
* **Vanilla** falls back to the vanilla player model for that player, so there's no seam.
* **Vanilla seams** is a middle ground that composites the torso and arms from the vanilla model with the head and legs from the custom model, so you keep most of the custom look but lose the visible seam.

Second, Fresh Animations reads a player's equipment to pose their arms. If Armor Hider cleared the equipment (which it does in some paths to help other compats), the arms would separate from the body. So when EMF is present, Armor Hider leaves the equipment on the render state and relies on hiding at the layer level instead.

ETF is listed alongside EMF because they ship together and the dithering fallback (see [[Iris]]) respects ETF's texture overrides when it reads the base armor texture. There's no separate behaviour toggle for ETF.

## Known Issues

None

## Technical Details

The behaviour is registered through EMF's own `EMFAnimationApi.registerVanillaModelCondition(...)` in `EmfCompat`, so no mixin into EMF is strictly required for the vanilla-fallback decision. Per entity, `EmfCompat` resolves the `EmfHiddenModelMode` (only players whose chest region should hide get a non-Keep mode, and the in-combat "use default model" setting is honoured here too) and publishes it through a thread-local `EmfHiddenModeContext`.

The per-part work happens in the pseudo mixins on `EMFModelPart`. At the part's `render`, the mixin either redirects to the captured vanilla model root (for the Vanilla mode) or, for Vanilla Seams, composites torso and arms from the vanilla root with head and legs from the custom model. The vanilla root itself is shadowed from `EMFModelPartRoot` and exposed via `VanillaRootAccessor`.

`ENTITY_MODEL_FEATURES` is one of the two compat flags that require deferred initialization (the other is Iris), so it's wired up through `AhClientCompatManager` rather than at mixin load. See [[Technical Details]] for the compat framework.
