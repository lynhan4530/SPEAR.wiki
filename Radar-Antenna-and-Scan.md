# Planar Array Scan Loss, Scan Cadence & Cone of Silence

Real radars are constrained by their physical antenna hardware: flat phased-array panels lose gain as beams steer off-boresight, rotating dishes take real seconds to spin around and confirm a track, and antennas cannot look straight up through their own masthead — or straight down underneath an AWACS belly. SPEAR models all three antenna behaviors across nine distinct real-world array topologies.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, antenna geometry barely exists:

- **Flat detection across the entire arc:** A fighter's nose-mounted fixed AESA/PESA panel detects targets just as far at the edge of its gimbal/steering arc as straight dead-ahead — zero off-boresight scan loss.
- **Instant directed sweeps:** Directed search modes update instantaneously (`0 s` effective sweep interval) instead of respecting physical beam-scheduling or dish scan times.
- **Unfair 2-sweep confirmation on phased arrays:** Modern PESA and AESA radars are forced to wait two slow sweeps to confirm a new track, even though real phased arrays electronically whip a verification beam back onto a fresh echo within milliseconds.
- **Slow-sweep flicker & stale EMCON paint:** Vanilla's hard-coded `4 s` maximum track age causes legitimate slow-rotating radars (like 10-second AWACS rotodomes) to flicker tracks out between rotations, while flipping a radar OFF leaves stale sweep paint behind.
- **Missing blind cones:** Every ship radar sees straight overhead at `90°` elevation, and rotodome AWACS aircraft (`E-2C`, `E-3`) see ships and aircraft directly beneath their own belly.

## How It Works in the Real World

### 1. Planar Phased-Array Off-Boresight Scan Loss

A mechanically rotating dish physically turns to face every target straight on, so it suffers **zero** electronic off-boresight loss in azimuth. A fixed flat-panel array (`PESA` or `AESA`), however, steers its beam electronically across a stationary flat face.

As the beam steers angle $\theta$ away from the panel's perpendicular normal (boresight), the effective aperture foreshortens by $\cos\theta$. For real planar arrays, one-way element and projection gain rolls off as $(\cos\theta)^{1.3}$, so two-way radar detection range scales as $(\cos\theta)^{0.65}$ — equally affecting thermal noise range, self-screening jamming (SSJ), and stand-off jamming (SOJ). As the aperture shrinks, the beam also widens horizontally, reducing angular accuracy at high scan angles.

### 2. Electronic Back-Scan vs. Mechanical M-of-N Confirmation

Traditional rotating dishes must physically spin all the way back around before verifying a fresh blip — authentic **two-sweep (`2h`) M-of-N confirmation**. Electronically steered **PESA** and **AESA** radars can instantly flick a confirmation dwell back onto a suspected contact right after detection, allowing realistic **single-sweep (`1h`) confirmation**.

SPEAR also scales physical track-hold memory to match each radar's true rotation period so slow rotodomes never flicker out between sweeps, and immediately clears previous-sweep paint whenever a radar enters EMCON silence.

### 3. Overhead & AWACS Underbelly Cones of Silence

Every antenna pattern has a finite vertical steering ceiling. Surface 2D search radars radiate a tall horizon fan beam with a steep overhead blind zone directly above the mast. Gimbaled fire-control dishes and canted phased-array panels shrink that keyhole dramatically, while airborne early warning (AWACS) radars keep beams flattened along the horizon — producing **symmetric cones of silence** both **above** and **directly underneath** the aircraft (`±30°`).

## The Math Behind It

### Off-Boresight Scan Loss & Beam Broadening

For effective off-boresight angle $`\theta_{\text{eff}}`$ (combining azimuth offset from panel normal and elevation offset from panel cant):

```math
\text{ScanLossMult} = \bigl(\max(\cos\theta_{\text{eff}}, 0.05)\bigr)^{0.65}, \qquad \text{BW}_{\text{eff}} = \frac{\text{BW}_0}{\max(\cos\theta_{\text{eff}}, 0.25)}
```

(One-way gain $`\propto (\cos\theta)^{1.3}`$ → radar range $`\propto (\cos\theta)^{0.65}`$, a standard phased-array relation.)

| Off-Boresight Angle $`\theta_{\text{eff}}`$ | $`\cos\theta_{\text{eff}}`$ | Detection Range Factor | Effective Beamwidth Multiplier |
| --- | --- | --- | --- |
| **`0°`** *(boresight)* | `1.000` | **`1.00`** (`100%`) | `1.00×` |
| **`30°`** | `0.866` | **`0.91`** (`91%`) | `1.15×` |
| **`45°`** *(4-face seam)* | `0.707` | **`0.80`** (`80%`) | `1.41×` |
| **`60°`** *(3-face seam)* | `0.500` | **`0.64`** (`64%`) | `2.00×` |
| **`70°`** | `0.342` | **`0.50`** (`50%`) | `2.92×` |
| **`75°`** *(fixed-face limit)* | `0.259` | **`0.42`** (`42%`) | `3.86×` |

