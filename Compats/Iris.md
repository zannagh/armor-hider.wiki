# Iris Compatibility
## Game and compat versions

| Game Version     | Fabric                                                                        | NeoForge                                                                      |
| ---------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| 1.20.x           | s5eFLITc/1.7.6+1.20.1                                                          | n/a                                                                           |
| 1.21.0 / 1.21.1  | zsoi0dso/1.8.8+1.21.1-fabric                                                   | t3ruzodq/1.8.12+1.21.1-neoforge                                               |
| 1.21.2 / 1.21.3  | zsoi0dso/1.8.8+1.21.1-fabric                                                   | t3ruzodq/1.8.12+1.21.1-neoforge                                               |
| 1.21.4 - 1.21.8  | 1.21.4: Ca054sTe/1.8.8+1.21.4-fabric<br />1.21.5-8: Rhzf61g1/1.9.6+1.21.8      | 1.21.4: FNc0XYTL/1.8.8+1.21.4-neoforge<br />1.21.5-8: Rhzf61g1/1.9.6+1.21.8    |
| 1.21.9 - 1.21.10 | a98UkgML/1.9.7+1.21.10                                                         | a98UkgML/1.9.7+1.21.10                                                        |
| 1.21.11          | fDpuVzVr/1.10.7+1.21.11                                                        | fDpuVzVr/1.10.7+1.21.11                                                       |
| 26.1.0 - 26.1.2  | MwcLS51S/1.10.9+26.1                                                           | MwcLS51S/1.10.9+26.1                                                          |
| 26.2             | 3uIIps8q/1.11.1+26.2                                                           | 3uIIps8q/1.11.1+26.2                                                          |

## Description

Iris runs shaderpacks, and shaderpacks tend to break the alpha blending that Armor Hider relies on to fade armor. Under a pack, a partially transparent piece would normally land in the shader's translucent pass and read as fully see-through (you'd see the body straight through it), which isn't what you asked for.

This compat handles that in two ways. It assigns Armor Hider's custom render pipelines to Iris' translucent-entities program so translucent armor renders correctly, and, on the versions where that isn't enough, it switches to a screen-door dithering fallback: the piece stays fully opaque and a fine stipple pattern is baked into its alpha instead, which the shaderpack's own anti-aliasing then smooths back into a clean fade. You can pick and tune the dithering mode in the 'Other Settings' screen, see [[Advanced Settings]].

Full hiding always works regardless of shaders, since that just skips the render.

## Known Issues

On 26.2, the player model tends to go transparent when it's between the camera and bright light sources or other translucent bodies (like an ocean or a lake). Armor Hider does its best effort to fulfil what's needed for this issue, but this is a known problem on Iris for the time being - see [#3105](https://github.com/IrisShaders/Iris/issues/3105)

## Technical Details

`IrisCompat` assigns Armor Hider's custom pipelines to `IrisProgram.ENTITIES_TRANSLUCENT` via `IrisApi.assignPipeline`, and wires a "shaderpack active" check (`IrisApi.isShaderPackInUse`) into `ArmorHiderRenderTypes` so that while a pack is active, translucent armor uses a depth-writing pipeline rather than the no-depth-write clone (Iris only registers the custom pipeline for the main pass, so the clone would render broken in the shadow pass).

The dithering fallback lives in `ShaderDitheredArmorTextures`. Under a pack, instead of alpha blending, an interleaved-gradient-noise (blue-noise-like) pattern is baked into a copy of the armor texture's alpha channel and drawn on the ordinary opaque `armorCutoutNoCull` type; the cutout alpha test punches the holes and temporal anti-aliasing averages the stipple into a fade. The dithered textures are generated lazily per base texture, opacity bucket and animation phase, cached, and invalidated on resource reload. The temporal mode advances the phase each frame (driven from the level-render mixin) so successive frames present different patterns for the anti-aliasing to blend.

Iris is one of the two compat flags that require deferred initialization, and it is deliberately never reached through `Class.forName` early, because class-loading Iris at mixin time breaks NeoForge client startup. Detection is done by a class-load-free resource probe instead. See [[Technical Details]].

The dithering path is only active on the 26.2 version family (roughly `>= 26.2-1.pre` and `< 26.3-0.snapshot.2`); on other versions the pipeline assignment carries the compat.
