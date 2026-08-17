# Accessories Compatibility

This page covers the accessory-slot mods Armor Hider integrates with: Accessories, Curios and Trinkets. Artifacts is handled through the Accessories API and has no separately pinned build.

## Game and compat versions

### Accessories

| Game Version     | Fabric                                                                          | NeoForge |
| ---------------- | ------------------------------------------------------------------------------- | -------- |
| 1.20.x           | A7wwzJ0e/1.0.0-beta.48+1.20.1                                                    | n/a      |
| 1.21.0 / 1.21.1  | Xlt4eWBe/1.1.0-beta.53+1.21.1                                                    | n/a      |
| 1.21.2 / 1.21.3  | n/a                                                                             | n/a      |
| 1.21.4 - 1.21.8  | 1.21.4: wmLc2Y7f/1.2.19-beta+1.21.4<br />1.21.5-8: MP4v9WZU/1.3.8-beta+1.21.8    | n/a      |
| 1.21.9 - 1.21.10 | n/a                                                                             | n/a      |
| 1.21.11          | n/a                                                                             | n/a      |
| 26.1.0 - 26.1.2  | n/a                                                                             | n/a      |
| 26.2             | n/a                                                                             | n/a      |

### Curios

| Game Version     | Fabric | NeoForge                                                                    |
| ---------------- | ------ | --------------------------------------------------------------------------- |
| 1.20.x           | n/a    | n/a                                                                         |
| 1.21.0 / 1.21.1  | n/a    | yohfFbgD/9.5.1+1.21.1                                                        |
| 1.21.2 / 1.21.3  | n/a    | n/a                                                                         |
| 1.21.4 - 1.21.8  | n/a    | 1.21.4: jtt92CXj/10.0.1+1.21.4<br />1.21.5-8: UW476H0a/12.0.0+1.21.8         |
| 1.21.9 - 1.21.10 | n/a    | n/a                                                                         |
| 1.21.11          | n/a    | n/a                                                                         |
| 26.1.0 - 26.1.2  | n/a    | n/a                                                                         |
| 26.2             | n/a    | n/a                                                                         |

### Trinkets

| Game Version     | Fabric          | NeoForge |
| ---------------- | --------------- | -------- |
| 1.20.x           | AHxQGtuC/3.7.2  | n/a      |
| 1.21.0 / 1.21.1  | JagCscwi/3.10.0 | n/a      |
| 1.21.2 / 1.21.3  | n/a             | n/a      |
| 1.21.4 - 1.21.8  | n/a             | n/a      |
| 1.21.9 - 1.21.10 | n/a             | n/a      |
| 1.21.11          | n/a             | n/a      |
| 26.1.0 - 26.1.2  | n/a             | n/a      |
| 26.2             | n/a             | n/a      |

## Description

Accessories, Curios and Trinkets all add extra equipment slots for cosmetic and functional items (rings, necklaces, backpacks and so on). Armor Hider can hide items worn in those slots along with your armor.

Because these frameworks don't expose a per-render opacity the way armor does, accessories can only be fully hidden, not faded. Hiding is controlled per slot: when an accessory mod is loaded, each equipment row on the main screen gains an "affect accessories" toggle, and there's a master toggle in the Compatibilities section. The per-slot toggles are on by default, the master is off by default, so nothing hides until you turn it on. Accessory slots are mapped onto Armor Hider's slots (a hat maps to the helmet row, a necklace to the chest row, a belt to the legs row, boots to the boots row).

Artifacts is covered through the Accessories and Curios frameworks it renders on, so it has no separate handling of its own.

## Known Issues

An elytra worn through the Accessories glider slot is handled as a normal elytra, not as an accessory, so it follows your elytra opacity rather than the accessory toggles.

## Technical Details

The provider-agnostic decision lives in `AccessoryHidingCompat`, which resolves each framework's slot-type string and asks `AhRenderManagementApi.shouldHideAccessory(slotType, carrier)`. The slot type is read reflectively via a small cached resolver (`ReflectiveChain`), because these frameworks' types aren't on Armor Hider's compile classpath. The chain of accessor methods is resolved once per receiver class and cached, so the per-frame render path only pays a cached reflective call.

Each framework then has its own pseudo mixin that wraps the per-accessory render call and skips it when the decision says hide:

* **Curios** wraps `ICurioRenderer.render` (NeoForge). This also covers Artifacts on NeoForge, since Artifacts renders through Curios there.
* **Trinkets** wraps `TrinketRenderer.render` (Fabric).
* **Accessories** wraps `AccessoryRenderer.render`.

Each of these handles several rendering "eras" across Minecraft versions (direct-entity, render-state, slot-path and the newer submit API), selected by the version preprocessor, with descriptor-less injection targets so nothing needs remapping.
