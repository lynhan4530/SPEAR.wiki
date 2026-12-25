# Terminal Missile Defense, Escorts & Jammer Surge

Replaces vanilla *Sea Power*'s abrupt 3 nmi missile ocean-dive roll with continuous burn-through, wide-miss seduction, unified jammer + chaff defense, escort cover bubbles, thermal Jammer Surge, and multi-salvo channel saturation.

## Why This Exists (What Vanilla *Sea Power* Does)

Terminal radar-missile defense in vanilla *Sea Power* feels all-or-nothing:

- **Hard `3.0 nmi` RNG cliff:** When a radar-guided missile crosses `3.0 nmi`, vanilla rolls a single dice check—either the missile dives straight down to **`−10 m`** into the ocean, or it ignores the jammer permanently all the way to impact.
- **Unused escort bubbles & single-channel cap:** The vanilla `CoverRange` property goes unused, and ships only track a single jamming channel without modeling salvo saturation.
- **No jammer + chaff synergy:** Active ECM and chaff clouds never combine their seduction physics against the same seeker gate.
- **Flat missile resistance:** **63 missiles** missing explicit values default to `AntiJammerBonus = 1.0`, blunting the gap between 1960s conical-scan seekers and modern imaging AESA seekers.

## How It Works in the Real World

When a hostile radar missile enters its terminal run, a ship's defensive jammer (**DECM**) tries to break lock using **RGPO / VGPO** (range-gate and velocity-gate pull-off) or **Cross-Eye** phase deception. Rather than teleporting the missile into the sea, these techniques smoothly drag the seeker's tracking window off the hull so the missile streaks safely past by a couple hundred meters—a **wide miss**.

Pairing ECM with **physical chaff** compounds the trick. Noise jamming masks the ship's true echo while gate pull-off walks the seeker straight onto the brighter chaff cloud sitting nearby. Meanwhile, if the missile switches to **Home-on-Jam (HOJ)**, it homes passively onto the jammer's messy angle—jittering wildly instead of flying a surgical intercept.

Defending a **formation** adds two more constraints. An escort jammer casts a protective cover bubble over nearby consorts, stronger at the center and fading toward the edge. And every jammer has finite **channels and thermal limits**: firing **Jammer Surge** boosts output briefly during a crisis before forcing a cooldown, while a huge coordinated missile salvo divides the ship's channels across too many inbound threats at once.

## The Math Behind It

### 1. Seeker ECCM Tiers

Each active RF missile seeker falls into one of four calibrated tiers *(Gameplay Estimate)*:

| Seeker Tier | Anti-Jam Bonus (`AJB`) | Deception Resistance | Burn-Through Mult | Chaff Susceptibility | HOJ Jitter |
| --- | ---: | ---: | ---: | ---: | ---: |
| **Conical Scan** | `0.00` | `0.10` | `0.75×` | `1.35×` | `2.20°` |
| **Early Monopulse** | `0.20` | `0.32` | `1.00×` | `1.00×` | `1.65°` |
| **Modern Monopulse** | `0.45` | `0.62` | `1.35×` | `0.65×` | `1.20°` |
| **AESA Imaging** | `0.72` | `0.84` | `1.75×` | `0.38×` | `0.85°` |

### 2. Soft-Kill Envelope & Solo Odds

- **Active envelope:** Starts at **4.8 nmi** for ships (**4.0 nmi** for aircraft).
- **Burn-through floor:** **0.35 nmi** standard (**0.245 nmi** for AESA jammers).
- **Wide-miss deflection:** **215–440 m** miss distance on ships (**115–320 m** on aircraft) with no magic loop-back re-attacks, distributed across both flanks with natural per-missile spread (`0.85×–1.35×`) and range-scaled pull duration (`3.2 s` outside `2.2 nmi`, `1.4 s` close-in).
- **Passive HOJ isolation & surface wander:** Dual-mode anti-ship missiles homing passively on a jammer pause active-radar gate pull-off until burn-through and ride the jammer bearing smoothly (surface lateral wander `0.18 rad/s`) instead of S-turning outside their turning radius.
- **Defensive EMCON shutoff delay:** After the last inbound threat clears, defensive ECM stays energized for **6.0 s** before cleanly shutting down.
- **Solo soft-kill benchmarks** *(4.8 nmi, no chaff, **Gameplay Estimate**)*:

| Ship Jammer | vs. Styx | vs. Exocet | vs. Harpoon | vs. SS-N-22 | vs. YJ-12 | vs. LRASM | vs. YJ-21 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **`AN/SLQ-32`** | ~74% | ~41–43% | ~20% | ~8% | — | ~11% | ~2% |
| **`SLQ-32(V)7` (DRFM)** | — | — | ~46% | — | ~20–25% | ~29–31% | ~5–8% |

### 3. Unified Jammer + Chaff Seduction & HOJ

