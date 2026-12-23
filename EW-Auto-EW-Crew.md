# Auto-EW Crew & AI EW Doctrine

Lets player fleets opt into—and runs automatically on eligible enemy AI units—a human-paced Combat Information Center (CIC) crew that adjusts radar postures, jammer focus bands, airborne pods, Quiet Jamming, and thermal-safe Jammer Surge with instant manual overrides.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, neither player automation nor AI doctrine adapts electronic warfare mid-battle. Managing radar postures, band focus, nose-radar silence, and thermal Surge across a 30-unit carrier strike group becomes exhausting micromanagement—while enemy warships and EW aircraft passively sit on static defaults even as sea-skimming missiles close in or pods overheat.

**Auto-EW Crew** puts both sides on the **exact same realistic, crew-paced rules** with zero hidden peeking and instant per-control player lockouts.

## How It Works in the Real World

A real warship's **Electronic Warfare Supervisor** in CIC doesn't flip switches at millisecond computer speeds—and doesn't ignore obvious threats either. Crews review the spectrum picture on a steady **routine cadence**, while keeping a faster **urgent safety loop** reserved for sudden crises (an inbound ARM while screaming in Burn-Through, a missile salvo inside terminal range, or a jamming pod about to melt).

Experienced crews react more than twice as fast as raw recruits. And if an enemy **Compass Call** aircraft jams the task group's voice and data circuits, that human decision loop visibly slows down just like the ship's native weapon reaction times.

Crucially, crews only touch hardware their platform actually carries, obey strict **EMCON** above all else, and defer immediately whenever the commanding officer grabs a specific switch.

## The Math Behind It

### 1. Human-Paced Review Cadence

Every crew scales its review interval by **Crew Skill Tier** (`0 = Green`, `1 = Trained`, `2 = Seasoned`, `3 = Veterans`, `4 = Ultra`) and any active C2/OODA reaction **`Delay`** multiplier *(Gameplay Estimate)*:

```math
\text{Normal Review (s)} = (30 - 4 \times \text{tier} \pm 1.5) \times \text{Delay}
```

```math
\text{Urgent Safety Loop (s)} = (8 - \text{tier}) \times \text{Delay}
```

| Crew Skill (`tier`) | Routine CIC Review *(no C2 jam)* | Urgent Safety Reaction *(no C2 jam)* |
| --- | ---: | ---: |
| **Green** (`0`) | **`~30 s`** *(28.5–31.5 s)* | **`8 s`** |
| **Trained** (`1`) | **`~26 s`** *(24.5–27.5 s)* | **`7 s`** |
| **Seasoned** (`2`) | **`~22 s`** *(20.5–23.5 s)* | **`6 s`** |
| **Veterans** (`3`) | **`~18 s`** *(16.5–19.5 s)* | **`5 s`** |
| **Ultra** (`4`) | **`~14 s`** *(12.5–15.5 s)* | **`4 s`** |

### 2. Decision Thresholds Across the Four Controls

| Control Area | Eligible Platforms | Trigger Thresholds *(Gameplay Estimate)* |
| --- | --- | --- |
| **Radar Emission Posture** | PESA, AESA, or LPI radars | **`Stealth` / `LPI`** when clear → **`Balanced`** on contact/RWR → **`Burn-Through`** at **`≥ 25%`** jamming loss. Steps back down to **`Balanced`** on inbound ARM or hostile contact **`≥ 45°`** off-axis. |
| **Focus Band & Mode** | Warships with noise jammers (incl. `SLQ-32(V)3`) & EW aircraft | **`Wide / Auto`** at standoff → **`Spot / Fire Control`** vs. tracking radars → **`Spot / Seekers`** at **`≤ 25 nmi`** RF missile range. Yields to **Shot Caller** unless salvo closes **`≤ 12 nmi`**. |
| **Airborne Pods & Quiet Jamming** | Offensive EW aircraft (`EA-6B`, `EA-18G`, etc.) | **`Eco Loiter`** when idle → **`Auto Split`** multi-bearing → **`Full Corridor`** screening strikers. Silences nose radar (**`Quiet Jamming`**) when jamming **`> 15 nmi`** from hostile aircraft; restores only what it silenced. |
| **Thermal-Safe Jammer Surge** | Actively radiating offensive/universal jammers | Triggers **`Jammer Surge`** (**+85%** power) for RF salvos **`≤ 25 nmi`** or SAM/AEGIS escort inside **`55 nmi`** when heat **`≤ 40%`**. Cuts off early at **`85%`** heat (avoiding the overheat lockout). |

