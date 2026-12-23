# Extended IRST & FLIR Ranges

Lifts vanilla *Sea Power*'s hardcoded 15 nmi infrared sensor ceiling, automatically promotes mislabeled Workshop IRST/FLIR systems into true infrared sensors, and models the generational gap between Cold War single-band MWIR sights and modern dual-band MWIR/LWIR imaging arrays.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* sharply hobbles passive infrared air and maritime search:

- **Hardcoded 15 nmi base cap:** Every visual/IR sensor in vanilla is capped at a `15.0 nmi` base range (meaning even a `3.0×` multiplier caps at `45 nmi`, and `3.5×` caps at `52.5 nmi`). High-altitude dual-band IRSTs cannot reach their real-world tracking ranges against hot or supersonic targets.
- **Mislabeled Workshop sensors:** Many popular Workshop aircraft define famous IRST and EOTS systems (`OEPS-27`, `OEPS-35`, `EOTS`, `EODAS`, `EOIS`) as `Visual` sensors instead of `Infrared` sensors — silently disabling all infrared physics, aspect sensitivity, and stealth modeling for those aircraft.
- **No band differentiation:** Vanilla does not distinguish an early 1980s narrow-band MWIR tracker from a modern dual-band focal-plane array.

SPEAR unlocks passive, radar-silent IR search with authentic generational strengths and weaknesses.

## How It Works in the Real World

Infrared Search & Track (IRST) and Forward-Looking Infrared (FLIR) sensors passively detect heat without emitting a radar pulse — making them invisible to enemy radar warning receivers (RWR) and immune to radar jamming.

- **Early single-band MWIR (`OLS-27`, `TP-23/26`):** Built around older mid-wave detectors (`85–88%` MWIR sensitive). Great against hot afterburners at tail aspect, but weak against cold nose-on targets and easily cluttered by sunlit ocean waves.
- **Mid-generation balanced (`OLS-30`, `LANTIRN`, `TADS`):** Wider cooled detectors that pick up noticeably more LWIR skin heat and improve background clutter rejection.
- **Modern dual-band (`OLS-35`, `EOTS`, `EODAS`, `EORD-31`, `PIRATE`, `101KS-V`):** Imaging MWIR+LWIR focal-plane arrays with digital signal processing. They spot cold subsonic aircraft head-on at long range, punish Mach² skin heating mercilessly, and shrug off most sea-surface clutter — reaching **45–70+ nmi** in clear, high-altitude air.

## The Math Behind It

The base detection scale constant (`44.0 nmi`) and sensitivity ratings are calibrated **Gameplay Estimates** anchored to published open-source fighter IRST benchmarks.

### 1. Automatic Sensor Promotion & Cap Lift

Known Workshop IRST/FLIR systems authored as `Type=Visual` are automatically promoted to infrared sensors (**laser designators/rangefinders are excluded**). Their maximum sensor range cap is lifted smoothly from **`50 nmi`** to **`88 nmi`** based on sensor sensitivity:

```math
\text{Cap}_{\text{NM}} = \text{Lerp}\!\left(50, 88, \text{Clamp01}\!\left(\frac{\text{sens} - 0.50}{0.55}\right)\right)
```

Dedicated missile approach warning sensors (`AAR-54` / `MAWS`) keep an appropriate minimum cap floor of **`30 nmi`**.

### 2. Sensor Band Classes

| Band Class | Representative Systems | MWIR / LWIR Weight | Sensitivity (`sens`) | Background Rejection |
| --- | --- | --- | --- | --- |
| **`EarlyMwir`** | `TP-23/26` | `88% / 12%` | `0.52` | `0.15` |
| **`EarlyMwir`** | `OLS-27` | `85% / 15%` | `0.60` | `0.15` |
| **`MidGenBalanced`** | `OLS-30`, 2nd-Gen FLIR, `LANTIRN`, `TADS` | `68% / 32%` | `0.76` | `0.55` |
| **`ModernDualBand`** | `OLS-35` | `55% / 45%` | `0.98` | `0.85` |
| **`ModernDualBand`** | `EOTS`, `EODAS`, `PIRATE`, `OSF`, `101KS`, `ATFLIR`, `Sniper` | `55% / 45%` | `1.00` | `0.85` |
| **`ModernDualBand`** | `EORD-31` | `55% / 45%` | `1.05` | `0.85` |

### 3. IRST / FLIR Detection Range Formula

Detection range grows with the **square root** of the band-weighted target intensity (reflecting inverse-square radiometric falloff):