DynamicEW couples directly with **[Seeker — Physical Chaff](Seeker-Physical-Chaff)** so active ECM and chaff blooms share one physical energy model:

- **Pull floor (by seeker tier):** `0.35` (Conical Scan) / `0.26` (Early Monopulse) / `0.16` (Modern Monopulse) / `0.08` (AESA Imaging).
- **Ship skin-return reduction:**

```math
\text{skinReturn} = \max\!\big(0.30, (1 - 0.35 \times \text{noise}) \times (1 - 0.40 \times \text{pull})\big)
```

- **HOJ angular wander:** **2.5°–11.5°** jitter depending on tier, reducing air-to-air / missile hit retention to **18% / 25% / 35% / 45%** *(Conical → AESA Imaging, **Gameplay Estimate**)*.

### 4. Escort Cover Bubbles, Jammer Surge & Channel Saturation

- **Escort bubble:** `3–20 nmi` radius (**6 nmi** default; **1.2 nmi** tight inner core). Protection falls smoothly with distance `d` inside the bubble:

```math
\text{coupling} = \left(1 - \left(\frac{d}{\text{cover}}\right)^2\right)^{0.75}
```

- **Jammer Surge:** Grants **+85%** jam/ESM power and **+20%** deception effectiveness while heating up. Cool-clear resumes once heat drops to **≤ 35%**.

| Jammer Architecture | Surge Duration (Run) | Overheat Cooldown | Simultaneous DECM Channels |
| --- | ---: | ---: | ---: |
| **Barrage** | 30 s | 45 s | **1** |
| **Spot / Deceptive** | 45 s | 35 s | **2** |
| **AESA** | 65 s | 22 s | **4–6** |

- **Salvo saturation factor:** $`\min(1, \text{channels} / \text{missiles})`$ (tracks massed saturation raids well past 16 missiles without capping; modern suites like Type 055's `RJZ-XXX_DECM` model 6 simultaneous Multi-Beam AESA channels).

### Worked Example — 8-Missile Salvo vs. a 2-Channel Ship

Suppose a destroyer armed with a **2-channel** Spot/Deceptive jammer faces a single inbound missile versus an **8-missile** synchronized salvo:

1. **1-missile attack:** $`\min(1, 2 / 1) = \mathbf{1.00\times}`$ — the jammer devotes full per-channel energy to defeating that seeker.
2. **8-missile salvo:** $`\min(1, 2 / 8) = \mathbf{0.25\times}`$ — each missile receives only **25%** of the jammer's full per-target power!
3. **Adding an escort at `d = 3.0 nmi` (`cover = 6.0 nmi`):** Coupling is $\big(1 - (3/6)^2\big)^{0.75} = (0.75)^{0.75} \approx \mathbf{0.806}$, restoring a healthy chunk of screening energy—while at `d = 5.5 nmi`, coupling drops to **0.253**.

## What to Expect In-Game

- **No more sudden ocean dives:** Jammed missiles visibly drift wide by hundreds of meters past your ship or miss aircraft cleanly, rewarding smart positioning and timely chaff launches.
- **Massed salvos matter:** Modern attackers overwhelm single defenders with 6–12 missile salvos because legacy and mid-era jammers run out of DECM channels.
- **Combined-arms defense pays off:** Pair ECM with **chaff blooms** (lowering effective ship skin return to as little as **39%** under maximum noise + pull) and keep escorts close inside the **6 nmi** bubble rather than scattered wide.
- **Watch the thermal bar:** Clicking **Jammer Surge** in **Radio Routine → Electronic Warfare** buys **30–65 s** of heavy output during the crunch, then forces a **22–45 s** cooldown. (Or enable **`Auto-EW: ON`** to let your crew cut Surge automatically at 85% heat.)
- **Exact controls:** Open **Radio Routine → Electronic Warfare** for Surge and defensive status; toggle **`Alt+E`** (or bottom-right **`EW`**) to visualize escort bubbles on the map; press **`Ctrl+Shift+F12`** (`F10 → Dynamic EW`) for live diagnostics.
- **Honest scope limit:** Jamming alone will barely scratch hypersonic/imaging threats like **YJ-21** (**~2–8%** solo soft-kill); save hard-kill SAMs, CIWS, and chaff for top-tier seekers.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Sea-skimming anti-ship missile missing a frigate cleanly off the beam by ~300 m after DECM + chaff seduction, with the defensive ECM status active in the Electronic Warfare panel.*
<!-- Future screenshot: ew-terminal-wide-miss-chaff.png -->

> **[Screenshot Placeholder]** *Tactical map `EW` overlay (`Alt+E`) showing a 6 nmi escort jammer cover bubble screening a strike flight, plus the Jammer Surge thermal gauge during an active burst.*
<!-- Future screenshot: ew-escort-bubble-and-surge.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Seeker — Physical Chaff](Seeker-Physical-Chaff) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/Standalone/Task/PHASE_2_Terminal_Missile_Defense_And_Chaff.md)
