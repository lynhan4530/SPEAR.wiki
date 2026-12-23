# Physical Expanding Chaff & Active RF Decoys

SPEAR replaces vanilla *Sea Power*'s random chaff dice rolls, instant lockout timers, and static million-square-meter chaff spheres with deterministic, physically simulated RF clouds and active ship-Doppler repeaters (`Nulka`, `Sealem`, `Siren`, `C-GEM`, `BriteCloud`). Older conical-scan seekers easily fall for passive chaff, modern pulse-Doppler seekers filter drifting foil clouds out, active repeaters stay dangerous against every era, and ECM jamming physically pulls the seeker's tracking gate straight into the decoy.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* treats RF countermeasures as a simple coin-flip game instead of a radar physics competition:

- Every chaff cloud spawns as a static `~235 m` sphere with an absurd constant RCS (`10,000 m²` air / `100,000 m²` ship)—dwarfing most warships instantaneously with zero bloom, drift, or decay.
- Active radar seekers roll a random dice check for seduction, apply a `35 s` chaff lockout and a `300 s` ban, and enforce a player-only cap.
- Semi-active (`SARH`) and command-guided (`CMD`) missiles only test a basic geometric raycast against that static sphere.
- `27` RF missiles omit explicit anti-countermeasure bonus values and silently default to `1.0` (`100%` immune to chaff!).

## How It Works in the Real World

**Bloom → Sustain → Decay & Drift:** Passive chaff bursts open rapidly, briefly swells to a realistic peak RCS (tens of `m²` for fighter bundles, thousands of `m²` for naval rockets/mortars), then gently sinks and disperses with the wind. Because air chaff rapidly decelerates under aerodynamic drag, it falls far behind a fast-moving jet within seconds.

**Active Off-Board Repeaters:** Modern seduction decoys like **`Nulka`**, **`Sealem`**, **`Siren`**, **`C-GEM`**, and **`BriteCloud`** don't rely on dead foil. They hover off-beam (or fly forward-matched), amplify the missile's own radar wave to mimic or exceed the host ship's RCS, and coherently match its Doppler shift—fooling even modern pulse-Doppler and AESA seekers.

**Doppler & Leading-Edge Discrimination:** Pulse-Doppler missiles measure radial velocity difference (`Δv_rad`) between the target and slow wind-drifting chaff, sharply attenuating stationary clouds. On top of that, modern anti-ship seekers use **leading-edge tracking** (and HRR range profiling against aircraft), locking onto the front-most edge of the radar echo to reject ship chaff drifting downwind behind the hull.

**Aspect-RCS, EW Synergy & Smooth Centroid Pull:** Presenting a smaller **bow-on** aspect via `SPEAR.RCS` lowers your own ship echo and helps nearby chaff or decoys beat you cleanly. Meanwhile, active co-band `SPEAR.EW` noise and RGPO/VGPO deception broaden the seeker's resolution cell and physically walk its velocity/range gate off your skin echo onto the cloud. When target and cloud occupy the same resolution cell, the seeker blends smoothly into **`[CENTROID]`** pull before breaking onto the decoy once separated—and once the missile flies past an intangible cloud (`CPA`), it drops the decoy cleanly and coasts into blind INS reacquire.

## The Math Behind It

### Seeker Chaff Gates by Generation *(Gameplay Estimate)*

| Seeker Tier | Range Gate | Angle Cell | Doppler Sep | Passive Doppler Atten | Leading-Edge Factor | Repeater Factor | Missing-ACB Baseline | EW Pull Floor |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **`ConicalScan`** | `±220 m` | `±5.0°` | `120 kt` | `0.85` | `0.95` | `1.00` | `0.10` | `0.35` |
| **`EarlyMonopulsePd`** | `±120 m` | `±3.0°` | `45 kt` | `0.04` | `0.72` | `0.95` | `0.25` | `0.26` |
| **`ModernMonopulsePd`** | `±65 m` | `±1.8°` | `30 kt` | `0.02` | `0.38` | `0.80` | `0.45` | `0.16` |
| **`AesaDigital`** | `±35 m` | `±1.2°` | `22 kt` | `0.008` | `0.18` | `0.62` | `0.65` | `0.08` |

