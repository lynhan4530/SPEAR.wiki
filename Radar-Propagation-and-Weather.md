# Propagation, Clutter, Weather & FCR Memory

Real-world radar performance depends on what sits behind the target, how rough the ocean is, what storms lie along the beam, and how modern the radar's signal processor is. SPEAR replaces vanilla *Sea Power*'s flat range multipliers with physics-based clutter, Doppler notching, multipath, precipitation attenuation, and fire-control track coasting across **1,254** pre-classified Vanilla and Workshop radars.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* strips away almost every environmental and signal-processing factor that shapes real Cold War and modern naval radar engagements:

- **Flat look-down penalty:** Look-down detection uses a single static multiplier from the radar's INI file, completely ignoring whether the background is calm ocean, rugged terrain, or clear blue sky — and ignoring radial closing speed.
- **Destroyed grazing geometry:** Range planning flattens sensor and target altitudes together before calculating detection, erasing the true look-down grazing angle.
- **Size-blind sea clutter (and invisible periscopes):** Surface sea clutter applies a flat `1 - 0.05 × SeaState` penalty only to vessels and surfaced submarines. A giant aircraft carrier suffers the exact same percentage loss as a tiny missile boat, while submerged submarines at periscope depth skip sea-state clutter altogether.
- **No-clutter fire control:** Active fire-control radars (FCRs) skip echo clutter calculations completely and have zero coast memory — they either cheat through harsh conditions or drop instantaneously on a brief fade.
- **Missing physics layers:** Vanilla models zero Doppler notching, zero sea-skimmer multipath fading, zero wave-crest shadowing, and zero band-specific rain, snow, or fog attenuation.

## How It Works in the Real World

### 1. Horizon & Sea State

SPEAR preserves the standard `4/3 R_earth` radar horizon for duct-free refraction and drives ocean roughness from the **World Meteorological Organization (WMO) Sea State scale** (Sea State 0 through 9). Significant wave height $`H_s`$ rises from `0.00 m` at Sea State 0 to `14.00 m` at Sea State 9, with surface RMS height roughness $`\sigma_h = 0.25 H_s`$ governing multipath scattering and wave blocking.

### 2. Clutter-Gated Doppler Notching

When an airborne radar (or a high-sited mast/hilltop radar) looks down across water or terrain, the ground reflects massive clutter energy back into the receiver. Moving Target Indicator (MTI) and Pulse-Doppler (PD) radars filter out stationary background echoes using Doppler frequency shift.

That filter creates a **Main-Lobe Clutter (MLC) notch** when a target flies nearly perpendicular (zero radial velocity) so its Doppler shift matches the ground behind it. Crucially, the notch is **strictly clutter-gated**: it only activates when looking down or grazing into sea or land clutter. If an enemy fighter looks *up* at you against clear sky, there is no ground clutter behind you — turning beam-on will never hide you.

### 3. Multipath Fading & Wave-Crest Shadowing

Over open water, radar waves bounce off the sea surface and interfere with the direct return from sea-skimming missiles and ultra-low aircraft. Using each radar's physical wavelength $\lambda$ (from VHF `1.5 m` down to Ka-band `0.0086 m`), true antenna height, and target height above sea level, SPEAR computes Rayleigh specular multipath fading.

Calm water acts like a mirror and produces deeper multipath fades; rough seas break up the reflection and shift the threat to physical **wave-crest shadowing** starting at **Sea State 3** and above. Neither ocean multipath nor wave shadowing ever applies over land — terrain gets stronger land clutter instead.

### 4. Band-Specific Rain, Snow & Fog Attenuation

Water droplets absorb and scatter short-wavelength radar energy far more strongly than long-wavelength energy. Long-wave search sets (`VHF`, `UHF`, `L-Band`, `S-Band`) punch through storms with minimal loss, while short-wave tracking and surface radars (`X`, `Ku`, `K`, `Ka`) suffer steep **two-way** attenuation along the portion of the beam flying **below the live cloud top** (default `~2,743 m` / `9,000 ft`).

Surface marine fog is modeled as a separate shallow boundary layer (`≤ 300 m` ASL) and attenuates `K` and `Ka` bands only. Meanwhile, **non-coherent pulse radars** also suffer raindrop volume backscatter clutter because they lack Doppler velocity filtering to reject falling precipitation.

### 5. Surface Ship & Periscope Sea Clutter

Real sea clutter competes directly against the target's radar cross-section (RCS). Large warships easily rise above whitecaps in moderate weather, small patrol craft fade into chop far sooner, and tiny submarine periscopes or snorkels vanish quickly against ordinary search radars in Sea State 4+.

