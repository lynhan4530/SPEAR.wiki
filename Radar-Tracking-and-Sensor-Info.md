# Track Uncertainty, 2D/3D Altitude & Live Sensor Info

Every real radar produces tracks with finite bearing, range, and elevation uncertainty based on beamwidth, pulse resolution, signal strength, and jamming — and 2D search radars cannot measure altitude at all. SPEAR brings honest radar uncertainty rings, 2D altitude fog-of-war, cross-pillar datalink coupling, and a live physics-driven **Sensor Info** window straight into *Sea Power*'s native UI.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* masks several deep tracking bugs and treats almost every undamaged radar like a laser rangefinder:

- **Pinpoint undamaged error:** Vanilla assigns `0.0001 m / 0.0001°` undamaged tracking error — a 1960s 2D VHF dish at `150 nmi` outputs the exact same pinpoint fix as a modern X-band fire-control lock at `15 nmi`.
- **Track-error squaring bug:** Vanilla's track writer squares incoming error values while its target-motion analysis (TMA) reader treats them linearly as `1σ`, distorting uncertainty math.
- **Bearing-only "sausage" artifacts & tie bugs:** First-sweep contacts can stretch into absurd `54 nmi` bearing ellipses, tied track scores can leave contacts stuck as `"Unknown Contact"`, and `(0, 0)` singular positions can trigger `NaN` resets.
- **Broken TMA-only liveness:** TMA-only tracks report as *not live* internally, breaking OODA timing, CEC sharing, EW logic, and seeker cues.
- **2D altitude cheats & leaks:** 2D air-search radars emit exact target altitude, carry stale altitude forever, leak true object height into the HUD, and print misleading `\nAlt: 0 ft` labels on the map.
- **Sticky `"Backup sensor"` tooltip bug:** Launching a weapon via an optical backup sensor permanently poisons the magazine baseline tooltip afterward.
- **Outdated Sensor Info panel:** Vanilla omits radar class, array layout, sweep cadence, elevation limits, and capability traits, and its detection-range graph assumes a flat sea-state penalty instead of live SPEAR physics.

## How It Works in the Real World

### 1. Split-Beam Monopulse Uncertainty

Real radars measure angle and range by splitting the returning echo across beam lobes (monopulse) and timing the received pulse. Uncertainty shrinks linearly with antenna beamwidth (or range resolution) and inversely with $`\sqrt{2\,\text{SNR}}`$ — weak echoes near the edge of detection, stealthy targets, clutter, or active noise jamming dramatically widen the uncertainty ellipse until signal strength improves or a narrow-beam FCR takes over.

### 2. True 2D Altitude Blindness

A 2D air-search radar sweeps a tall vertical fan beam around the horizon. It measures **bearing and range only** — an operator watching an `AN/SPS-49` knows *where* a contact is on the map, not whether it is at `35,000 ft` or skimming at `500 ft`. Altitude stays honestly unknown until a **3D radar**, **height-finder**, **fire-control radar**, **AWACS**, **visual/IRST sensor**, or **CEC-netted consort with a 3D track** paints the contact.

### 3. Unified Cross-Pillar Coupling

SPEAR links radar precision directly across your entire fleet:

- **RCS & EW:** Low-RCS stealth aircraft and active noise jamming reduce live SNR, visibly ballooning the contact's yellow uncertainty ellipse until burn-through.
- **CEC Networking:** A ship with only a 2D search dish netted to an Aegis cruiser or `E-2D` inherits the tighter 3D ring and true altitude automatically.
- **Active Missile Uplinks (`[DL CUE]`):** Mid-course active-radar missiles receive the guiding radar's *live* track uncertainty — tight from an unjammed FCR/AESA, wider from a coarse or jammed search set.

## The Math Behind It

### Live SNR & Monopulse Uncertainty Formulas

Effective signal-to-noise ratio scales with the fourth-power range margin relative to final SPEAR detection range $`R_{\text{final}}`$ and target distance $d$:

```math
\text{SNR}_{\text{eff}} = \text{clamp}\!\left(12.6 \cdot \left(\frac{R_{\text{final}}}{d}\right)^{4}, 2, 1000\right)
```

Bearing (`1σ`, degrees) and range (`1σ`, meters) uncertainties follow Skolnik's monopulse relations combined in quadrature with hardware accuracy floors:

```math
\sigma_\theta = \sqrt{\left(\frac{\text{BW}_{\text{eff}}}{k_m \sqrt{2\,\text{SNR}_{\text{eff}}}}\right)^2 + \sigma_{\theta,\text{floor}}^2}, \qquad \sigma_R = \sqrt{\left(\frac{\Delta R_{\text{res}}}{1.8 \sqrt{2\,\text{SNR}_{\text{eff}}}}\right)^2 + \sigma_{R,\text{floor}}^2}
```

where $`\text{BW}_{\text{eff}}`$ already includes any fixed-panel off-boresight beam broadening (`BW_0 / max(cos θ, 0.25)`).

### Monopulse Slope & Hardware Floor Table *(Gameplay Estimate)*

| Radar Class | Monopulse Slope $`k_m`$ | Bearing Floor $`\sigma_{\theta,\text{floor}}`$ | Range Floor $`\sigma_{R,\text{floor}}`$ |
| --- | --- | --- | --- |
| **Fire-Control Radar (FCR)** | **`2.2`** | `0.04°` | `10 m` |
| **AESA** | **`1.9`** | `0.08°` | `20 m` |
| **PESA** | **`1.7`** | `0.10°` | `25 m` |
| **Mechanical 3D** | **`1.4`** | `0.16°` | `40 m` |
| **Mechanical 2D** | **`1.15`** | `0.25°` | `60 m` |

### Uncertainty Caps, FCR Lock & Coast Expansion *(Gameplay Estimate)*

| State / Condition | Cross-Range / Bearing Cap | Range Uncertainty Cap | Behavior |
| --- | --- | --- | --- |
| **Unjammed Search Track** | `2.5°` / **`4,500 m`** | **`1,500 m`** | Fire-safe cap prevents unusable runaway ellipses. |
| **Jammed Search Track** | `4.5°` / **`9,000 m`** | **`3,500 m`** | Visibly widens under EW noise jamming until burn-through. |
| **Active FCR Lock** | **`≤ 15 m`** total ring | **`≤ 15 m`** total ring | Collapses to a crisp pin — **zero yellow ellipse** even at max zoom. |
| **Coasting FCR** (fraction $`f \in [0, 1]`$ of coast timer) | **`150 + 650 f²` m** | **`60 + 350 f` m** | Opens immediately so you see the lock slipping before it drops. |
| **3D / FCR Altitude `1σ`** | — | — | Clamped **`15 – 1,200 m`** (tightens rapidly as range closes). |

### Live **Sensor Info** Detection Curve

The in-mission **Sensor Info** window plots a **251-point** live SPEAR Signal Excess curve across range:

```math
\text{SE (dB)} = 40 \log_{10}\!\left(\frac{R_{\text{final}}}{r}\right), \qquad \text{clamped to } [-60, +60]\text{ dB}
```

Any range where $`\text{SE} \lt 0\text{ dB}`$ falls below detection — letting you see overhead zenith blind cones, multipath dips, rough-sea clutter, and rain attenuation directly in the native UI.

### Worked Example — `Mech2D` Search Radar at Detection Edge vs. Close-In

Consider a classic `Mech2D` air-search radar ($`\text{BW}_{\text{eff}} = 1.8^\circ`$, $`\Delta R_{\text{res}} = 200\text{ m}`$, $`k_m = 1.15`$, $`\sigma_{\theta,\text{floor}} = 0.25^\circ`$, $`\sigma_{R,\text{floor}} = 60\text{ m}`$) with a `150 km` detection range:

1. **Right at the detection edge (`d = 150 km`, $`\text{SNR}_{\text{eff}} = 12.6`$):**
   - $\sqrt{2 \times 12.6} = 5.020$
   - $`\sigma_\theta = \sqrt{(1.8 / (1.15 \times 5.020))^2 + 0.25^2} = \sqrt{0.312^2 + 0.25^2} = \mathbf{0.400^\circ}`$ (**`~1,046 m` / `0.56 nmi` cross-range** at `150 km`!)
   - $`\sigma_R = \sqrt{(200 / (1.8 \times 5.020))^2 + 60^2} = \sqrt{22.13^2 + 60^2} = \mathbf{64.0\text{ m}}`$
2. **Closing halfway in (`d = 74.9 km`, $`\text{SNR}_{\text{eff}} = 200`$):**
   - $\sqrt{2 \times 200} = 20.00$
   - $`\sigma_\theta = \sqrt{(1.8 / (1.15 \times 20.00))^2 + 0.25^2} = \sqrt{0.078^2 + 0.25^2} = \mathbf{0.262^\circ}`$ (**`~342 m` / `0.18 nmi` cross-range** at `74.9 km` — **3× tighter**!)
   - $`\sigma_R = \sqrt{(200 / (1.8 \times 20.00))^2 + 60^2} = \mathbf{60.3\text{ m}}`$ (hugging the hardware floor).