*For passive chaff ahead/abeam of a ship, discrimination uses `clamp(LeadingEdge × 1.25, 0.20, 1.0)`; for passive air chaff, `clamp(LeadingEdge × 1.15, 0.15, 1.0)`. Active EW deception pull (`pull`) lifts both the Doppler floor and discrimination factor by `+0.65 × pull × (1 - factor)` and widens the resolution cell under noise (`×(1 + 0.5 × noise)`).*

### Physical Countermeasure Cloud Profiles *(Gameplay Estimate)*

| Cloud Type | Bloom Time | Peak RCS Range | Kinematics & Motion |
| --- | --- | --- | --- |
| **`PassiveAirChaff`** | `0.8 s` | `22–45 m²` (`standard` `22`, `wp` `26`, default `28`, `fr` `35`, `heavy` `45`) | Exponential drag `1.8/s` into wind + `1.5 m/s` sink |
| **`PassiveShipChaff`** | `2.5 s` | `2,200–7,500 m²` (`early` `2,200`, `ship_chaff`/`syllex` `3,800`, default `4,200`, `rr144`/`late` `4,800`, `mk214`/`mk182`/`pk10`/`sclar`/`dagaie` `5,500`, `mk216`/`sylena`/`726` `6,500`, `mass`/`omnitrap` `7,500`) | Wind drift + `0.45 m/s` sink |
| **`ActiveRfRepeater`** | `1.5 s` | `12,000–55,000 m²` (`1.85×` launcher ref RCS, cap `45,000 m²`; `ADAP`: `16,000 m²` base, `2.10×`, cap `55,000 m²`) | `110 m` off-beam, `20 m` ASL hover, `0.90 × vLaunch + 5 kt` walk-off, **`0.88`** Doppler match |

*Mislabeled IR/DIRCM rounds (such as flares or `chaff_dircm` with `RCS = 0`) produce zero RF return.*

### Deterministic Competition Formula

Target skin return degrades under active EW noise (`noise`) and gate walk-off (`pull`):

```math
S_{\text{target}} = \frac{\sigma_{\text{target}} \cdot \max\!\big(0.30, (1 - 0.35\,\text{noise})(1 - 0.40\,\text{pull})\big)}{R_{\text{target}}^4}
```

Each RF cloud competes using its current age-scaled RCS (`σ_cloud`), Doppler separation factor (`D`), discrimination factor (`F_disc`, scaled by per-missile anti-chaff rating), and EW capture boost (`1 + 0.30 × pull`):

```math
S_{\text{cloud}} = \frac{\sigma_{\text{cloud}} \cdot D \cdot F_{\text{disc}} \cdot (1 + 0.30\,\text{pull})}{R_{\text{cloud}}^4}
```

- **Same Resolution Cell:**
  - Immediate **`[DECOY]` / `[CHAFF]`** capture if $`S_{\text{cloud}} \ge 1.60\, S_{\text{target}}`$ **and** the cloud is an active repeater *or* heavy EW pull is active (`pull > 0.55`).
  - Smooth **`[CENTROID]`** pull if $`S_{\text{cloud}} \ge 0.45\, S_{\text{target}}`$, blending aim weight $`w = \text{clamp}\!\big(\frac{S_{\text{cloud}}}{S_{\text{cloud}} + S_{\text{target}}}, 0.20, 0.85\big)`$.
- **Separated Cells:** Strongest return wins outright ($`S_{\text{cloud}} \gt S_{\text{target}}`$).
- **Honest Passive HOJ:** A missile homing passively on jammer emissions completely ignores non-emitting passive chaff; **active repeaters still compete**.

### Worked Example: `SS-N-2` vs. `RGM-84D` Against a Destroyer

Assume a destroyer (`10,000 m²` `Large` reference hull) turns bow-on for an illustrative `SPEAR.RCS` skin echo of **`2,500 m²`** while steaming head-on at **`20 kt`** (zero EW pull, equal range so $1/R^4$ cancels). It fires either trailing passive ship chaff (`5,500 m²`, e.g., `Mk 214` / `PK-10`) or an active **`Nulka`** repeater (`1.85 × 10,000 = 18,500 m²`):

