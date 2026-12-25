# Antenna Kinematics, Blind 3D INS Coast & BOL Salvos

SPEAR enforces real-world seeker field-of-view limits, flat-plate AESA off-boresight scan loss, honest inertial coasting with gyro drift, post-pitbull datalink cueing (`[DL CUE]`), and realistic anti-ship salvo distribution. Missiles no longer snap onto targets off their side, cheat with live target altitude during dead reckoning, or magically telepathize target assignments across Harpoon salvos.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* leaves several unrealistic shortcuts inside missile steering and mid-course memory:

- Lost-lock echoes are held stale for `2.0 s`, followed by a `5.0 s` live-position pointer cheat that silently tracks the target even while supposedly blind.
- `394` of `429` active radar missiles omit explicit gimbal-limit data (falling back to `±45°`), while overly wide search cones (`85–120°`) let missiles lock onto targets far past physical steering limits.
- Mid-course dead reckoning leaks the target's live altitude into its predicted intercept (`0.05 × live + 0.95 × current`), letting missiles anticipate sudden climbs or dives without a radar update.
- Omitted inertial drift ratings default to `0°/min` — granting zero-error perfect navigation to every cold-war missile.
- Conventional ungrouped anti-ship missiles fired in Bearing-Only Launch (`BOL`) mode all home blindly onto the single brightest ship in the cone.

## How It Works in the Real World