### Worked Example — `Veterans` Destroyer Under `Heavy` C2 Jamming

Suppose a **`Veterans`** (`tier = 3`) Aegis destroyer is taking **Compass Call** jamming that stretches its reaction `Delay` to **`1.5×`**:

1. **Routine review:** $(30 - 4 \times 3) \times 1.5 = 18 \times 1.5 = \mathbf{27\text{ s}}$ *(±2.25 s jitter)* instead of the normal `18 s`.
2. **Urgent loop:** $(8 - 3) \times 1.5 = 5 \times 1.5 = \mathbf{7.5\text{ s}}$ instead of `5 s`.
3. **In-fight decisions:** When an enemy standoff jammer hits **`30%`** loss (`≥ 25%`), the crew shifts to **`Burn-Through`** on its next review. When a sea-skimming missile salvo closes to **`20 nmi`** (`≤ 25 nmi`), the crew shifts to **`Spot / Seekers`**—and fires **`Jammer Surge`** if heat is **`≤ 40%`**, cutting off automatically at **`85%`**.

## What to Expect In-Game

- **Delegate busywork without losing control:** Click **`Auto-EW: ON`** and **`Apply Grp`** on your escort screen or EW flight. Need your flagship forced into **`Burn-Through`** anyway? Click **`Burn-Through`** once—only **Radar Posture** locks to manual while the crew keeps managing Focus Band and Surge.
- **Strict fog-of-war & precedence:** Both player and AI crews use only their taskforce's live plot, RWR/ESM warnings, and observable kinematics (dropping to local-plot-only under Severe C2 disruption). Strict **`EMCON`** and land **Counter-ARM** dark/blink/warm-up phases always override Auto-EW Crew.
- **Pure C2 platforms stay specialized:** Dedicated **Compass Call** aircraft never let Auto-EW overwrite their comms-attack bands.
- **Exact UI labels & controls:**
  - Select an eligible friendly unit → **Radio Routine → Electronic Warfare** → top **Policy** row beside **`Reset to Fleet Policy`**:
    - **`Auto-EW: OFF / ON`** *(player default: `OFF`)* — Turns amber when active and displays the **`Crew`** badge. Hover for live countdown, last action, **`C2 disruption slows decisions`** notice, and locked controls.
    - **`Apply Grp`** — Copies `ON`/`OFF` to all eligible friendly units in that formation (skipping ineligible legacy ships without PESA/AESA radars or noise jammers).
    - **`Unlock`** — Clears manual locks so the crew resumes full control on its next review (`Reset to Fleet Policy` or cycling `OFF → ON` also clears locks).
  - Diagnostics: **`Ctrl+Shift+F12`** (or **`F10 → Dynamic EW`**) shows live Auto-EW counters, countdown, C2 slowdown state, locks, and last action.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`, under **`[EW.AutoEwCrew]`**):
  - `EnableAutoEwCrew` *(default `true`)* — Master switch for player and AI Auto-EW Crew.
  - `EnableAiAutoEwCrew` *(default `true`)* — Runs human-paced EW doctrine on eligible non-player units (if off, AI stays on a clean `Balanced / Wide / Auto` baseline).

## In-Game Screenshots

> **[Screenshot Placeholder]** *Electronic Warfare panel top Policy bar showing `Policy: Crew`, amber `Auto-EW: ON`, `Apply Grp`, `Unlock`, and the hover tooltip displaying the next CIC review countdown and a locked `Radar Posture` control.*
<!-- Future screenshot: ew-auto-ew-crew-policy-bar.png -->

> **[Screenshot Placeholder]** *`Ctrl+Shift+F12` Dynamic EW Diagnostics window displaying live Auto-EW review timers, `C2 disruption slows decisions` state, and last action taken.*
<!-- Future screenshot: ew-auto-ew-diagnostics.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/EPIC_2_AUTO_EW_CREW.md)