Dedicated maritime periscope-search radars (`AN/APS-116`, `AN/APS-137`, `Sea Spray`, `Searchwater`) use specialized high-resolution processing to pull tiny masts out of rough seas far better than general-purpose surface search sets.

### 6. Fire-Control Radar (FCR) Coast Memory

Because FCRs now face real clutter, notching, multipath, wave shadowing, and weather, a brief wave crest or notch crossing should not instantly snap a missile lock. Active FCRs now coast through **transient** dropouts using class-scaled rate-aided memory timers before breaking lock. **Hard** failures (horizon, terrain blocking, out of range, radar off/damaged, or blind cones) still break lock immediately, and slaved CW illuminators (`AN/SPG-62`) stay synchronized with their parent tracker.

## The Math Behind It

### Signal-Processing Class Table

Each radar is assigned one of four signal-processing generations *(calibrated tuning figures are marked **Gameplay Estimate**)*:

| Signal Class | Sea Look-Down (`SS0 → SS6`) | Land Look-Down | Notch Half-Width | Notch Floor (`Sea / Land`) | Multipath Resilience | Surface Clutter Rej. | FCR Coast Timer |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Non-Coherent Pulse** | `0.62 → 0.34` | `0.24` | None | `0.34 / 0.24` | `0.15` | `0.25` | `1.5 s` |
| **MTI** | `0.80 → 0.56` | `0.48` | `40 kt` | `0.42 / 0.30` | `0.35` | `0.45` | `1.5 s` |
| **Early Pulse-Doppler** | `0.90 → 0.76` | `0.72` | `60 kt` | `0.26 / 0.18` | `0.55` | `0.55` | `2.5 s` |
| **Modern Digital PD** | `0.96 → 0.88` | `0.86` | `32 kt` | `0.34 / 0.24` | `0.72` | `0.72` | `3.5 s` |
| **AESA** *(Digital PD tier)* | `0.98 → 0.90` | `0.88` | `28 kt` | `0.38 / 0.28` | `0.80` | `0.80` | `3.5 s` |

*(All values above are **Gameplay Estimates** anchored to qualitative Skolnik radar performance tiers. FCR coast timers are clamped to `0.5–6.0 s`.)*

### Clutter-Gated Doppler Notch

Define normalized radial speed $`u = |V_r| / W_{\text{notch}}`$, where $`V_r`$ is target radial closing velocity and $`W_{\text{notch}}`$ is the radar's notch half-width from the table above. The raised-cosine notch depth is:

- **$u \le 0.35$:** Full notch (`1.0` — drops range all the way to the clutter-appropriate notch floor).
- **$`0.35 \lt u \lt 1.35`$:** Smooth raised-cosine taper from `1.0` down to `0.0`.
- **$u \ge 1.35$:** Outside the notch (`0.0` — zero velocity penalty).

### Exact S / (N + C + J) Power-Sum Combining

Rather than crudely multiplying clutter and jamming losses together, SPEAR sums interference noise powers using the fourth-power radar equation:

```math
R_{\text{ncj}} = \left( R_{\text{clut}}^{-4} + R_{\text{jam}}^{-4} - R_{\text{ref}}^{-4} \right)^{-1/4}
```

Here $`R_{\text{ref}} = \max(R_0, R_{\text{jam}})`$. This ensures that `SPEAR.EW`'s active **Burn-Through** radar posture boost (`+15%` unjammed range) is faithfully preserved instead of getting clipped back to baseline $`R_0`$.

### Exact ITU-R P.838-3 Two-Way Rain Attenuation

Specific one-way rain attenuation (dB/km) follows the ITU-R P.838-3 power law $`\gamma_R = k R^\alpha`$, where $R$ is rain rate in `mm/hr` inferred from live cloud cover (**Overcast** = `16`, **Broken** = `8`, **Scattered / Clear** = `2.5 mm/hr`; snow scales $`\gamma_R`$ by `0.30×`):

| RF Band | $k$ | $\alpha$ | $`\gamma_R`$ at `16 mm/hr` (dB/km) |
| --- | --- | --- | --- |
| **VHF / UHF / L** | `0` | — | `0.000` |
| **S-Band** | `0.0004` | `1.000` | `0.0064` |
| **C-Band** | `0.0022` | `1.150` | `0.0534` |
| **X-Band** | `0.0101` | `1.276` | `0.3474` |
| **Ku-Band** | `0.0367` | `1.154` | `0.9000` |
| **K-Band** | `0.0950` | `1.080` | `1.8965` |
| **Ka-Band** | `0.2420` | `0.990` | `3.7652` |