## What to Expect In-Game

### Before vs. After

| Feature | Vanilla *Sea Power* | With SPEAR Radar |
| --- | --- | --- |
| Undamaged radar track ellipse | Pinpoint `0.0001 m` everywhere | Sized by live beamwidth, range, RCS/SNR, and EW jamming |
| Active FCR lock vs. coast | Static lock or instant drop | Pinpoint lock (`≤ 15 m`), expanding ring while coasting |
| 2D-only air contact | Leaks exact altitude or `\nAlt: 0 ft` | Altitude hidden until 3D, FCR, AWACS, IRST, or CEC-3D tracks it |
| Native **Sensor Info** window | Basic text & flat sea-state curve | Live **Class**, **Array**, **Scan / FCR Coast**, **Max Elevation**, **Traits**, & 251-pt SPEAR graph |
| Optical backup launch tooltip | Sticky `"Backup sensor"` poisons baseline | Clean baseline restored automatically |

### Tactical Tips

- **Read the yellow ring like a CIC officer:** A sudden swelling ellipse tells you immediately that you're eating EW noise jamming or that your FCR has slipped into coast memory.
- **Give 3D radars and AWACS their real job:** A 2D long-range dish keeps you blind to target altitude until a 3D radar, height-finder, FCR, IRST, or netted consort steps in.
- **Check the live Sensor Info curve before committing:** Slide target altitude up to `35,000 ft` to see the overhead zenith blind cone drop below `0 dB`, or drop to `50 ft` in rough seas to preview multipath and sea-clutter losses.

### UI, Hotkeys & Config Toggles

- **Native Map & Contact Panel:** Yellow uncertainty ellipses scale smoothly; 2D-only air tracks hide altitude on both the bottom contact card and map label.
- **Native Sensor Info Window:** Adds **Class**, **Array**, **Scan / FCR Coast**, **Max Elevation**, **Traits**, and the **251-point** live SPEAR detection-range curve.
- **In-Game Menu (`F10 → SPEAR → Radar`) & Diagnostics (`Ctrl+Shift+F6`):** Toggle features live and inspect `σθ`, `σR`, and `2D`/`3D` altitude source status.
- **Config File (`BepInEx/config/com.spear.seapower.cfg`):**
  - `[Radar.Tracking]`: `EnableTrackUncertainty`, `Enable2DAltitudeMasking` *(both default `true`)*
  - `[Radar.UI]`: `EnableSensorInfoPanel`, `EnableSensorInfoGraph` *(both default `true`)*

### Scope Limits & Roadmap Notes

- Realistic uncertainty never blocks valid fire orders — ships and AI engage cleanly whenever they hold a valid radar track, while tighter sensors and FCR locks reward you with cleaner tracks and sharper missile uplinks.
- Full encyclopedia stat cards inside *Sea Power*'s **Unit Reference**, **Sensor Reference**, and **Weapon Reference** popups (unifying Radar, CEC, RCS, IR/DIRCM, EW, Seeker, and CIC cards) are now live — see the **[Unit Reference Guide](Unit-Reference)**.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Tactical map comparing a wide yellow uncertainty ring on a `140 nmi` 2D `AN/SPS-49` contact (with hidden altitude) against a crisp pinpoint ring and visible altitude once a 3D MFR / FCR locks on.*
<!-- Future screenshot: radar-tracking-2d-vs-fcr.png -->

> **[Screenshot Placeholder]** *In-mission **Sensor Info** window for `AN/SPS-49` showing the SPEAR spec block (`Class`, `Array`, `Scan`, `Max Elevation`, `Traits`) and the 251-point live range graph dipping below `0 dB` inside the overhead zenith cone at `35,000 ft`.*
<!-- Future screenshot: radar-tracking-sensor-info-graph.png -->

## Further Details

### Bug Fixes Included

Alongside realism upgrades, SPEAR resolves several vanilla tracking edge cases: fixing the track-writer squaring mismatch, eliminating `54 nmi` first-sweep bearing-only sausage ellipses, fixing the track-tie `"Unknown Contact"` bug, preventing `(0, 0)` singular `NaN` resets, restoring proper live-track reporting on TMA-only tracks, and clearing the sticky `"Backup sensor"` tooltip baseline after optical-backup launches.

---

[← Back to Radar Overview](Radar) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_3_TRACKING_AND_UI.md)
