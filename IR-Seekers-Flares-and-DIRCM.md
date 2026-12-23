# Thermal Feed for Seekers, Flares & DIRCM

DynamicIR provides the **target-side thermal physics and DIRCM hardware catalog** that power [SPEAR Seeker's zero-dice IR/IIR missile seekers and active laser DIRCM](Seeker-IR-and-IIR-Seekers). Just as **DynamicRCS** computes a target's radar reflection while **SPEAR Radar / Seeker** run the radar and missile receiver math, **DynamicIR** owns every unit's live MWIR/LWIR heat output and installed DIRCM suite.

> **Looking for missile seeker physics, flare competition, and active laser jamming?** See the full missile-side guide: **[IR & IIR Seekers, Zero-Dice Flares & Active Laser DIRCM](Seeker-IR-and-IIR-Seekers)**.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, target infrared emissions are flat, single-number lookup values with no spectral split between hot exhaust plumes (MWIR) and warm airframes/ship hulls (LWIR), no nozzle cool-down lag when cutting afterburner, and no real catalog of installed directional infrared countermeasure (DIRCM) laser turrets. Some Workshop mods also used fake `chaff_dircm` decoy rounds with exaggerated spoof chances to simulate DIRCM.

## How It Works in the Real World

Infrared defense depends on **both sides of the equation**:
1. **Target Thermal Emission (owned by DynamicIR):** Every aircraft, helicopter, missile, and ship radiates different energy in **MWIR (3–5 µm)**—dominated by scorching exhaust plumes, turbine stacks, and active fires—versus **LWIR (8–12 µm)**—dominated by Mach skin heating, warm fuselages, and ship superstructures. Cutting afterburner lowers MWIR dramatically after a few seconds of nozzle cool-down, making decoys far more convincing.
2. **Installed DIRCM Laser Suites (cataloged by DynamicIR, fired by SPEAR Seeker):** Modern transports, maritime patrol aircraft, attack helicopters, and 5th-generation fighters carry closed-loop directional infrared countermeasure turrets (`AN/AAQ-24 LAIRCM`, `AN/AAQ-45 DAIRCM`, `CIRCM`, `101KS-O`) paired with missile-warning sensors that track and jam incoming IR missiles directly with modulated laser energy.

## The Math Behind It

DynamicIR exports every target's live dual-band output (`MWIR` and `LWIR`) anchored to a standard reference aircraft (**F-15C dry cruise at Mach `0.85`, 85% thrust, tail `180°`, `20,000 ft`: `MWIR = 0.771`, `LWIR = 0.447`**).

When an incoming IR/IIR missile evaluates a target and nearby flares in [SPEAR Seeker](Seeker-IR-and-IIR-Seekers), it computes apparent band-weighted power directly from DynamicIR's live heat values:

```math
P_{\text{target}} = \frac{w_{\text{MWIR}} \cdot I_{\text{MWIR}} + w_{\text{LWIR}} \cdot I_{\text{LWIR}}}{\max(r_T^2, r_{\min}^2)}
```

### Worked Example: Cutting Afterburner Before Popping Flares
Compare a conventional fighter defending against a Gen 3 all-aspect MWIR missile (`w_MWIR = 0.72`, `w_LWIR = 0.28`) at the same slant range:
- **Staying in full afterburner:** High `I_MWIR` plume power keeps `P_target` far above a single flare's effective power, so the seeker stays locked on the jet.
- **Throttling back to idle + waiting out nozzle cool-down:** DynamicIR's thermal inertia drops `I_MWIR` sharply over several seconds. Because `P_target` physically falls (with zero arcade dice modifiers), the flare's apparent power overtakes the target inside the seeker's field of view and pulls lock away.

### Installed DIRCM Equipment Catalog

Matching is exact and case-insensitive on the unit ID. Unlisted variants (such as `SH-60B`, `AH-1W`, or `E-2D`) report `No catalog entry` and rely on flares and maneuvering.

| DIRCM Suite | Cataloged Platforms | Coverage & Max Range `[Gameplay Estimate]` | Simultaneous Threats |
| --- | --- | --- | ---: |
| **`AN/AAQ-24 LAIRCM`** | `P-8A Poseidon`, `MV-22B Osprey`, `KC-130J` | `360°` az, `-75°` to `+75°` el, up to `6,500 m` | `2` |
| **`AN/AAQ-45 DAIRCM`** | `AH-1Z Viper`, `UH-1Y Venom`, `MH-60S` | `360°` az, `-70°` to `+60°` el, up to `5,500 m` | `2` |
| **`CIRCM`** | `AH-64E Apache` | `360°` az, `-75°` to `+65°` el, up to `5,500 m` | `2` |
| **`101KS-O`** | `Su-57 Felon` | `360°` az, `-75°` to `+75°` el, up to `7,000 m` | `2` |

*(Each platform carrying a modern DIRCM suite also automatically qualifies for passive MAWS launch warnings in [DynamicEW](EW-RWR-and-Missile-Warnings).)*

## What to Expect In-Game

- **Cut burner before popping flares:** Leaving afterburner lit wastes flares because your live MWIR exhaust plume physically outshines them.
- **Respect thermal inertia:** A hot nozzle glows for several seconds after you throttle back—start cooling early if you see a launch.
- **Two clean inspectors:**
  - Press **`Ctrl+Shift+F11`** (**Thermal Inspector**) to check your unit's live MWIR/LWIR signature, ship fires, IRST ranges, and installed **`EO/IR DIRCM (equipment)`** suite.
  - Press **`Ctrl+Shift+F7`** (**SPEAR Seeker Diagnostics**) to watch active in-flight IR/IIR missiles, flare centroid pulls, and live `[DIRCM]` jamming engagements.
- **No fake DIRCM chaff hacks:** Legacy Workshop `chaff_dircm` instant-spoof entries are neutralized; real DIRCM jamming runs strictly through installed hardware turrets with line-of-sight, elevation blind cones, and 2-threat saturation limits.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Thermal Inspector (`Ctrl+Shift+F11`) showing live MWIR/LWIR target signatures and the `EO/IR DIRCM (equipment)` readout for an equipped platform (e.g., `P-8A` `AN/AAQ-24 LAIRCM`, `AH-64E` `CIRCM`, or `Su-57` `101KS-O`).*
<!-- Future screenshot: ir-dircm-catalog-inspector.png -->

---

[← Back to DynamicIR Overview](DynamicIR) · [IR/IIR Seekers & Active DIRCM](Seeker-IR-and-IIR-Seekers) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_5_IR_SEEKERS_AND_SPLIT.md)