Because two-way loss grows with distance inside the rain column, SPEAR solves the exact implicit range equation using **3 Halley iterations of the Lambert-W function**:

```math
R_{\text{eff}}\, e^{a R_{\text{eff}}} = R_{\text{base}}, \qquad a = \frac{\ln 10}{20} \cdot \gamma_{\text{eff}}
```

where $`\gamma_{\text{eff}}`$ weights precipitation below the live cloud top and marine fog below `300 m` ASL.

### Surface & Periscope Sea Clutter

For vessels, surfaced submarines, and raised periscopes, SPEAR computes size contrast, band sensitivity, grazing angle, and radar rejection (**Gameplay Estimate**):

```math
\text{smallTargetWeight} = \text{clamp}_{0..1}\!\left(\frac{3.6 - \log_{10}(\text{RCS})}{3.8}\right)
```

- **Band backscatter factor:** scales from `VHF 0.45` through `S 0.85`, `X 1.12`, up to `Ka 1.38`.
- **Periscope multiplier:** clutter loss is scaled by **`×1.35`** on ordinary radars, or **`×0.68`** on maritime periscope-optimized radars.
- **Wave-crest masking:** kicks in whenever significant wave height exceeds `45%` of exposed mast height (`H_s / mast > 0.45`), strongly favoring taller hulls and dedicated maritime radars.

### Worked Example A — X-Band vs. S-Band in Overcast Heavy Rain (`16 mm/hr`)

Compare two shipboard radars with a `50 km` clear-weather detection range tracking a low-altitude target fully below the cloud deck in `16 mm/hr` rain:

1. **S-Band search radar (`AN/SPY-1` / `AN/SPS-48` class):**
   - $`\gamma_R = 0.0004 \times 16^{1.0} = \mathbf{0.0064\text{ dB/km}}`$
   - $a = (\ln 10 / 20) \times 0.0064 = 0.00074\text{ km}^{-1}$
   - Solving $`R_{\text{eff}} e^{0.00074 R_{\text{eff}}} = 50`$ gives **$`R_{\text{eff}} = 48.25\text{ km}`$** (**96.5%** of clear-air range — barely touched!).
2. **X-Band fire-control / surface radar (`AN/SPG-62` / fighter radar class):**
   - $`\gamma_R = 0.0101 \times 16^{1.276} = \mathbf{0.3474\text{ dB/km}}`$ — **~54× stronger** attenuation per kilometer than S-band!
   - $a = (\ln 10 / 20) \times 0.3474 = 0.03999\text{ km}^{-1}$
   - Solving $`R_{\text{eff}} e^{0.03999 R_{\text{eff}}} = 50`$ gives **$`R_{\text{eff}} = 21.32\text{ km}`$** (**42.6%** of clear-air range — heavy storm cuts range more than in half!).

### Worked Example B — Knox Frigate vs. Maritime Patrol Aircraft vs. Periscope at Sea State 4

At **Sea State 4** ($`H_s = 1.85\text{ m}`$, $\text{seaNorm} = 4/8 = 0.50$), a raised periscope (`RCS ≈ 1.0 m²`, exposed mast `1.5 m`) gives `smallTargetWeight = (3.6 - 0) / 3.8 = 0.947` and `H_s / mast = 1.233`:

| Radar Platform | Band & Class | Grazing | Clutter Loss | Range Factor | Wave Mask | Final Range Multiplier |
| --- | --- | --- | --- | --- | --- | --- |
| **Knox-style ship search** *(non-optimized)* | X-Band, Non-Coherent Pulse (`rej = 0.25`) | `1°` | `0.259` (`×1.35` periscope) | `0.741` | `0.725` | **`0.537` (~54% range)** |
| **P-3 / S-3 MPA radar** *(periscope-optimized)* | X-Band, Digital PD (`rej = 0.72`) | `5°` | `0.082` (`×0.68` periscope) | `0.918` | `0.822` | **`0.755` (~76% range)** |

Even though the aircraft looks down slightly steeper, its digital clutter rejection and periscope processing retain **~40% more effective detection range** than the older shipboard search set.

## What to Expect In-Game

### Before vs. After

