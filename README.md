# DS-Core

The hub mod for the **DS- mod family** for [Data Center](https://store.steampowered.com/app/4170200/Data_Center/) â€” one in-game menu that shows the keybinds of every DS- mod you actually have loaded.

## Features

- Press **F11** in game to open a draggable menu listing every loaded DS- mod, its keybinds, and where its config file lives.
- Keybinds are read **live** from each mod's own config at the moment the menu opens â€” if you rebound a key, the menu shows what it really is. Disabled features render dim with a "(disabled)" note.
- Sections appear only for mods that are actually loaded this session (DS-Calculator, DS-QSFP, DS-Hotbar, DS-AdminMode).
- References no game classes at all, so it keeps working even when a game update breaks other mods.

## Install

1. Install [MelonLoader](https://github.com/LavaGang/MelonLoader) into Data Center.
2. Download `DSCore_v*.dll` from [Releases](../../releases) and drop it into the game's `Mods` folder.
3. If an older `DSCore.dll` is present, delete it first.

## Config

`UserData\MelonPreferences.cfg`, section `[DSCore]`:

| Setting | Default | Notes |
|---|---|---|
| `MenuKey` | `F11` | Any `UnityEngine.InputSystem.Key` name |

## Notes

- The overlay doesn't pause the game or free the mouse cursor â€” to drag or scroll it, open something that shows a cursor (the Esc pause menu works; the menu stays visible over it).

---

*Part of the DS- mod family by Tyler Sander:*
[DS-Core](https://github.com/TylerSander/DS-Core) Â· [DS-Calculator](https://github.com/TylerSander/DS-Calculator) Â· [DS-QSFP](https://github.com/TylerSander/DS-QSFP) Â· [DS-Hotbar](https://github.com/TylerSander/DS-Hotbar) Â· [DS-AdminMode](https://github.com/TylerSander/DS-AdminMode)
