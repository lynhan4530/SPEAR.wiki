# IR & IIR Seekers, Zero-Dice Flares & Active Laser DIRCM

Replaces vanilla *Sea Power*'s dice-roll flare checks, instant gimbal snapping, and `2.0 s` magic lock memory with **zero-dice physical infrared seeker competition** across **247** pre-classified air-to-air, anti-ship, and land-attack IR/IIR missiles—coupled directly with **DynamicIR's** live MWIR/LWIR target heat and **active closed-loop laser DIRCM** turrets.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s infrared seekers break down in several ways:
- **Dice rolls & permanent bans:** Vanilla rolls a random countermeasure chance, locks out reacquisition for `35 s`, bans the target for `300 s`, and wipes the missile's intended target when a flare leaves FOV.
- **Silent 100% flare immunity trap:** `42` Vanilla and Workshop IR missiles omit `AntiCountermeasuresBonus` in their `.ini` files, silently defaulting to `1.0` (`100%` flare immunity).
- **Instant gimbal & magic 2-second memory:** Seekers snap instantaneously across any angle and freeze a `2.0 s` magic echo after losing sight of the target.
- **Mis-tagged non-thermal weapons & fake DIRCM:** Workshop GPS/INS bombs, ASW torpedo boosters, Tomahawks, and even active-radar missiles (`RBS-15 Mk4`, `YJ-83A`) are sometimes tagged `IRHoming`, while `chaff_dircm` used a `SpoofChance=20` instant-spoof hack and active RF `Nulka` decoys falsely acted as IR flares.

## How It Works in the Real World

1. **Six Distinct Seeker Generations:** From uncooled Gen 1 rear-aspect seekers (`AIM-9B`, `R-3S`) that chase hot tailpipes, sun discs, and single MTV flares, up to Gen 4/5 dual-band Imaging IR seekers (`AIM-9X`, `IRIS-T`, `PL-10`, `NSM`, `LRASM`) that reject mismatched flare color ratios, sudden ignition spikes, and rapid flare deceleration.
2. **Zero-Dice Physical Flare & Ship Decoy Competition:** Every flare and shipboard IR decoy burns through a real ignition rise, sustain plateau, and decay curve while decelerating and sinking behind the target. Inside the seeker's instantaneous field of view (IFOV), the seeker pulls smoothly toward the **power-weighted centroid** (`[CENTROID]`) and only transitions to decoy capture (`[FLARE]` / `[IR DECOY]`) when effective decoy power physically dominates the target's live MWIR/LWIR emission from [DynamicIR](DynamicIR).
3. **Throttle-Back & Break Doctrine Works Physically:** Cutting afterburner lowers your live MWIR exhaust output with zero arcade bonuses—so flares naturally overtake your engine heat. Staying in full burner lets modern missiles stay locked right through flares.
4. **Active Closed-Loop Laser DIRCM:** Equipped aircraft (`P-8A` `LAIRCM`, `AH-1Z`/`UH-1Y`/`MH-60S` `DAIRCM`, `AH-64E` `CIRCM`, `Su-57` `101KS-O`) fire modulated jamming lasers at incoming IR missiles within turret elevation limits and clear line-of-sight, breaking lock after a deterministic jam dwell (`[DIRCM]`). Each platform can engage up to **2 simultaneous missiles**—a 3rd simultaneous missile saturates the turrets and gets through!
5. **Strict Realism Exclusions:** `Nulka` active RF decoys emit **zero** IR heat; `chaff_dircm` instant-spoof hacks are neutralized; and mis-tagged GPS/INS bombs, ASW rockets, ABM kill vehicles, MALD decoys, and mis-tagged ARH missiles are excluded from atmospheric flare/sun/fog spoofing.

## The Math Behind It

Parameters marked **`[Gameplay Estimate]`** are calibrated to open-source air-to-air and anti-ship IR seeker envelopes.

### 1. Seeker Generation Profiles `[Gameplay Estimate]`

| Generation | Examples | MWIR / LWIR Mix | Slew (°/s) | Gimbal Half (°) | Track IFOV (°) | Two-Color / Rise Reject | Sun Cone (°) |
| --- | --- | --- | ---: | ---: | ---: | --- | ---: |
| **Gen 1 Rear Uncooled** | `AIM-9B`, `R-3S`, `PL-2`, `SA-7` | `95% / 5%` | `12` | `25` | `2.5` | `0.00 / 0.00` | `20°` |
| **Gen 2 Rear Cooled** | `AIM-9D/E/G/H/J/P`, `R-13M`, `Magic 1` | `85% / 15%` | `20` | `40` | `2.0` | `0.10 / 0.08` | `14°` |
| **Gen 3 All-Aspect Cooled** | `AIM-9L/M`, `R-73`, `R-27T/ET`, `Stinger` | `72% / 28%` | `38` | `45` *(60 R-73)* | `1.5` | `0.55 / 0.45` | `7°` |
| **Gen 4/5 Dual-Band IIR** | `AIM-9X`, `IRIS-T`, `PL-10`, `MICA-IR`, `HQ-10` | `55% / 45%` | `65` | `90` | `0.75` | `0.88 / 0.85` | `0°` (immune) |
| **ASuW Thermal Contrast** | `Penguin Mk2/3`, `P-15MT`, `SS-N-14B` (anti-ship) | `45% / 55%` | `25` | `22` | `2.0` | `0.25 / 0.20` | `0°` |
| **ASuW / Land Imaging IIR** | `NSM`, `JSM`, `LRASM`, `AGM-65D/F/G`, `JASSM`, `SCALP` | `30% / 70%` | `45` | `45` | `1.0` | `0.90 / 0.88` | `0°` (immune) |

