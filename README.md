<h1>Raft Menu Cheatz — tabs, config and setup</h1>

[![Download Raft Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Nodes, decay and threat markers — the bookkeeping a wipe actually eats.**

A menu for Raft aimed at the survival loop rather than at duels: resource nodes, base status, crafting costs and threat markers, each as its own tab with its own range.

## Tab overview

| Tab | What it covers | Options |
|---|---|---|
| 🎯 Aim | FOV, smoothing, hitbox priority, visibility | 8 |
| 👁️ Vision | Boxes, skeletons, distance, loot markers | 8 |
| 🛠️ Base & craft | menu with resource, base and threat layers specifics | 8 |
| 🎛️ Menu & profiles | Profiles, hotkeys, logs, panic key | 8 |

<details>
<summary><b>🎯 Aim</b> — 8 options</summary>

- Smoothing curve expressed in milliseconds of travel time
- Aim key remap with a live conflict check against game binds
- Close-range deadzone so adjacent targets do not pull the crosshair
- Sensitivity multiplier independent of the in-game value
- Aimbot tab with an adjustable FOV radius in pixels
- Prediction for fast lateral movement, per weapon class
- Recoil compensation layered on top of aim, tunable separately
- Ignore downed or already-engaged targets toggle

</details>

<details>
<summary><b>👁️ Vision</b> — 8 options</summary>

- Streamproof rendering so the overlay stays out of captures
- Per-element toggles — every marker is its own switch
- Glow outline as an alternative to boxes
- Minimal mode — two colours, boxes only, one hotkey
- Item rarity colours you define yourself
- Snaplines drawn from screen centre
- Skeleton rendering with joint points
- Skeleton distance scaling for long-range readability

</details>

<details>
<summary><b>🛠️ Base & craft</b> — 8 options</summary>

- Resource node tiers by type
- Storage capacity warnings
- Per-base profile slots
- Material requirement list per recipe
- Upkeep and decay timer
- Structure placement grid
- Building cost estimate before placing
- Craft queue and timer readout

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Multi-profile slots for different playstyles
- Profiles storing the whole menu layout, not one tab
- Panic key that resets every tab to default
- Hotkey editor with conflict detection
- Menu FPS counter with a toggle
- Log rotation so long sessions stay readable
- Menu opened with one key, no injection dialog
- Applied-module log so you can see what was on at the time

</details>

## How it works

Survival games are lost to bookkeeping. A wipe disappears into farming, smelting, sorting and repairing, and none of that is the interesting part. The menu automates the reading — what is nearby, what is full, what is about to decay — and leaves the decisions to you.

The menu is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is injected into Raft and no game file is replaced — which is why removal is a directory delete.

## Setup

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Raft and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

**After the first launch:** open the config, set the tabs you actually use, save a profile. Every session after that restores the same layout instead of asking again.

## Files on disk

```text
raft-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 8 GB | 16 GB |
      | GPU | Any DirectX 11 capable | Any dedicated GPU |

## Fixes

| Problem | Fix |
|---|---|
| Menu does not open | Run as Administrator; add to exclusions |
| Overlay invisible | Start the menu first, then the game |
| Aim overshoots | Raise smoothing, lower FOV, add deadzone |
| Frames drop | Lower vision range, turn off skeletons |
| Nothing after a patch | Check for a refreshed build |

## Keywords

raft menu cheatz, raft menu cheats, raft cheat menu, raft mod menu, raft menu, raft cheats, raft hacks, raft cheat panel, raft cheat download, raft menu download 2026, raft cheats 2026, raft esp, raft esp download, raft wallhack, raft wallhack download, raft aimbot

raft aimbot download, raft radar, raft radar download, raft resource esp, raft resource esp download, raft node esp, raft node esp download, raft base helper, raft base helper download, raft raid helper, raft raid helper download, raft no recoil, raft no recoil download, raft mod menu download, raft cheat panel download, raft external menu

raft external menu download, raft craft helper, raft craft helper download, raft durability, raft durability download, raft cheat features, raft menu tabs, raft cheat overlay, raft external overlay, raft cheat config, raft cheat profile, raft menu settings, raft cheat guide, raft cheat setup, raft cheat tutorial, raft cheat not working

raft cheat update, raft cheat reddit, raft cheat github, raft cheat working, raft menu cheatz download, raft best cheats, raft cheat pc, raft cheat windows 10, raft cheat windows 11, raft cheat system requirements

[![Download Raft Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)
