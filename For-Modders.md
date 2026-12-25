# For Modders — Custom `.ini` Profile Guides

SPEAR works out of the box with Workshop unit, weapon, and sensor packs — **with zero `.ini` overrides and zero coding required**. New ships, aircraft, radars, jammers, and missiles are automatically classified at runtime.

If you want exact control over how SPEAR models your mod's custom hardware, drop an optional plain-text profile file into your mod folder. Players who do **not** run SPEAR simply ignore these files, and your mod has **zero DLL dependency** on SPEAR.

## Supported Profile Files

| Pillar | Single File | Split Folder *(optional)* | What You Can Define | Guide |
| --- | --- | --- | --- | --- |
| **CEC** | `cec_profiles.ini` | `cec/*.ini` | Platforms, radars, missiles, datalink tiers, standards, SARH illuminator families, and `CopyFrom` inheritance | [CEC Profiles (`cec_profiles.ini`)](Modders-CEC-Profiles) |
| **DynamicEW** | `ew_profiles.ini` | `ew/*.ini` | ECM jammers, multi-face conformal arrays, Compass Call C2 attack, ESM receiver tiers, and airframe power buses | [EW Profiles (`ew_profiles.ini`)](Modders-EW-Profiles) |
| **Radar** | `radar_profiles.ini` | `radar/*.ini` | Antenna type, signal class, frequency band, array topology, cant angle, elevation limits, sweep period, and clutter/coast tuning | [Radar Profiles (`radar_profiles.ini`)](Modders-Radar-Profiles) |
| **Seeker** | `seeker_profiles.ini` | `seeker/*.ini` | RF seekers, IR/IIR seekers, expanding chaff, active RF repeaters (e.g., Nulka), and IR flares/decoys | [Seeker Profiles (`seeker_profiles.ini`)](Modders-Seeker-Profiles) |

> **DynamicRCS, DynamicIR, and CIC:** These three modules do not require or load external profile `.ini` files. They derive signatures and command-center behavior dynamically from your unit's geometry, engines, weapons, sensors, and CEC/EW/Radar/Seeker profiles.

Starter templates for all four supported files are bundled directly inside the SPEAR mod folder and available on GitHub:
- [`cec_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/cec_profiles.template.ini)
- [`ew_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/ew_profiles.template.ini)
- [`radar_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/radar_profiles.template.ini)
- [`seeker_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/seeker_profiles.template.ini)

## Quick Start (3 Steps)

1. Copy the template you need into your mod's root folder (right next to `_info.ini`) and remove `.template` from the filename — for example, `<YourModRoot>/cec_profiles.ini`.
2. Uncomment or add the sections matching your unit, sensor, or ammunition IDs.
3. Launch *Sea Power* with your mod and SPEAR enabled, open the matching diagnostics panel below, and check the loaded counts and warnings.

> **Local Testing Tip:** `Sea Power_Data/StreamingAssets/user/` sits at the top of *Sea Power*'s Mod Manager stack, so you can drop test files there (for example, `user/radar_profiles.ini`) without creating a separate mod folder.

## Where Files Go & Load Priority

- **Checked mods only:** SPEAR scans only **enabled (checked)** directories in *Sea Power*'s Mod Manager.
- **Priority order:** Higher-priority mods (closer to the **top** of the Mod Manager list) load **after** lower-priority mods, so the higher-priority mod wins when two mods define the same custom ID.
- **Within a single mod:** `<name>_profiles.ini` loads first, followed by `<folder>/*.ini` in case-insensitive alphabetical order (later files override earlier files).
- **Template safety:** EW, Radar, and Seeker automatically skip any file ending in `.template.ini`. For CEC, rename your file to `cec_profiles.ini` and keep template copies outside `<ModRoot>/cec/`.
- **Keep original filenames intact:** Do not copy and rename vanilla `.ini` files just to tag them — only list the exact IDs you want to add or tune.

## Built-In Protection & Config Keys

All settings live in `BepInEx/config/com.spear.seapower.cfg`.

| Pillar | Config Section | Enable Key *(default)* | Built-In Override Key *(default)* | Notes |
| --- | --- | --- | --- | --- |
| **CEC** | `[CEC.ExternalProfiles]` | `EnableExternalProfiles = true` | `AllowExternalOverrides = false` | Built-in verified ships, radars, and missiles are protected unless enabled. |
| **DynamicEW** | `[EW]` | `EnableExternalEwProfiles = true` | `AllowExternalEwOverrides = false` | Built-in ECM and ESM entries are protected unless enabled; custom `[Airframe:<id>]` entries always apply. |
| **Radar** | `[Radar.External]` | `EnableExternalProfiles = true` | `AllowExternalOverrides = true` | External radar profiles can override built-in entries by default. |
| **Seeker** | `[Seeker.ExternalProfiles]` | `EnableExternalProfiles = true` | `AllowExternalOverrides = false` | Built-in RF/IR seeker and countermeasure entries are protected unless enabled. |

> **Best Practice for Shared Workshop Mods:** Design your profile files around **your mod's own new IDs** rather than overwriting verified vanilla entries. Players who want an alternate-history rebalance can still toggle the override key on their side.

## Formatting & Syntax Rules

- **Encoding:** Save files as **UTF-8** (with or without BOM).
- **Numbers & booleans:** Always use a decimal point (`.`), never a comma, for decimal numbers.
- **Case-insensitivity:** Section types, entity IDs, field names, and enum values ignore letter case.
- **Comments:**
  - **All four files:** `;` and `#` start comments.
  - **CEC and Radar only:** `//` also starts a comment (CEC preserves single `/` inside names like `AN/SPY-6(V)1` and supports `"double quotes"` around values containing comment characters).
  - **EW and Seeker:** Do **not** use `//` comments — stick to `;` or `#`.
- **Safe parsing:** Unknown keys, out-of-range values, or typos are warned about (or clamped) without aborting the rest of your file.

## In-Game Verification & Live Hot-Reload

Edit your `.ini` file on disk and click the reload button in the matching diagnostics panel to test changes immediately without restarting *Sea Power*:

| Pillar | Open Panel | Reload Button | What to Check |
| --- | --- | --- | --- |
| **CEC** | **`Alt+F10`** / **`Ctrl+F10`** *(or `F10 → SPEAR → Diagnostics`)* | **Reload External Profiles** | Loaded counts, `External: <Mod>` source tags on your unit/radar/missile, and **External Load Warnings** |
| **DynamicEW** | **`Ctrl+Shift+F12`** *(or `F10 → SPEAR → Diagnostics`)* | **Reload External Profiles** | Loaded mod/file/ECM/ESM/airframe counts, clamped/blocked counts, and warning lines |
| **Radar** | **`Ctrl+Shift+F6`** *(or `F10 → SPEAR → Diagnostics`)* | **Reload Profiles** | `Files`, `Applied`, and `Warnings` summary, plus the selected unit's live radar traits |
| **Seeker** | **`Ctrl+Shift+F7`** *(or `F10 → SPEAR → Diagnostics`)* | **Reload Profiles** | Loaded RF, IR, CM, and IRD counts, clamped/blocked counts, and warning lines |

Full startup summaries and detailed line-numbered warnings are also written to `BepInEx/LogOutput.log`.

## Technical Reference

- [SPEAR Repository & Internal Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/README.md)

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Pillars Overview](Pillars-Overview)