| Incoming Missile | Countermeasure | Doppler Factor | Discrim Factor | Effective Return | Ratio vs. Target | Result (Same Cell) |
| --- | --- | --- | --- | --- | --- | --- |
| **`SS-N-2`** (`ConicalScan`) | Trailing Chaff (`5,500 m²`) | `0.950` | `0.95` | **`4,964 m²`** | **`1.99×`** | Heavy **`[CENTROID]`** (`w = 0.67`), then full **`[CHAFF]`** capture once separated! |
| **`RGM-84D`** (`Modern PD`) | Trailing Chaff (`5,500 m²`) | `0.529` | `0.38` | **`1,105 m²`** | **`0.44×`** | **Ignored** (`< 0.45×`) — stays locked on the ship! |
| **`SS-N-2`** (`ConicalScan`) | `Nulka` Repeater (`18,500 m²`) | `0.950` | `1.00` | **`17,575 m²`** | **`7.03×`** | Immediate **`[DECOY]`** capture (`≥ 1.60×`)! |
| **`RGM-84D`** (`Modern PD`) | `Nulka` Repeater (`18,500 m²`) | `1.000` | `0.80` | **`14,800 m²`** | **`5.92×`** | Immediate **`[DECOY]`** capture (`≥ 1.60×`)! |

*Notice how the exact same destroyer survives a modern `RGM-84D` effortlessly with `Nulka`, while passive trailing chaff alone defeats an older `SS-N-2` yet gets filtered straight out by a `Modern PD` seeker!*

## What to Expect In-Game

- **Symmetrical, Deterministic Defense:** Player and AI missiles obey identical physics with zero random dice rolls, zero `35 s` lockouts, and zero artificial caps.
- **Tactics Matter Immediately:** Turn bow-on to shrink your ship RCS, keep moving so passive chaff separates quickly in Doppler and range, pair active DECM/jamming with chaff bursts (`[JAM+CHAFF]`), and save `Nulka` / `Sealem` repeaters for modern anti-ship missiles.
- **Native UI Tags:** Click any in-flight RF missile to watch live transitions: `[CENTROID]` → `[CHAFF]` or `[DECOY]` (with `[JAM+CHAFF]` when EW pull assists) → `[COASTING X.Xs]` after passing the cloud → `[REACQ]` if the real target falls back inside the cone.
- **Diagnostics Overlay:** Press **`Ctrl+Shift+F7`** to monitor live active cloud counts, wind speed, and seduction events.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Ship under `SS-N-2` vs. `RGM-84D` attack showing `[CENTROID]` / `[CHAFF]` pulling the older missile into trailing chaff while the modern seeker holds lock until an off-beam `Nulka` triggers `[DECOY]`.*
<!-- Future screenshot: seeker-chaff-ssn2-vs-rgm84-nulka.png -->

> **[Screenshot Placeholder]** *`Ctrl+Shift+F7` Seeker Diagnostics overlay alongside the native Missile Seeker panel displaying `[JAM+CHAFF]` during coordinated ECM + chaff deployment.*
<!-- Future screenshot: seeker-chaff-jam-synergy-overlay.png -->

## Further Details

**Optional Modder Overrides:** External `seeker_profiles.ini` / `seeker/*.ini` files can customize countermeasure type (`PassiveAirChaff`, `PassiveShipChaff`, `ActiveRfRepeater`, `NonRf`), peak RCS, bloom/sustain/decay durations, launch offset, repeater multiplier/cap, and per-missile chaff rejection scaling.

**Troubleshooting:** If a fast-closing fighter fires chaff straight ahead at close range and a modern AESA missile ignores it, that is real Doppler physics—turn closer to the beam to cut `Δv_rad` or pair your chaff burst with defensive ECM.

---

[← Back to Seeker Overview](Seeker) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_3_PHYSICAL_CHAFF.md)