**Evaluation Order:** Scan loss is applied **after** `SPEAR.EW` jamming and **before** ITU-R P.838-3 rain attenuation, so off-boresight loss correctly degrades both burn-through and noise-limited ranges before atmospheric absorption is integrated along the final path.

### The 9 Real-World Array Topologies

| Array Topology | Real-World Examples | Coverage & Blind-Zone Rule |
| --- | --- | --- |
| **Mechanically Rotating / None** | `AN/SPS-49`, `AN/SPS-55`, `AN/APG-63`, `Top Steer` | `0%` electronic azimuth scan loss (elevation limits still apply). |
| **Single Fixed Face** | `F-22 (AN/APG-77)`, `F-35 (AN/APG-81)`, `F/A-18E`, `MiG-31` | Hard blind past **`> 75°`** off-normal *(bypassed on aircraft static planning-range estimates)*. |
| **Repositionable Face (Swashplate)** | `Typhoon (Captor-E)`, `Gripen E`, `Su-35 (Irbis-E)` | Mechanical **`-35°`** cant swashplate rotates panel toward target; hard blind past **`> 105°`**. |
| **Four-Face Fixed** | `AN/SPY-1` (`±45°/±135°`), `Type 052D/055`, `AN/SPS-32/33` (`0°/90°`) | Four flat panels; **`~20%`** range dip (`0.80×`) at `45°` inter-face seams. |
| **Six-Face Fixed** | `CEAFAR` 6-face (`ANZAC` upgrades) | Six panels every `60°`; tightest overlap with **`~9%`** seam dip (`0.91×` at `30°`). |
| **Three-Face Fixed** | `Type 26 / Hunter` (`CEAFAR` 3-face), `FREMM-IT` (`Kronos` 3-face) | Three panels every `120°`; deeper **`~36%`** seam dip (`0.64×` at `60°`). |
| **Side-Looking Dual Beam** | `Saab Erieye ER`, `GlobalEye`, `KJ-200` | Dorsal side arrays peak broadside; **hard blind `±15°`** nose/tail keyhole. |
| **Side-Looking + End-Fire (MESA)** | `E-7 Wedgetail`, `KJ-500` | Broadside side arrays plus nose/tail end-fire coverage at **`0.68 × (cos el)^0.65`** within **`±35°`** of bow/stern. |
| **Rotating Phased Array** | `SAMPSON`, `S1850M`, `SMART-L`, `E-3 (AN/APY-1/2)` | Spins `360°` mechanically; **elevation scan loss only** (`0%` azimuth loss). |

### Physical Sweep Periods & Confirmation *(Gameplay Estimate)*

Sweep intervals are clamped to **`[0.5 s, 30 s]`** and scale with native crew OODA difficulty when active:

| Radar Category | Sweep Period | Confirmation Mode |
| --- | --- | --- |
| **Fixed AESA** | **`1.5 s`** | `1-sweep` electronic (`1h`) |
| **Fixed PESA** | **`2.0 s`** | `1-sweep` electronic (`1h`) |
| **Mechanical Directed Search — MPA** | **`2.0 s`** | `2-sweep` (`2h`) |
| **Mechanical Directed Search — Fighter** | **`3.5 s`** | `2-sweep` (`2h`) |
| **Mechanical Rotating Search** | Radar INI rate *(default **`4.0 s`**)* | `2-sweep` (`2h`; `1h` if rotating PESA/AESA) |

### Elevation Roll-Off & Hard Zenith / Underbelly Cones *(Gameplay Estimate)*

| Radar Architecture | Roll-Off Starts | Hard Blind Limit | Notes |
| --- | --- | --- | --- |
| **Mechanical 2D Search** (`AN/SPS-49`, `AN/SPS-55`) | **`40°`** | **`55°`** | Wide overhead blind cone above the mast. |
| **Mechanical 3D Search** (`AN/SPS-48`, `Top Steer`) | **`55°`** | **`70°`** | Smaller overhead keyhole from stacked elevation beams. |
| **Rotating Phased Array** (`SAMPSON`, `SMART-L`) | **`65°`** | **`78°`** | Electronic elevation steering climbs higher than mechanical 3D. |
| **Fixed Phased Array** (`AN/SPY-1`, `Type 346A`) | **`72°`** | **`80°`** *(**`83°`** BMD)* | Upward-canted panels leave only a narrow dead-overhead keyhole. |
| **Independent FCR** (`AN/SPG-51`, `AN/SPG-62`, CIWS) | **`78°`** | **`85°`** | Gimbaled dishes pitch nearly straight up. |
| **AWACS** *(non-MPA airborne early warning)* | **`±20°`** | **`±30°`** | **Symmetric** blind cone **above and below** the aircraft. |

### Worked Example A — Off-Boresight Fighter AESA Loss at `45°` & `60°`

Consider a fixed nose-mounted AESA fighter (`100 nmi` straight-ahead detection range, `2.0°` boresight beamwidth) tracking an enemy fighter cranking off its nose:

