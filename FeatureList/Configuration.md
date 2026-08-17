# Configuration and Customization

You can access Armor Hider's configuration screen either through the ingame UI (per default, it provides a "Zannagh's Armor Hider" button within the options screen - you can change this to be embedded into the Skin Customization Screen instead, or hide the menu entry entirely so the screen is only reachable via the keybind, see [[Advanced Settings]]) or through a dedicated keybind (by default 'J' key).

## Overview

<p align="center">
<img float="left" height="200px" alt="Menu" src="https://github.com/user-attachments/assets/db492585-9c4d-4c86-bdd5-74246397ed00" />
<img float="right" height="200px" alt="In Game" src="https://github.com/user-attachments/assets/0171eacc-82a3-4397-b815-0c6f3d690d0f" />
</p>

As long as you are not in a game / world, Armor Hider's settings don't have a preview. Once you load into a world, it's accompanied by a live-preview of your player model using your settings.

## Adjustments

### Combat Detection

Armor Hider's Combat Detection feature, when enabled, will draw your armor fully opaque / visible when you enter combat for a few seconds and then fade back into your actual desired value. This is meant to provide more immersion and create a better balance in PvP environments.

<p align="center">
<img height="200px" alt="Combat Detection" src="https://github.com/user-attachments/assets/342c9bdd-9d28-4e63-aa80-cc10f1810402" />
</p>

You can toggle the setting on and off via the button marked above. Note that when Armor Hider is running server-side, Administrators can force the setting to be enabled for everyone to have a fair baseline for PvP combat. For more information, see [[Combat Detection]]

### Switch to Vanilla Armor in Combat

Via "Switch to Vanilla Armor in Combat" you can have Armor Hider switch your armor model to the vanilla armor you're using in case your armor's looks are otherwise overridden by a resource pack or EMF.

<p align="center">
<img height=200 alt="Vanilla in Combat" src="https://github.com/user-attachments/assets/5b6de969-6d6d-42c3-ba92-2a0ee40a0a3b" />
</p>

You can toggle the setting on and off via the button marked above. Note that this settings requires Combat Detection to be enabled to work.

### Respect Invisibility

Via enabling "Respect Invisibility", Armor Hider will not change armor rendering while you are having an invisibility effect applied to yourself. This prevents that you could otherwise wear armor while being invisible, which is gameplay-changing (being invisible should usually have you wear no armor for balancing reasons).

<p align="center">
<img height=200 alt="Invisibility" src="https://github.com/user-attachments/assets/af20e5c8-4156-412a-95b8-8a2295e35e1d" />
</p>

Note that this setting can be enforced by Administrators if Armor Hider is running server-side for balancing reasons.

### Individual Player Configuration

Via the "Individual Player Config" button you can open a screen that lets you define the visuals of other players in detail.

<p align="center">
<img height=200 alt="Social Configuration" src="https://github.com/user-attachments/assets/ec266757-fb14-4b24-8302-9fe774110327" />
</p>

For more information about this, see [[Social Configuration]]

### Presets

Armor Hider offers 5 presets which you can use for quick-switching (also see [keybinds](#preset-keybinds)). Clicking an empty preset slot saves your current settings into it and makes it active. When you set a preset to active and then adjust your settings, the preset will be updated immediately. Click the active preset to disable it.

On first launch the five presets come pre-seeded with uniform opacities of 0%, 20%, 40%, 60% and 80%, so preset 1 is fully hidden and preset 5 is mostly visible. You can overwrite any of them at any time.

### Opacity Adjustments and Slot Configuration

The main section of the settings offers configuration per slot. Helmet, Chestplate, Leggings, Boots, Elytra and Offhand opacities can be adjusted via sliders. All rows (aside of Elytra) offer buttons that let you choose which items should be handled by the mod (to exclude specific items if needed - i.e. draw them like in vanilla, see [Item Handling](#item-handling)) and enabling/disabling enchantment glint shimmer.

<p align="center">
<img height="200" alt="Adjustments" src="https://github.com/user-attachments/assets/25ae1112-1272-42a5-927f-2cf3ca527196" />
</p>

The helmet row additionally offers a toggle button to enable whether blocks worn as head items (like a skeleton skull) should be adjusted by Armor Hider too. The offhand row has an additional toggle to enable the shield to be rendered fully opaque when you're blocking.

If an accessory mod is found, the slot rows have an additional toggle that lets you choose whether accessories on the respective slot should be hidden as well or not.

#### Item Handling

On the equipment slots for helmet, chestplate, leggings, boots and offhand, you'll find a "Configure which items the mod should handle" button. When clicked, this takes you to a screen listing the items usually being equipable on the slot _and_ any other (potentially custom) item the mod has encountered on the slot.

<p align="center">
<img height=200 alt="Item Handling" src="https://github.com/user-attachments/assets/888c906c-886c-4085-b2e4-a97438106f24" />
</p>

For each of the items you can individually choose whether Armor Hider should hide it ('Handled') or ignore it - by default, items will be set to 'Handled'.

#### Shield Full Opacity on Blocking

Does what it says on the box: When enabled, your shield will render fully opaque if you're blocking, both in first and in third person views.

<p align="center">
<img height=200 alt="Shield Blocking" src="https://github.com/user-attachments/assets/5bc492c3-6df9-4187-87bf-94b38bfc0d3b" />
</p>

### Compatibilities

The compatibilities segment is populated if mods are found that can be handled by different means.

<p align="center">
<img height=200 alt="Compatibilities" src="https://github.com/user-attachments/assets/f615ef79-6403-4621-aca1-38830bf08ff9" />
</p>

Currently, these are accessory mods and entity model features. For detailed descriptions on what the settings do, check the [[EMF]] page and the [[Accessories]] page.

#### Accessories

<p align="center">
<img height=200 alt="Accessory Settings" src="https://github.com/user-attachments/assets/3cebd173-0d03-4cf5-87bf-d71f52bb4ecd" />
</p>

### Other Settings

See [[Advanced Settings]] for details on how to use the 'Other Settings'.

### Keybinds

Armor Hider's keybinds are found in 'Controls', where all other keybinds are specified as well.

By default, Armor Hider binds 'J' to open the settings screen (no matter which location you chose in [Other Settings](#other-settings)) and 'K' to toggle armor hider on and off while you're in a world. The 'K' toggle is a temporary, session-only switch - it flips Armor Hider off until you disconnect or restart, and it does not touch your saved "Disable Armor Hider features" setting. The preset keybind defaults to Left Alt.

<img width="611" height="978" alt="image" src="https://github.com/user-attachments/assets/f21525e3-b6f9-4375-a3c1-018f9c49a1f3" />

#### Preset Keybinds

The preset keybind works as a hold-modifier rather than a single press. Hold it down (Left Alt by default, or whatever you rebind it to) and, while it's held, press one of your hotbar keys 1 to 5 to quick-load the matching preset. Pressing the preset key on its own does nothing, and loading an empty slot does nothing either.