**Aperture Physics vs. Gimbal Stops:** SPEAR cleanly separates signal-processing era from antenna mechanics. A **flat-plate AESA** steers its beam electronically without tilting a dish, so looking off-boresight foreshortens the face of the array and reduces detection range (**scan loss**). By contrast, a **mechanically gimbaled planar array** (such as `AIM-120D`'s advanced digital seeker) physically points its full dish face at the target and retains full aperture gain right up to its mechanical gimbal stop.

**Blind 3D INS Coasting & Ballistic Abort:** When a missile loses radar lock—because of notching, wave shadowing, or a gimbal limit—it coasts blindly along the last measured 3D velocity vector while accumulating realistic gyro drift. If a target crosses 90° abeam and drops outside the seeker's hard gimbal edge, the missile aborts **straight ahead (`BALLISTIC`)** rather than whipping into an impossible 180° U-turn. For steep-diving hypersonic and ballistic anti-ship missiles (`YJ-20`, `YJ-17`, `DF-21D`), cone and behind-beam checks use horizontal bearing geometry so high-altitude glides never cause false lock-drops—while radar detection still uses true 3D slant range, so missiles fired too close under a high loft ceiling can still overfly the target before descending.

**Honest Post-Pitbull Datalink Cueing (`[DL CUE]`):** Real missiles only receive target updates after going active if they actually carry a compatible datalink and have an unjammed tracking radar still watching the target. Older missiles like `AIM-54` and Harpoon/Exocet go fully autonomous once active; one-way missiles receive slow updates from the launcher only inside its nose cone; and modern two-way networked missiles (`AIM-120D`, `SM-6`, `Meteor`, `PL-15`) can accept fast updates from CEC-linked consorts.

**Doctrine-Accurate Salvo Distribution:** Harpoon and Exocet do **not** chat with each other mid-flight. Real conventional `BOL` salvos rely on pre-launch fire-control search-box gates programmed into each missile's seeker before leaving the rail. Only true collaborative weapons like **`AGM-158C LRASM`** share live target observations via Weapon Data Link to cap missiles per hull and avoid sinking wrecks.

## The Math Behind It

### Flat-Plate AESA Scan Loss & Cited Gimbal Limits

For electronically steered flat-plate arrays, off-boresight detection range drops with steering angle $\theta$ (*Gameplay Estimate* exponent):

```math
R(\theta) = R_0 \cdot \big(\max(\cos(\min(\theta, 85^\circ)), 0.25)\big)^{0.625}
```

| Off-Boresight Angle `θ` | AESA Range Multiplier | Mechanically Gimbaled Array |
| --- | --- | --- |
| `0°` | `1.000×` | `1.000×` |
| `30°` | `0.914×` | `1.000×` |
| `45°` | `0.805×` | `1.000×` |
| `60°` | `0.648×` | At/past stop (`±55°` typical) |
| `75°` | `0.430×` *(clamped edge)* | Past gimbal stop |

Hard off-boresight tracking edge combines the antenna stop with a narrow track-beam margin:

```math
\theta_{\text{hard}} = \min\!\big(75^\circ, \theta_{\text{gimbal}} + \text{clamp}(\text{FOV}/2, 2^\circ, 6^\circ)\big)
```

Cited gimbal limits:

| Missile / Family | Gimbal Limit | Provenance |
| --- | --- | --- |
| True Flat-Plate AESA | `±60°` | Cited |
| `AIM-7`, `AIM-54`, `AIM-120`, `R-77`, `R-37` | `±55°` | Cited |
| `Exocet` family | `±16°` | Cited |
| Unlisted RF missiles | `±45°` | Fallback |

### Inertial Drift, Coast Windows & Post-Pitbull Datalinks

| Parameter | Value / Rule |
| --- | --- |
| GPS-aided IMU drift | `0.000°/min` |
| `Modern PD` / `AESA` (no GPS) drift | `0.017°/min` (`1°/hr` Fallback) |
| `Conical` / `Early PD` drift | `0.050°/min` (`3°/hr` Fallback) |
| Pure blind INS coast limit | **`5.0 s`** |
| Max continuous datalink coast | **`10.0 s`** |

Post-pitbull `[DL CUE]` tiers:

| Datalink Tier | Representative Weapons | Source Geometry | Pulse Cadence | Cue Error (`σ / Floor`) |
| --- | --- | --- | --- | --- |
| **`None`** | `AIM-54`, Harpoon, Exocet, YJ-83, Kh-35 | Autonomous only | — | — |
| **`OneWayLauncher`** | `AIM-120A/B/C`, `R-77`, `PL-12`, `MICA` | Launcher only (`≤ 70°` nose) | **`1.0 s`** | `0.15° / 45 m` |
| **`TwoWayNetwork`** | `AIM-120D`, `SM-6`, `Meteor`, `PL-15/16/17`, `R-77M/37M`, `Aster`, `AIM-260` | Launcher or CEC consort | **`0.5 s`** | `0.08° / 25 m` |

*When a supporting radar carries live track uncertainty from SPEAR Radar, the missile uses the **worse** of its datalink floor or the live radar uncertainty.*

### Conventional `BOL` Gates & `LRASM` Collaborative Swarming

Conventional `BOL` anti-ship salvos assign each missile (`slot % 5`) a hard pre-launch acquisition gate, falling back to the full cone if that sector is empty:

| Slot (`mod 5`) | Gate Name | Filter Rule (vs. In-Cone Mean) |
| --- | --- | --- |
| `0` | **Center** | Full-cone strongest return |
| `1` | **Port** | Bearing `< mean - 0.25°` |
| `2` | **Starboard** | Bearing `> mean + 0.25°` |
| `3` | **Near** | Range `< mean × 0.995` |
| `4` | **Far** | Range `> mean × 1.005` |

Collaborative **`LRASM`** salvos use observed radar RCS (never peeking at hidden ship displacement) to set soft caps per ship and apply a **`0.15×`** ATR penalty against sinking wrecks when an intact ship remains in-cone:

- Observed RCS `≥ 5,000 m²` *(or `≥ 1,500 m²` and `≥ 75%` of max visible RCS)* → soft cap **`5`** missiles
- Observed RCS `≥ 300 m²` → soft cap **`3`** missiles
- Smaller contacts → soft cap **`2`** missiles

### Worked Examples

**1. `PL-15` Flat-Plate AESA Looking `60°` Off-Boresight**

At `θ = 60°`, `cos(60°) = 0.500`, so the range multiplier is:

```math
0.500^{0.625} = \mathbf{0.648\times}
```

A target that would be acquired dead ahead at full seeker range drops to **64.8%** of that distance at the `60°` edge—making high off-boresight shots strongly sensitive to target RCS and look-down clutter (`[SCAN LOSS]`).

**2. 4-Missile Harpoon `BOL` Salvo Against a 3-Ship SAG**

Suppose 4 `RGM-84` missiles open their seekers simultaneously on a group centered around `000°` at `40.0 nmi`:
- **Escort A** (Port): `-1.2°`, `39.2 nmi`, `1,000 m²`
- **HVU / Carrier** (Center): `0.0°`, `40.0 nmi`, `100,000 m²`
- **Escort B** (Starboard): `+1.4°`, `40.8 nmi`, `1,000 m²`

Formation mean bearing is `+0.067°` and mean range is `40.0 nmi`:
- **Missile #1 (`slot 0` Center):** Full cone → locks **HVU** (`100,000 m²`).
- **Missile #2 (`slot 1` Port, `< -0.183°`):** Only Escort A qualifies → locks **Escort A** (`[BOL GATE]`).
- **Missile #3 (`slot 2` Starboard, `> +0.317°`):** Only Escort B qualifies → locks **Escort B** (`[BOL GATE]`).
- **Missile #4 (`slot 3` Near, `< 39.8 nmi`):** Escort A qualifies → locks **Escort A** (`[BOL GATE]`).

*(A 5th missile, `slot 4` Far `> 40.2 nmi`, would take **Escort B**.)* Zero fake mid-air comms are used—pure pre-programmed search-box gating spreads the salvo across the entire formation.

## What to Expect In-Game

- **No More Magical Side-Snapping or U-Turns:** Crank hard perpendicular against an incoming `Exocet` (`±16°` gimbal) or beam past an `ARH` missile's gimbal stop and watch it trigger `[GIMBAL LIMIT]`, enter `[COASTING X.Xs]`, and eventually latch straight ahead into **`BALLISTIC`** abort.
- **Keep Your Shooter Pointed (or Use Networked Weapons):** Firing an `AIM-120C` (`OneWayLauncher`) then immediately turning cold cuts off `[DL CUE]` updates once outside the shooter's `70°` nose cone. Firing `AIM-120D` / `SM-6` / `Meteor` lets a flanking CEC-linked ship or AEW keep cueing the missile cleanly.
- **Realistic Salvo Behavior:** Conventional `BOL` salvos naturally fan out across escorts and HVUs via `[BOL GATE]`, while `LRASM` swarms actively redistribute around sinking wrecks (`[SWARM]`).
- **Native UI Tags:** Click any RF missile to monitor `[GIMBAL LIMIT]`, `[SCAN LOSS]`, `[DL CUE]`, `[COASTING X.Xs]`, `[REACQ]`, `[BOL GATE]`, and `[SWARM]`. Open **`Ctrl+Shift+F7`** to inspect **`BALLISTIC`** abort state and live coast counters.
- **Scope Notes:** Chaff clouds share the same unified off-boresight limit (capped at `65°`) for both capture and lock maintenance—preventing missiles from orbiting stationary chaff clouds abeam.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Top-down tactical view of a 4-missile Harpoon `BOL` salvo splitting across a 3-ship surface group with `[BOL GATE]` shown on the native seeker panel of the flanking missiles.*
<!-- Future screenshot: seeker-kinematics-harpoon-bol-split.png -->

> **[Screenshot Placeholder]** *Native Missile Seeker panel on an `AIM-120D` receiving post-pitbull `[DL CUE]` during a brief notch, alongside a `Ctrl+Shift+F7` diagnostics view showing `[COASTING]` transitioning into `[REACQ]` or `BALLISTIC`.*
<!-- Future screenshot: seeker-kinematics-dl-cue-coast.png -->

## Further Details

**Optional Modder Overrides:** External `seeker_profiles.ini` / `seeker/*.ini` entries (controlled via `[Seeker.ExternalProfiles] EnableExternalProfiles`) can tune custom seeker gimbal limits, antenna type (mechanical vs. flat-plate AESA), IMU drift rate, and datalink tier.

**Troubleshooting:** Notice a missile refusing to turn after losing a beaming target? That is intended—once a target passes outside the hard gimbal stop or behind the 90° beam, the missile latches **`BALLISTIC`** after coasting expires rather than pulling an unrealistic 180° loop.

---

[← Back to Seeker Overview](Seeker) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_2_KINEMATICS_COAST_SALVO.md)