- **Straight dead-ahead (`0°`):** `Range = 100 × 1.00 = 100 nmi`, `BW = 2.0°`.
- **Cranking at `45°`:** `ScanLossMult = (cos 45°)^0.65 = 0.798` → **`~80 nmi`** (`-20%` range), `BW = 2.0° / 0.707 = 2.83°`.
- **Cranking at `60°`:** `ScanLossMult = (cos 60°)^0.65 = 0.637` → **`~64 nmi`** (`-36%` range), `BW = 2.0° / 0.500 = 4.00°` (twice as wide!).
- **Past `75°`:** **Hard blind (`[BLIND]`)** — target drops off the fixed nose array completely.

### Worked Example B — `E-3` Sentry Underbelly Blind Disc at `30,000 ft`

An `E-3` cruising at `30,000 ft` (`9,144 m`) has a symmetric `±30°` blind cone beneath its fuselage. Because `-30°` depression from the horizon equals `60°` out from straight-down nadir:

```math
R_{\text{blind}} = 9{,}144\text{ m} \times \tan(60^\circ) = 15{,}838\text{ m} \approx \mathbf{8.55\text{ nmi}}
```

That creates a **~17 nmi-wide blind disc** (`~8.5 nmi` radius) directly beneath the `E-3` where low-flying aircraft and surface ships vanish until the AWACS stands off farther away!

## What to Expect In-Game

### Before vs. After

| Situation | Vanilla *Sea Power* | With SPEAR Radar |
| --- | --- | --- |
| Fighter cranking 60° off an enemy AESA nose | Full 100% range | Loses **36%** range; drops off past `75°` |
| Side-looking `Erieye` flying nose-first toward raid | Sees everything equally | Hard blind inside **`±15°`** nose/tail keyhole |
| `E-3` / `E-2C` orbiting straight over enemy ships | Sees ships directly underfoot | Ships vanish inside **`~8.5 nmi`** blind radius at `30,000 ft` |
| Fixed Aegis `AN/SPY-1` vs. rotating `AN/SPS-49` | Both wait 2 sweeps | `SPY-1` confirms in **`1 sweep` (`2.0 s`)** vs. `SPS-49` **`2 sweeps`** |
| Aircraft diving above a 2D ship radar | Tracked even at `89°` straight up | Drops cleanly inside the **`55°`** overhead cone of silence |

### Tactical Tips

- **Crank into fixed-array edges:** Forcing a fixed-face fighter to track you past `45°–60°` off its nose strips away 20–36% of its detection range — and pushing past `75°` breaks contact entirely.
- **Orbit side-looking AWACS broadside:** Fly `Erieye` and `KJ-200` racetracks *parallel* to the threat axis so their strong broadside beams face the fight, never their `±15°` bow/stern keyholes.
- **Stand off your AWACS:** Never park an `E-2C` or `E-3` straight overhead of targets you want to monitor — keep range so the radar looks gently down along the horizon.
- **Layer 2D search with 3D / FCR:** Pair long-range 2D sets (`55°` ceiling) with 3D/phased arrays (`70–83°`) and FCR/CIWS trackers (`85°`) to close overhead gaps.

### UI, Hotkeys & Config Toggles

- **Diagnostics Overlay (`Ctrl+Shift+F6`):** Displays each radar's topology, sweep/confirm cadence (e.g., `2.0s/1h`), live `Scan` multiplier, elevation angle `El°`, and tags **`[SCAN]`**, **`[BLIND]`**, and **`[ZENITH]`**.
- **In-Game Menu (`F10 → SPEAR → Radar`):** Toggle each antenna layer live.
- **Config File (`BepInEx/config/com.spear.seapower.cfg`, `[Radar.Antenna]`):**
  - `EnableArrayScanLoss` *(default `true`)*
  - `EnableAntennaScanCadence` *(default `true`)*
  - `EnableElevationEnvelope` *(default `true`)*

### Scope Limits & Edge Cases

- Land-based SAM radars modeled with `360°` coverage in *Sea Power* represent rotatable turntables and steer toward targets without false fixed-panel blind arcs; fixed sector batteries preserve real off-boresight scan loss.
- Aircraft static planning-range estimates bypass the single-fixed-face `> 75°` hard blind cutoff so range rings remain usable on the tactical map.

## In-Game Screenshots

> **[Screenshot Placeholder]** *SPEAR Radar Diagnostics (`Ctrl+Shift+F6`) showing `AN/SPY-1` (`4-Face`, `2.0s/1h`) alongside `AN/SPS-49` (`Dish`, `2h`) and a high-altitude aircraft entering the 2D radar's `[ZENITH]` blind cone.*
<!-- Future screenshot: radar-antenna-scan-and-zenith.png -->

> **[Screenshot Placeholder]** *Tactical map illustration of an `E-3` AWACS orbiting at `30,000 ft` with surface contacts disappearing inside its `~8.5 nmi` underbelly cone of silence.*
<!-- Future screenshot: radar-antenna-awacs-underbelly-cone.png -->

## Further Details

### Modder Overrides

Customize any radar's array topology, cant angle, elevation roll-off/ceiling, sweep period, or confirmation sweeps (`1` or `2`) via `[Radar:<SectionName>]` in `radar_profiles.ini` or `radar/*.ini` inside a mod folder.

---

[← Back to Radar Overview](Radar) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_2_ANTENNA_AND_SCAN.md)
