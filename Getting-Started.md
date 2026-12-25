# Getting Started with SPEAR

## Prerequisites

SPEAR is a code mod for *Sea Power: Naval Combat in the Missile Age* and requires:
- **BepInEx 5.4.x**
- **Harmony 2.2**
- **Keel**

## Installation

### Option A — Steam Workshop (Recommended)
1. Ensure **BepInEx**, **Harmony**, and **Keel** are installed and enabled.
2. Subscribe to **[SPEAR on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861854208)** and enable it in *Sea Power*'s in-game Mod Manager.
3. If you previously used any of the four legacy standalone mods (*SP_DynamicRCS*, *DynamicIR*, *CEC_mod*, *DynamicEW*), **unsubscribe or disable them**—all four are now **deprecated** and superseded by SPEAR.
4. **Restart *Sea Power* completely** after changing mod enablement or load order.

### Option B — Local / Manual Build
1. Close *Sea Power* completely.
2. Copy the built `dist/SPEAR` folder into `Sea Power_Data/StreamingAssets/SPEAR`.
3. Enable **SPEAR** in the in-game Mod Manager and restart the game.

## Mod Compatibility

### Legacy Standalone Mods (Deprecated — Automatic Migration)
- **Deprecated & superseded:** *SP_DynamicRCS*, *DynamicIR*, *CEC_mod*, and *DynamicEW* are now **deprecated** and no longer receive standalone updates—all active development and bug fixes happen in SPEAR.
- **Recommended upgrade:** Unsubscribe/disable all four legacy standalones. SPEAR automatically migrates your existing tuning settings from those standalone `.cfg` files on first launch.
- **Safety net:** If a legacy standalone is accidentally left enabled, SPEAR detects it at startup and cleanly yields that pillar to prevent double-patching.

### Workshop Unit & Weapon Packs
- SPEAR makes **zero `.ini` file edits**. New Workshop ships, aircraft, radars, jammers, and missiles are auto-classified at runtime.
- Modders can ship optional `cec_profiles.ini`, `ew_profiles.ini`, `radar_profiles.ini`, or `seeker_profiles.ini` override files (templates are included in the SPEAR mod folder). See **[For Modders](For-Modders)**.

### Dynamic Campaign Mod (DCM), Pacific 2027 & Ninesix's BDC Tweaks
- **Not yet fully supported:** Full cross-module SPEAR compatibility with DCM and DCM forks is still planned. An `SPEAR.EW` jammer coexistence guard (`[EW.Compatibility] YieldJammerControlToDcm = true`) is already in place to yield macro jammer positioning and ON/OFF holds on DCM-managed units, while deeper cross-pillar integration is upcoming.

### ExtendedGuidance
- **Not supported** for SPEAR's Radar, Seeker, CIC, and newer EW systems. Do not run *ExtendedGuidance* alongside SPEAR's full suite.

## Controls, Settings & Diagnostics

- **Config file:** `BepInEx/config/com.spear.seapower.cfg`
- **In-game SPEAR Hub:** Press **F10 → SPEAR** or **Ctrl+Shift+F8** to view active pillars, toggle modules for the next launch, or open diagnostic inspectors.

| Shortcut / Menu | Panel |
| --- | --- |
| **F10 → SPEAR** or **Ctrl+Shift+F8** | Main SPEAR Settings & Pillar Hub |
| **Ctrl+Shift+F6** | Radar Diagnostics |
| **Ctrl+Shift+F7** | Seeker Diagnostics (RF, Optical & IR/IIR) |
| **Ctrl+Shift+F9** | RCS Diagnostics |
| **Ctrl+Shift+F11** | Thermal / IRST Inspector |
| **Ctrl+Shift+F12** | EW Diagnostics |
| **Alt+E** (or bottom-right **EW** button) | Tactical Map EW Overlay |
| **Right-edge `EW · 3D · ELINT · ORBIT` rail** *(or Radio Routine → Electronic Warfare)* | Dockable EW console (`⚙` Gear hub), 3D Elevation Profile, Live ELINT, and aircraft Racetrack Orbits (`POP OUT` / `DOCK`) |

---

[← Back to Wiki Home](Home) · [Pillars Overview](Pillars-Overview)