```math
\text{rangeNM} = 44.0 \cdot \text{sens} \cdot \sqrt{W_{\text{MWIR}} \cdot I_{\text{MWIR}} + W_{\text{LWIR}} \cdot I_{\text{LWIR}}} \cdot \text{atmoFactor} \cdot \text{envFactor}
```

- **Atmospheric factor (`atmoFactor`):** Smoothly scales from **`0.76`** at sea level to **`1.02`** at `9,000 m` (~`29,500 ft`) mean altitude and above, rewarding high-altitude air-to-air intercepts.
- **Clamped range:** `[0.35, 95.0] nmi` (and subject to line-of-sight / radar horizon geometry and the lifted sensor cap).
- **No double penalties:** SPEAR cleanly divides out vanilla's static range multiplier and static look-down penalty before applying the physical formula above, so sensors are never punished twice.

### Worked Example: `OLS-27` vs. `OLS-35` & `EOTS` on a Cold Front-Aspect Target

Suppose a fighter approaches head-on in dry cruise with relatively low engine glow and moderate skin heat:
- $`I_{\text{MWIR}} = 0.20`$
- $`I_{\text{LWIR}} = 0.45`$
- High-altitude clear air (`atmoFactor = 1.00`, `envFactor = 1.00`)

| Sensor | Band Mix | `sens` | Weighted Signal | $\sqrt{\text{Signal}}$ | Detection Range |
| --- | --- | --- | --- | --- | --- |
| **`OLS-27` (`EarlyMwir`)** | `85% / 15%` | `0.60` | `0.85(0.20) + 0.15(0.45) = 0.2375` | `0.4873` | **`12.87 nmi`** |
| **`OLS-35` (`ModernDualBand`)** | `55% / 45%` | `0.98` | `0.55(0.20) + 0.45(0.45) = 0.3125` | `0.5590` | **`24.10 nmi`** |
| **`EOTS` (`ModernDualBand`)** | `55% / 45%` | `1.00` | `0.55(0.20) + 0.45(0.45) = 0.3125` | `0.5590` | **`24.60 nmi`** |
| **`EORD-31` (`ModernDualBand`)** | `55% / 45%` | `1.05` | `0.55(0.20) + 0.45(0.45) = 0.3125` | `0.5590` | **`25.83 nmi`** |

Because modern dual-band sensors capture **three times as much LWIR skin energy** (`45%` vs. `15%`) and feature much stronger sensitivity, `EOTS` and `OLS-35` spot the exact same cold head-on fighter from nearly **twice as far away** as an `OLS-27`.

## What to Expect In-Game

- **Silent BVR ambushes are real:** Modern fighters flying radar-silent (EMCON) can spot non-stealth opponents passively from dozens of miles out using `EOTS`, `OLS-35`, `PIRATE`, or `EORD-31` — with zero RWR warning on the target.
- **Cold War IRSTs feel authentic:** A `Su-27` or `MiG-29` with `OLS-27` still excels at tail-chasing hot targets, but struggles head-on or while looking down over bright sunlit waves.
- **Check your Workshop planes:** Even if a Workshop aircraft author mistakenly tagged its IRST as `Visual`, SPEAR upgrades it seamlessly at load time.
- **Live sensor telemetry:** Select an aircraft or ship and press **`Ctrl+Shift+F11`** (or **`F10 → Dynamic IR`**) to view every mounted IR sensor, its assigned band class, sensitivity, and live range readouts.
- **Config toggle:** `[IR.Sensors] EnableIrstOverhaul = true` in `BepInEx/config/com.spear.seapower.cfg`.
- **Scope note:** Pure daylight visual sensors (optics/eyeball spotting) and laser designators are intentionally left untouched.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Thermal Inspector (`Ctrl+Shift+F11`) showing an F-35C or Su-35S mounted IRST promoted to `ModernDualBand` with lifted max range cap (>50 nmi), compared against a Cold War Su-27 `OLS-27` (`EarlyMwir`).*
<!-- Future screenshot: ir-extended-irst-inspector.png -->

> **[Screenshot Placeholder]** *Radar-off (EMCON) intercept demonstrating passive IRST detection beyond vanilla's old 15 nmi ceiling before turning on fire-control radar.*
<!-- Future screenshot: ir-emcon-passive-irst-track.png -->

---

[← Back to DynamicIR Overview](DynamicIR) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/Standalone/docs/kb/01_THERMAL_PHYSICS_AND_ARCHITECTURE.md)
