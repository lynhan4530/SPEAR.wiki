# DynamicRCS — Radar Signatures

DynamicRCS replaces *Sea Power*'s static spawn-time radar numbers with live, physics-driven Radar Cross Section (RCS) signatures across aircraft, stealth weapon bays, external loadouts, burning missile plumes, and warships.

Every factor feeds directly into *Sea Power*'s radar detection math using the classic **fourth-root radar range equation** — so a `16×` jump in radar cross-section doubles a radar's detection range:

```math
\frac{R_{\text{new}}}{R_{\text{old}}} = \left(\frac{\sigma_{\text{new}}}{\sigma_{\text{old}}}\right)^{0.25}
```

SPEAR enforces a safe numerical floor of `1e-6 m²` and separates low-frequency radar scaling (`bandFactor`) so it applies **only** to shaped clean airframes and intact stealth hulls — never artificially inflating external stores, open weapon bays, ionized missile plumes, or battle damage.

## Features

- **External stores & loadouts** — Mounted missiles, bombs, drop tanks, pods, and even empty pylons raise radar return until released or jettisoned. → [External Stores & Loadouts](RCS-External-Stores-and-Loadouts)
- **3D aspect & banking** — Splits nose-on from rear-aspect exhaust returns and models wing planform specular glint during steep turns and climbs. → [3D Aspect & Banking](RCS-3D-Aspect-and-Banking)
- **Internal weapon bay bloom** — Opening a stealth fighter's or bomber's weapon bay creates a sharp, temporary radar spike while doors are open. → [Internal Weapon Bay Bloom](RCS-Internal-Weapon-Bay-Bloom)
- **Missile plumes & chaff** — Actively burning rocket and ramjet plumes boost missile RCS by aspect; explains how volumetric chaff hands off to SPEAR's physical chaff model. → [Missile Plumes & Chaff](RCS-Missile-Plumes-and-Chaff)
- **Stealth warships & damage** — Models horizontal bow-vs-beam hull shaping, broadside specular flash, and stealth degradation from battle damage, fires, and sinking. → [Stealth Warships & Damage](RCS-Stealth-Warships-and-Damage)

## Quick Controls

- **Diagnostics overlay:** Press **`Ctrl+Shift+F9`** to inspect live RCS breakdowns on the selected unit.
- **Settings menu:** Press **`F10 → Dynamic RCS`**, or open **`F10 → SPEAR`** (**`Ctrl+Shift+F8`**) and click **Diagnostics** beside RCS.
- **Config file:** `BepInEx/config/com.spear.seapower.cfg` (master toggle: `[RCS] Enabled = true`).

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/README.md)