| Situation | Vanilla *Sea Power* | With SPEAR Radar |
| --- | --- | --- |
| Low strike package over hills | Same flat look-down penalty as over calm sea | Harsh land clutter exposes older Pulse/MTI sets |
| Turning 90° beam-on to an airborne fighter | Does nothing | Hides inside the Doppler notch **when looking down into clutter**; does nothing in clear-sky look-up |
| Heavy overcast rainstorm | Negligible difference between S-band and X-band | S-band punches through; X/Ku/K/Ka lose significant range below the cloud top |
| Submarine periscope in Sea State 4+ | Skips sea-state clutter entirely | Vanishes into chop against general search radars; hunted best by MPA radars |
| Brief wave crest / notch crossing on FCR | Skips clutter or snaps off instantly | Smooth coast memory (`1.5–3.5 s`) before breaking lock |

### Tactical Tips

- **Mask ingress over land and rough seas:** Hills and Sea State 4+ chop punish non-coherent and MTI search radars severely.
- **Only notch with clutter behind you:** Beam an `E-3` or high `F-15` looking *down*; dive toward the horizon before cranking against a ship looking *up* at clear sky.
- **Use storms to blind high-band trackers:** Heavy overcast storms degrade X/Ku-band engagement radars and missile seekers far more than S-band searchers.
- **Bring the right ASW radar:** Send `P-3`, `S-3`, or `SH-60` maritime radars to hunt periscopes in rough seas instead of relying on ship surface search sets.

### UI, Hotkeys & Config Toggles

- **Diagnostics Overlay (`Ctrl+Shift+F6`):** Shows live sea state, precipitation, cloud top, running event counters, multipliers (`Clut`, `MP`, `Rain`, `Wave`), radial speed `Vr`, and live tags: **`[LOOK-DOWN]`**, **`[NOTCH]`**, **`[MULTIPATH]`**, **`[WAVE]`**, **`[CLUTTER]`**, **`[RAIN]`**, **`[FOG]`**.
- **In-Game Menu (`F10 → SPEAR → Radar`):** Toggle every layer live without restarting.
- **Config File (`BepInEx/config/com.spear.seapower.cfg`, `[Radar.Propagation]`):**
  - `EnableLookdownAndDoppler` *(default `true`)*
  - `EnableMultipathAndWaveShadow` *(default `true`)*
  - `EnableSurfaceSeaClutter` *(default `true`)*
  - `EnableWeatherAttenuation` *(default `true`)*
  - `EnableFireControlTracking` *(default `true`)*

### Scope Limits & Edge Cases

- Standard `4/3 R_earth` horizon is preserved (no invented evaporation ducting without real atmospheric humidity/temperature data).
- Tail-chase side-lobe clutter (SLC), hovering-helicopter blade-flash floors, and rough-sea notch widening are intentionally omitted for clarity and verified data discipline.
- Land units receive rain attenuation and Pulse rain clutter only — never ocean multipath, sea clutter, wave shadowing, or Doppler notching.
- Launch transients and chaff bypass propagation penalties cleanly.

## In-Game Screenshots

> **[Screenshot Placeholder]** *SPEAR Radar Diagnostics (`Ctrl+Shift+F6`) during a low-altitude strike over rough seas, showing live `[LOOK-DOWN]` and `[NOTCH]` tags, radial speed `Vr`, and sea-state wave height.*
<!-- Future screenshot: radar-propagation-lookdown-notch.png -->

> **[Screenshot Placeholder]** *Side-by-side overcast storm comparison showing an S-band search radar retaining nearly full range while an X-band tracker compresses sharply below the cloud deck with `[RAIN]` active.*
<!-- Future screenshot: radar-propagation-rain-bands.png -->

## Further Details

### Modder Overrides

Drop a `radar_profiles.ini` (or `radar/*.ini`) file into any mod folder with `[Radar:<SectionName>]` entries to customize a radar's signal class, band, look-down scales, notch width, or FCR coast timer. Controlled by `[Radar.External]` (`EnableExternalProfiles`, `AllowExternalOverrides`).

### WMO Sea State Reference Table

| Sea State | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Significant Wave Height $`H_s`$ (m)** | `0.00` | `0.10` | `0.30` | `0.85` | `1.85` | `3.25` | `5.00` | `7.50` | `11.50` | `14.00` |
| **RMS Roughness $`\sigma_h`$ (m)** | `0.00` | `0.025` | `0.075` | `0.21` | `0.46` | `0.81` | `1.25` | `1.88` | `2.88` | `3.50` |
| **Wave Period $`T_p`$ (s)** | `2.0` | `3.0` | `3.8` | `4.8` | `6.2` | `7.8` | `9.2` | `11.0` | `13.0` | `14.5` |

---

[← Back to Radar Overview](Radar) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_1_RADAR_PROPAGATION.md)
