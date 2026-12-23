# Missile Plumes & Chaff

DynamicRCS dynamically enlarges a missile's radar signature while its rocket motor, ramjet, or hypersonic propulsion is actively burning — making boosting weapons easier to spot from the side or rear while preserving slim nose-on stealth. It also keeps volumetric chaff intact so physical chaff modeling can live cleanly inside SPEAR's Seeker pillar.

> **Honest Scope Note — Chaff Lives in `SPEAR.Seeker`:** DynamicRCS intentionally leaves vanilla volumetric chaff radar returns untouched (aspect-independent maximum reflection). Full **physical expanding chaff** — including wind drift, bloom/decay curves, Doppler velocity notching, resolution-cell centroid pull, and active RF decoys like `Nulka` — is implemented in **[Seeker — Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)**.

## Why This Exists (What Vanilla *Sea Power* Does)

- **Burning rocket motors add zero RCS:** In vanilla *Sea Power*, a missile uses the same static min/max RCS from launch through terminal dive, even while trailing a blazing, ionized exhaust plume across the sky.
- **No propulsion or aspect distinction:** A stealth subsonic turbojet cruise missile coasting on cold air looks no different during flight phase changes than a blazing solid-rocket interceptor or hypersonic booster.
- **Volumetric chaff stays spherical:** Chaff clouds and noisemakers already return a volumetric maximum reflection regardless of viewing angle — DynamicRCS purposefully leaves that behavior alone instead of thinning a spherical foil cloud as if it were an airplane fuselage.

## How It Works in the Real World

Hot rocket, ramjet, and hypersonic exhausts are not just bright in infrared — they are **electrically ionized plasma plumes** containing free electrons and soot/metal particles that reflect radio waves, often adding **`+3 to +6 dBsm`** during peak boost:

- **Nose-on (head-on):** The missile's own metal airframe blocks nearly the entire exhaust column; only a tiny `~8%` spillover fringe wraps past the edges.
- **Broadside:** A side-on radar illuminates the full glowing plume tail behind the airframe (`100%` exposure).
- **Tail-on:** Looking directly up the rear axis peeks straight into the hot nozzle and plasma core (`115%` exposure).
- **Subsonic turbojet cruise missiles:** These missiles only light a solid-rocket booster for the first **`5–6 seconds`** off the rail or out of a VLS tube. Once the booster drops away and the small turbojet takes over, the ionized plume vanishes and RCS returns to the cold airframe baseline.

## The Math Behind It

All plume multipliers and phase durations below are calibrated **Gameplay Estimates**.

### 1. Propulsion Class Table

| Propulsion Class | Boost Multiplier | Sustainer Multiplier | Max Boost Duration |
| --- | ---: | ---: | ---: |
| `StealthTurbojetCruise` | `1.8×` | `1.0×` | `5 s` |
| `TurbojetCruise` | `2.2×` | `1.0×` | `6 s` |
| `SolidRocket` | `2.8×` | `1.7×` | Full burn |
| `DualPulseOrRamjet` | `3.0–3.2×` | `1.8–1.9×` | Full burn |
| `BallisticOrHypersonic` | `3.4–3.5×` | `2.1–2.2×` | Full burn |
| `GlideUnpowered` | `1.0×` | `1.0×` | `0 s` |

### 2. Aspect Exposure & Final Missile RCS

Using the radar direction projected onto the missile's forward axis (`fwdDot = Dot(dir, forward)`):

```math
\text{exposure} = \begin{cases} \text{Lerp}(0.08, 1.00, 1 - \text{fwdDot}^2) & \text{if } \text{fwdDot} \le 0\ (\text{front hemisphere}) \\ \text{Lerp}(1.00, 1.15, \text{fwdDot}^2) & \text{if } \text{fwdDot} > 0\ (\text{rear hemisphere}) \end{cases}
```

```math
\text{effectiveMult} = 1 + (\text{rawPhaseMult} - 1) \times \text{exposure} \times \text{strengthScale}
```

```math
\sigma_{\text{final}} = \sigma_{\text{base, aspect}} \times \text{bandFactor} + \sigma_{\text{base, aspect}} \times (\text{effectiveMult} - 1)
```

Notice that low-frequency airframe scaling (`bandFactor`) applies **only** to the cold missile body — the additive ionized plume return scales strictly from the base geometric aspect.

### Worked Example: Ramjet Missile During Peak Boost

Take a ramjet missile with a boost multiplier of **`3.2×`** and default `MissilePlumeStrengthMultiplier = 1.0`:

| Viewing Aspect | Exposure | `effectiveMult` | Detection Range Factor |
| --- | ---: | ---: | ---: |
| Nose-on (`fwdDot = -1`) | `0.08` | `1 + (3.2 - 1) × 0.08 = 1.176×` | `1.176^0.25` = **`1.04×`** |
| Broadside (`fwdDot = 0`) | `1.00` | `1 + (3.2 - 1) × 1.00 = 3.200×` | `3.200^0.25` = **`1.34×`** |
| Tail-on (`fwdDot = +1`) | `1.15` | `1 + (3.2 - 1) × 1.15 = 3.530×` | `3.530^0.25` = **`1.37×`** |

An incoming sea-skimming ramjet flying straight at your radar gains only a tiny **`+4%`** detection range from its plume — whereas flank pickets or AWACS viewing the same shot side-on spot it **`34%` farther out** while the motor burns.

## What to Expect In-Game

- **Flanking pickets spot launches earlier:** Escorts and airborne early warning aircraft positioned off-axis detect boosting SAMs, ramjets, and ballistic launches noticeably sooner than a ship staring straight down the missile's nose.
- **Cruise missiles go quiet after boost:** Once a subsonic cruise missile sheds its `5–6 s` launch booster, its plume multiplier drops back to `1.0×`, making mid-course detection strictly about the small shaped airframe.
- **Unpowered gliders stay cold:** Glide weapons (`1.0× / 1.0×`) gain zero plume penalty throughout flight.
- **Chaff synergy:** For how defending ships and jets physically bloom chaff clouds, notch missiles, and fire `Nulka` decoys against these live missile and target signatures, see **[Seeker — Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)**.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`, section `[RCS.Missiles]`):
  - `EnableMissilePlumeRcs`
  - `MissilePlumeStrengthMultiplier` (default `1.0`)

## In-Game Screenshots

> **[Screenshot Placeholder]** *A boosting ramjet or solid-rocket missile viewed from a broadside angle with the RCS Diagnostics overlay (`Ctrl+Shift+F9`) showing its propulsion class, active boost plume multiplier (`3.2×`), and nose-vs-beam comparison.*
<!-- Future screenshot: rcs-missile-plume-ramjet-boost.png -->

---

[← Back to DynamicRCS Overview](DynamicRCS) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/Standalone/docs/kb/01_VISION_AND_PHYSICS_DOCTRINE.md)