### 2. Zero-Dice Centroid Pull & Capture Ratio

Inside the seeker's track IFOV, effective decoy power $`P_{D,\text{eff}}`$ is penalized by spectral color mismatch ($`k_{\text{color}}`$), sudden ignition spike ($`k_{\text{rise}}`$), and drag/velocity separation ($`k_{\text{kin}}`$ when $`|\vec{v}_D - \vec{v}_T| \gt 40\text{ m/s}`$). The centroid pull weight is:

```math
w = \frac{\sum P_{D,\text{eff}}}{P_T + \sum P_{D,\text{eff}}}
```

- **`0.20 ≤ w < 0.70`:** Aimpoint shifts smoothly off the aircraft toward the flare centroid (`[CENTROID]`).
- **`w ≥ 0.70`:** Seeker captures the flare/decoy (`[FLARE]` / `[IR DECOY]`) and tracks it until burnout or gimbal exit—after which LOAL/INS missiles (`MICA-IR`, `NSM`, `LRASM`, `R-27ET`) enter **blind 3D INS coast** (up to `10 s` reacquire), while unguided LOBL missiles (`AIM-9`, `R-73`) coast ballistically (`~3.0 s` reacquire only if the target re-enters the slewed FOV).

### 3. Active Laser DIRCM Physics `[Gameplay Estimate]`
- **Dwell time to break lock:** `~0.6 s` (Gen 1/2), `~1.0 s` (Gen 3), `~1.6 s` (Gen 4/5 FPA).
- **Physical limits:** Max `2` simultaneous threats per aircraft (`3rd+` missile passes unjammed); blocked by overcast clouds, turret elevation blind cones (directly overhead/underneath), and minimum laser tracking range (`< 350 m`).
- **Legacy omnidirectional IRCM:** Effective only against Gen 1/2 spinning-reticle seekers inside `3,500 m`; zero effect on Gen 4/5 FPA seekers.

### Worked Example: Gen 1 vs. Gen 4/5 Against an MTV Flare
A fighter throttles out of afterburner and pops a hot MTV flare (`92%` MWIR / `8%` LWIR) while turning away:
- **Gen 1 `AIM-9B` (`TwoColorReject = 0.00`, `RiseTimeReject = 0.00`):** Sees full raw flare power (`k_color = 1.0`, `k_rise = 1.0`). The flare spikes above `w = 0.70` immediately → `[FLARE]` capture; its slow `12 °/s` gimbal cannot whip back onto the turning fighter.
- **Gen 4/5 `AIM-9X` (`TwoColorReject = 0.88`, `RiseTimeReject = 0.85`, `65 °/s` slew):** Recognizes both the unnaturally hot MWIR-heavy color ratio and the sharp ignition spike, attenuating `P_D,eff` below `w = 0.20` and staying locked on the jet.

## What to Expect In-Game

- **Respect weather with anti-ship IIR missiles:** Thick fog, heavy rain, and overcast decks degrade optical IIR range (`[WX EXT]`). Dual-mode `LRASM`, `RIM-116`, and `HQ-10` still cue onto radar-emitting targets via passive ESM even through fog—go EMCON to hide!
- **Saturate DIRCM platforms with 3+ missiles:** A `P-8A`, `AH-64E`, or `Su-57` can actively laser-jam two incoming IR missiles at once (`[DIRCM]`), so fire a 3-missile salvo or use RF weapons.
- **Clean inspector split:** Press **`Ctrl+Shift+F7`** (**SPEAR Seeker Diagnostics**) for all live IR/IIR missile telemetry, flare captures, DIRCM channel loads, and sun angles; use **`Ctrl+Shift+F11`** strictly for unit thermal signatures and IRST.

## In-Game Screenshots

> **[Screenshot Placeholder]** *`Ctrl+Shift+F7` (Seeker Diagnostics) showing Gen 1 (`AIM-9B`) vs. Gen 4/5 (`AIM-9X`) flare competition and active `[DIRCM]` jamming telemetry.*
<!-- Future screenshot: seeker-ir-flare-and-dircm-overlay.png -->

> **[Screenshot Placeholder]** *In-flight anti-ship IIR missile (`NSM` / `AGM-65F`) showing `[WX EXT]` weather degradation in heavy fog vs. clear lock.*
<!-- Future screenshot: seeker-iir-asuw-weather.png -->

---

[← Back to Seeker Overview](Seeker) · [DynamicIR Thermal Feed](IR-Seekers-Flares-and-DIRCM) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_5_IR_SEEKERS_AND_SPLIT.md)
