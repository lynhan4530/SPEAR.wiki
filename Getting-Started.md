# Getting Started with SPEAR

## Prerequisites

SPEAR is a code mod for *Sea Power: Naval Combat in the Missile Age* and requires:
- **BepInEx 5.4.x**
- **Harmony 2.2**
- **Keel**

## Installation

### Option A — Steam Workshop (Recommended)
1. Ensure **BepInEx**, **Harmony**, and **Keel** are installed and enabled.
2. Subscribe to **SPEAR** on the Steam Workshop and enable it in *Sea Power*'s in-game Mod Manager.
3. If you previously used any of the four standalone mods (*SP_DynamicRCS*, *DynamicIR*, *CEC_mod*, *DynamicEW*), **disable them** so SPEAR runs all seven modules together.
4. **Restart *Sea Power* completely** after changing mod enablement or load order.

### Option B — Local / Manual Build
1. Close *Sea Power* completely.
2. Copy the built `dist/SPEAR` folder into `Sea Power_Data/StreamingAssets/SPEAR`.
3. Enable **SPEAR** in the in-game Mod Manager and restart the game.

## Mod Compatibility

### Standalone Mods (Automatic Migration & Yielding)
- **Recommended:** Disable standalone *SP_DynamicRCS*, *DynamicIR*, *CEC_mod*, and *DynamicEW*. SPEAR automatically migrates your existing tuning settings from those standalone `.cfg` files on first launch.
- **Mixed mode:** If you leave any standalone mod enabled, SPEAR detects it at startup and cleanly yields that pillar to the standalone version to avoid conflicts.

### Workshop Unit & Weapon Packs
- SPEAR makes **zero `.ini` file edits**. New Workshop ships, aircraft, radars, jammers, and missiles are auto-classified at runtime.
- Modders can ship optional `cec_profiles.ini`, `ew_profiles.ini`, `radar_profiles.ini`, or `seeker_profiles.ini` override files (templates are included in the SPEAR mod folder).

### Dynamic Campaign Mod (DCM), Pacific 2027 & Ninesix's BDC Tweaks
- **Compatible out of the box.** SPEAR automatically detects active DCM battle sessions (`[EW.Compatibility] YieldJammerControlToDcm = true`) and yields macro jammer positioning, `"Jammer"` station waypoints, and ON/OFF strike holds to DCM on DCM-managed units—preventing friendly-cone or strike-hold conflicts while keeping SPEAR's directional EW physics, Surge, C2 Attack, and passive ESM/ELINT active.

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
| **Radio Routine → Electronic Warfare** | Per-unit EW controls, Auto-EW Crew, 3D Profile & Live ELINT |

---

[← Back to Wiki Home](Home) · [Pillars Overview](Pillars-Overview)
