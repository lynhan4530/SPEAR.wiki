# EW Panel Ch. 2 — Jammer Power Split, Focused Band & Surge

How to steer finite jammer power with **`Wide Coverage`** vs. **`Focused Band`**, choose airborne **`Pod Strategy`** and **`EA Mission Mode`**, manage **`SURGE`** heat before hitting **`COOLING`**, and read live pod/RAT/bank telemetry.

*← [Ch. 1 — Radar & Emitters](EW-Panel-Radar-and-Emitters) · [EW Panel User Manual](EW-Panel-Guide)*

---

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* lets every multi-band jammer radiate 100% power on all bands forever—with no frequency priority choice, no overdrive heat limit, no RAT airspeed/fuel trade-off, and no Compass Call C2 mission switch.

## How It Works in the Real World

Every jammer transmitter has a **finite power budget**. Operators decide whether to smear that energy across **every** threat band (**Wide Coverage**) or dump it onto the single most dangerous threat band (**Focused Band**)—typically enemy SAM **Fire Control** radars or incoming **Missile Seekers**. In emergencies, crews overdrive amplifiers (**Surge**) for extra punch before thermal limits force a cooldown.

## The Math Behind It

*(Calibrated tuning values marked `[Gameplay Estimate]`.)*

### `Wide Coverage` vs. `Focused Band`

For a jammer covering `totalActiveBands` bands with `effSim` simultaneous transmitter channels:

```math
\text{baseDilution} = \begin{cases}
1.0 & \text{if } \text{effSim} \ge \text{totalActiveBands} \\
\max\!\left(0.35,\ \sqrt{\text{effSim} / \text{totalActiveBands}}\right) & \text{otherwise}
\end{cases}
```

- **`Wide Coverage`:** Every band receives `baseDilution`.
- **`Focused Band`:** Priority band jumps to $`\min(1.0,\ \text{baseDilution} \times 2.2)`$ *(or **100%** in `Auto` when active threat bands ≤ `effSim`)*; non-priority bands drop to $`\text{baseDilution} \times 0.25`$.

### Worked Example — 1-Channel Jammer Across 5 Active Bands

- **`Wide Coverage`:** $`\sqrt{1/5} \approx 0.447`$ → **~45%** across Search, Fire Control, and Seekers.
- **`Focused Band` → `Fire Ctrl`:** Fire Control jumps to $`\min(1.0,\ 0.447 \times 2.2) \approx \mathbf{98\%}`$, while Search and Seekers drop to $`0.447 \times 0.25 \approx \mathbf{11\%}`$.
- **Add `SURGE`:** Multiplies power by **`1.85×` (+85%)** and missile deception by **`1.20×` (+20%)**, at **`1.85×`** enemy ESM power (**+36%** detection range).

### `SURGE` Thermal Profiles `[Gameplay Estimate]`

| Architecture | Surge Time (0 → 100%) | Cooldown | Overheat Throttle |
| --- | ---: | ---: | ---: |
| **Tube Barrage** | `~30 s` | `~45 s` | **`60%`** |
| **Spot / Deceptive** | `~45 s` | `~35 s` | **`70%`** |
| **GaN Multi-Beam AESA** | `~65 s` | `~22 s` | **`82%`** |

![Jammer Power Split — Wide Coverage vs Focused Band, Surge & EA Mission Mode](images/ew/ew-focused-band-diagram.png)

*Figure 4 — Band power comparison for a 5-band jammer, thermal Surge endurance bars, Pod Strategy buttons, and a live `EA-37B` Compass Call **`EA MISSION MODE`** panel crop.*

---

## What to Expect In-Game

### 1. `EA MISSION MODE` *(Compass Call / C2 Attack Aircraft Only)*
- **`C2 Attack`** *(amber)* — 100% power against enemy command-and-control/datalinks (radar jamming inactive).
- **`Hybrid`** — Splits power between C2 disruption and radar jamming.
- **`Radar EA`** — Standard radar jamming across all bands.
- See [Compass Call C2 Attack](EW-Compass-Call) for full details.

### 2. Pod Strategy *(Airborne Offensive Jammers & Multi-Beam AESA)*
- **`Auto Split`** *(cyan)* — Assigns spare pods or virtual AESA beams to off-axis SAM/FCR threats (up to **3** beams on AESA pods: `100%` / `38%` / `22%` per beam).
- **`Full Corridor`** *(purple)* — Locks every pod/beam onto the primary bearing for max burn-through suppression.
- **`Eco Loiter`** *(teal, aircraft only)* — Throttles jammer to **65%** (`+3%` fuel drag, quieter ESM) for long patrols.

### 3. `Wide Coverage` vs. `Focused Band`
- Click **`Focused Band`** to reveal the 4 **`Priority Band:`** buttons:
  - **`Auto`** — Automatically senses enemy radars painting your package (SAM Fire Control & Seekers first, then Search).
  - **`Search`** — VHF / UHF / L / S early-warning and air-search radars.
  - **`Fire Ctrl`** — C / X ship and SAM fire-control tracking radars.
  - **`Seekers`** — X / Ku / K / Ka active radar missile seekers.
- The 3 live bars (**`Air Search (Low/Mid)`**, **`Fire Control (High)`**, **`Missile Seekers (Ku/X)`**) immediately reflect your split.

### 4. `SURGE` & `Thermal Load`
- Requires an active offensive/universal jam order *(otherwise button reads `SURGE (JAM FIRST)`)*.
- Click **`SURGE: OFF`** → turns amber **`SURGING!`**. Toggle off early before **`Thermal Load`** hits **100%** to avoid the red **`COOLING`** lockout (clears at **35%** heat).

### 5. Live Telemetry & DECM Channels
- **Offensive/Universal jammers** show active pod splits (`Corridor` vs `Auto-Secondary`), **`Active Beams: X/3`** (Multi-Beam AESA), **`Escort Bubble`** range & screened friendlies, **`Active Threat Bands`**, and airborne **`RAT % | Fuel +% | Alt Cool | Bus | Bank`** *(hover for breakdown)*.
- **Defensive ECM units** show deception %, bands, and live **`DECM Channels: X / Y`** saturation.

## In-Game Screenshots

*This chapter includes the live `EA-37B` Compass Call crop inside `Figure 4`. Future update: add a live `Focused Band → Fire Ctrl` + active amber `SURGING!` screenshot.*
<!-- Future screenshot: ew-panel-focused-band-surging.png -->

---

[← Ch. 1 — Radar & Emitters](EW-Panel-Radar-and-Emitters) · [Next: Ch. 3 — Racetrack Orbit & Anchor Modes →](EW-Panel-Racetrack-Orbits) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
