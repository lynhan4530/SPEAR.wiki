# Using the Electronic Warfare Panel & Racetrack Controls

A complete player walkthrough of the **Electronic Warfare** tab (**Radio Routine → Electronic Warfare**), covering every card, button, color cue, **Focused Band** power split, **Pod Strategy**, **Jammer Surge**, **Racetrack Orbit** pattern and anchor workflow, **Shot Caller**, **Counter-ARM**, **Map Layers**, and the **right-click Racetrack menu**.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, electronic warfare controls are barebones: you can toggle a radar or jammer on and off from the unit's **Radio Routine** menu, and issue a generic jam order—that's it. There is no way to:

- Inspect live incoming jamming direction, friendly co-band interference, or datalink disruption in one place.
- Shift radar energy between **Stealth**, **Balanced**, and **Burn-Through**, or steer finite jammer power into a single **Focused Band** (**Search**, **Fire Ctrl**, **Seekers**, or **Auto**).
- Configure multi-aircraft **Racetrack Orbits** (**Tight / Standard / Wide**, **Trail / Counter-Rotate**, **Alt Stagger**, **Standoff**, or **Follow Carrier**) without drawing awkward manual waypoints.
- Coordinate wingmen and escort ships, manage thermal **Surge**, or see tactical radar/jamming geometry directly on the map.

SPEAR's **Electronic Warfare** panel brings all of those controls into one live, unit-specific workspace—plus a quick **Racetrack Orbit ▸** right-click menu on any friendly aircraft.

## How It Works in the Real World

Modern warships and electronic attack aircraft don't have a single "EW ON" switch. Inside a carrier strike group's **Combat Information Center (CIC)** and aboard an `EA-18G` Growler or `EC-130H` Compass Call, EW operators continuously balance four real-world decisions:

1. **Emission Discipline (Who can hear you?):** Shutting down emitters (**EMCON**), spreading energy (**Stealth / LPI**), running normal search (**Balanced**), or dwelling hard into a hostile jamming corridor (**Burn-Through**).
2. **Power & Frequency Allocation (Where do your watts go?):** A jammer has finite transmitter power. Operators choose between **Wide Coverage** across every threat band or **Focused Band** concentration against the most dangerous emitter (such as fire-control radars or incoming missile seekers), and manage **Surge** overdrive before amplifiers overheat.
3. **Orbit Geometry & Speed (Where do you fly?):** Standoff jammers fly oval **racetrack orbits** broadside to the threat so directional antennas stay pointed at the target on the long "hot leg" without rolling the pod behind the fuselage. Two-ship flights use **Counter-Rotate** orbits (one flying east, one west, staggered in altitude) so someone is always on the hot leg while the partner turns, and keep airspeed up to spin ram-air turbine (**RAT**) pods.
4. **Group Coordination (Don't step on your own team):** Ships and aircraft split target bearings and frequency bands to avoid blinding neighboring friendly radars (**backlobe EMI**) while keeping key corridors covered.

## The Math Behind It

Every bar, percentage, and preset inside the EW panel reads directly from SPEAR's live physics engine. *(Calibrated tuning values are marked `[Gameplay Estimate]`.)*

### 1. Jammer Power Split (`Wide Coverage` vs. `Focused Band`)

For a jammer covering `totalActiveBands` frequency bands with `effSim` simultaneous transmitter channels *(scaled up when multiple pods/arrays combine on the same corridor)*:

```math
\text{baseDilution} = \begin{cases}
1.0 & \text{if } \text{effSim} \ge \text{totalActiveBands} \\
\max\!\left(0.35,\ \sqrt{\text{effSim} / \text{totalActiveBands}}\right) & \text{otherwise}
\end{cases}
```

| Mode | Priority Band Power | Other Bands Power | When to Use |
| --- | ---: | ---: | --- |
| **`Wide Coverage`** | `baseDilution` | `baseDilution` | Early standoff screening when multiple unknown radar bands are active |
| **`Focused Band`** | `min(1.0, baseDilution × 2.2)` *(or **100%** in `Auto` when active threat bands ≤ `effSim`)* | `baseDilution × 0.25` | Breaking a stubborn SAM **Fire Ctrl** radar, **Seekers**, or **Search** radar |

### 2. Radar Emission Posture (`Stealth` / `Balanced` / `Burn-Through`)

*(Requires a phased-array PESA/AESA or LPI radar; mechanical dishes lock to `Balanced`.)* `[Gameplay Estimate]`

| Posture | Jammed Corridor Signal | Off-Axis Flank Range | Enemy Passive ESM Power |
| --- | ---: | ---: | ---: |
| **`Stealth`** (`LPI`) | Range `0.78×` (**−22%**) | Range `0.78×` (**−22%**) | `0.30×` (**−70%**) |
| **`Balanced`** | `1.00×` | `1.00×` | `1.00×` |
| **`Burn-Through`** *(PESA)* | `3.0×` power | `0.62×` (**−38%**) | `2.60×` |
| **`Burn-Through`** *(AESA)* | `3.5×` power | `0.78×` (**−22%**) | `1.95×` |
| **`Burn-Through`** *(LPI)* | `3.5×` power | `0.80×` (**−20%**) | `1.60×` |

### 3. Jammer Surge & Thermal Profiles

Clicking **`SURGE`** multiplies active jamming power by **`1.85×` (+85%)** and missile deception by **`1.20×` (+20%)**, at the cost of **`1.85×`** enemy ESM exposure power (**+36%** detection range). When heat hits **100%**, the jammer auto-throttles down until heat falls to **35%** `[Gameplay Estimate]`:

| Architecture | Surge Time (0 → 100%) | Cooldown Time | Overheat Throttle |
| --- | ---: | ---: | ---: |
| **Tube Barrage** | `~30 s` | `~45 s` | **`60%`** |
| **Spot / Deceptive** | `~45 s` | `~35 s` | **`70%`** |
| **GaN Multi-Beam AESA** | `~65 s` | `~22 s` | **`82%`** |

### 4. Racetrack Orbit Presets & Speed

| Preset | Hot Leg × Track Width | Altitude Stagger | Default EW Cruise Speed |
| --- | ---: | ---: | ---: |
| **`Tight 12×4`** | `12 × 4 nmi` | **`±2,000 ft`** per slot when ON | **`≥ 355 kt`** *(100% RAT power)* |
| **`Standard 20×5`** | `20 × 5 nmi` | **`±2,000 ft`** per slot when ON | **`≥ 355 kt`** *(100% RAT power)* |
| **`Wide 35×8`** | `35 × 8 nmi` | **`±2,000 ft`** per slot when ON | **`≥ 355 kt`** *(100% RAT power)* |

- Turning **`Eco`** ON switches EW aircraft to loiter telegraph to save fuel, dropping RAT-powered output below **355 kt** (`0.75×` at `≤ 180 kt` → `0.85×` at `240 kt` → `1.00×` at `≥ 350 kt`).
- Selecting **`Counter-Rotate`** automatically turns **`Alt Stagger`** ON for vertical separation.

### Worked Example — Switching a 5-Band Jammer from `Wide` to `Focused Band`

Suppose an aircraft carries a **1-channel** noise jammer radiating across **5** active radar bands (`totalActiveBands = 5`, `effSim = 1`):

1. **`Wide Coverage`:** $`\text{baseDilution} = \sqrt{1/5} \approx \mathbf{0.447}`$ → roughly **45%** power on **Air Search**, **Fire Control**, and **Missile Seekers** alike.
2. **`Focused Band` → `Fire Ctrl`:**
   - **Fire Control** jumps to $`\min(1.0,\ 0.447 \times 2.2) \approx \mathbf{0.984}`$ (**98%** power — more than double!).
   - **Air Search** and **Missile Seekers** drop to $`0.447 \times 0.25 \approx \mathbf{0.112}`$ (**11%** residual power).
3. **Add `SURGE`:** Pushing **`SURGE`** on top multiplies that **98%** corridor power by **`1.85×`** for up to **45 s** (or **65 s** on a GaN AESA pod) before cooling kicks in.

*(This matches the Fleet Jammer footer summary: ~45% each in **Wide**, ~100% priority / ~11% others in **Focused**.)*

---

## What to Expect In-Game

### How to Open the Panel

1. Select any friendly ship, aircraft, helicopter, or land SAM site.
2. Open **Radio Routine → Electronic Warfare**.
   - *Tip:* If a ship triggers a tight-formation EMI warning, the bottom-right **`EW`** button turns amber (**`EW !`**)—clicking it jumps straight to that ship's **Electronic Warfare** tab.

---

### Panel Layout at a Glance

The panel uses a **4-row layout** (a quick-roster bar, a header strip, a two-column workspace, and a fleet-default footer). Color cues stay consistent across every card:

| Button Color | Meaning |
| --- | --- |
| **Sky Blue (Cyan)** | Selected preset or active mode choice (e.g., `Standard 20×5`, `Follow Carrier`, `Balanced`) |
| **Amber** | Active toggle, armed state, warning, or primary action button (e.g., `Auto-EW: ON`, `Eco`, `EMCON`, `SURGING!`, `✓ Start Orbit`) |
| **Green** | Clear / active healthy status pill (e.g., `SPECTRUM CLEAR`, `ACTIVE · 2 SLOTS`) |
| **Red** | Overheat cooling, incoming jamming badge, danger stop button, or critical bank masking |
| **Purple** | `Focused Band` / `Full Corridor` / active jamming status dot |

---

### Row 0 — Quick-Roster Bar *(Multi-Unit Formations & EW Flights)*

- **On Vessels (Task Group of 2+ ships):** Displays **`<Task Group> · N Ships`** with clickable mini-cards showing each ship's dot (green = clear, red = jammed, amber = EMCON), mode (`EMCON`, `FIXED`, `STEALTH`, `BAL`, `BURN`), and **`A S J`** emitter indicators (Air radar, Surface radar, Jammer). Use the top-right **`Group:`** shortcuts (**`EMCON`**, **`Stealth`**, **`Balanced`**, **`Burn`**) to command the entire task group in one click.
- **On Aircraft / Helicopters:** Displays **`Airborne EW Quick-Roster · N Offensive EW`** so you can jump straight between Growlers, Prowlers, or Compass Call aircraft and see their live **`JAM` / `ECO` / `CORR` / `EMCON` / `STBY`** state and airspeed (**`kt`**).

---

### Row 1 — Header Strip & Pop-Out Tools

- **Left side:** Unit name, hardware badge (**Primary Radar · ECCM Tier · `2D Fan` or `3D Pencil` angle**), and the **Policy** row:
  - **`Policy:` badge** — Shows whether this unit follows Fleet Default, a custom override, or `Auto-EW Crew`.
  - **`Reset to Fleet Policy`** — Clears custom overrides and crew locks on this unit.
  - **`Auto-EW: OFF / ON`**, **`Apply Grp`**, **`Unlock`** *(shown on eligible player units)* — Toggles human-paced [Auto-EW Crew](EW-Auto-EW-Crew), copies the setting to eligible formation mates, or releases manual control locks.
- **Right side:**
  - **`3D Profile`** — Pops out the side-view elevation window showing vertical beam shape, active beams/jammers, Escort Bubble, and overhead **Cone of Silence**.
  - **`ELINT`** — Opens the live [ELINT & Passive ESM](EW-ELINT-and-ESM) intercept journal (`Live`, `History`, `All`, pins, labels, and notes).
  - **`Map Overlay: ON / OFF`** — Master switch for tactical map EW drawings (same as **`Alt+E`** or the bottom-right **`EW`** button).

---

### Row 2, Left Column — Sensors, Posture, Spectrum & Doctrine

1. **`EMITTER POWER`**
   - Group toggles: **`EMCON`** (silences all radars and jammers), **`Air: ON/OFF`**, **`Surf: ON/OFF`**, and—on relay-capable platforms—**`Relay: ON (links/max)`** (works even while radar-silent; clicking `EMCON` mutes Relay too; see [Comms Relay](EW-Comms-Relay)).
   - **Individual Emitter Chips** underneath let you switch each exact radar (**`Air`** / **`Surf`**) or jammer (**`OECM`**, **`SSJ/DECM`**, **`DECM`**) ON or OFF independently.
2. **`RADAR EMISSION POSTURE`**
   - Choose **`Stealth`**, **`Balanced`**, or **`Burn-Through`** (phased arrays only). Note: on fighters sharing a single electrical bus with an active jammer, **`Burn-Through`** locks out until you turn the nose radar off (**Quiet Jamming**) or stop jamming.
3. **`Live Radar & Signature Impact`**
   - Three live bars reacting immediately to posture changes: **`Jammed Corridor Detection`**, **`Off-Axis Flank Search`**, and **`Enemy Passive ESM Risk`**.
4. **`Incoming Spectrum Picture`**
   - Live status badge (**`SPECTRUM CLEAR`**, **`JAMMED @ BBB°`**, or **`EMI @ BBB°`**).
   - Displays hostile jamming bearing and range loss (including **`Sea-Level Look-Under`** verdict when an airborne jammer is elevated `≥ 3°`), **Friendly Interference**, and **`Datalink / CEC`** status—**hover over `Datalink / CEC`** to see per-peer **Direct Clear**, **Relayed (1-Hop)**, and **Disrupted** lists!
   - When under enemy [Compass Call](EW-Compass-Call) attack, an extra C2 disruption pill appears below it.
5. **`Passive intercepts`**
   - Shows receiver tier, lowest look-through, and up to **4** platform groups (live first).
   - **`Look-through`** toggles between **Continuous** (uninterrupted jamming) and **Auto** (briefly pauses jamming to listen).
   - **`Intercept details`** expands individual emitters and observation progress percentages.
6. **Conditional Doctrine Cards** *(appear automatically on matching units)*
   - **`RACETRACK ORBIT`** *(left column on offensive EW aircraft; right column on other player aircraft)* — Explained in full below.
   - **`COOPERATIVE SHOT CALLER`** *(eligible EW flights & ship groups)* — Top-right **`Coord: ON/OFF`** toggle, live group roster showing assigned roles (`Lead`, `Flank Cover`, `Band Split`, `Outer Picket`, `Close Escort`) and any `▲ Tight Backlobe EMI` warnings, plus **`Return Unit to Auto`** and **`Return Group to Auto`** buttons to clear `[MANUAL]` overrides.
   - **`COUNTER-ARM DOCTRINE`** *(land SAM sites & ground radars)* — **`Off`**, **`Auto-Shutoff`**, or **`Blinking`** (2-site alternation with partners `0.25–8 nmi` apart), plus **`Apply Nearby`** when allied sites are in range. See [Counter-ARM](EW-Counter-ARM).

---

### Row 2, Right Column — Jammer Power Split & Map Layers

1. **`JAMMER POWER SPLIT`** *(badge shows `Standoff`, `Self-Screen`, `Defensive ECM`, or `ESM Only`)*
   - **`EA MISSION MODE`** *(Compass Call / C2 Attack aircraft only)*: **`C2 Attack`**, **`Hybrid`**, or **`Radar EA`**.
   - **Pod Strategy** *(offensive/universal airborne jammers & Multi-Beam AESA)*:
     - **`Auto Split`** — Sends spare pods or virtual AESA beams to off-axis SAM/FCR threats while holding the primary corridor.
     - **`Full Corridor`** — Locks every pod and beam onto the primary threat bearing for peak burn-through suppression.
     - **`Eco Loiter`** *(aircraft only)* — Throttles jammer output to **65%** (`+3%` fuel drag, quieter ESM) for long patrols.
   - **Band Mode (`Wide Coverage` vs. `Focused Band`):**
     - Click **`Wide Coverage`** to divide transmitter power evenly across all bands.
     - Click **`Focused Band`** to reveal the **`Priority Band:`** row:
       - **`Auto`** — Automatically senses live enemy radar bands painting your package (SAM Fire Control & Seekers first, then Search) and splits multi-pod capacity across them.
       - **`Search`** — VHF / UHF / L / S early-warning and air-search radars.
       - **`Fire Ctrl`** — C / X ship and SAM fire-control tracking radars.
       - **`Seekers`** — X / Ku / K / Ka active radar missile seekers.
   - **3 Live Band Power Bars:** **`Air Search (Low/Mid)`**, **`Fire Control (High)`**, and **`Missile Seekers (Ku/X)`** show exact real-time output as you switch modes.
   - **`SURGE` & `Thermal Load`:** Click **`SURGE: OFF`** while actively jamming to turn it amber (**`SURGING!`**). Watch the **`Thermal Load`** bar fill toward **100%**, or toggle it off early to avoid the red **`COOLING`** lockout.
   - **Live Telemetry** *(offensive/universal jammers)*: Active pod split (`Corridor` vs `Auto-Secondary`), **`Active Beams: X/3`** on Multi-Beam AESA pods, **`Escort Bubble`** range & screened friendly count, **`Active Threat Bands`**, and airborne **`RAT % | Fuel +% | Alt Cool | Bus | Bank`** readout *(hover for full explanation)*.
   - **DECM Status** *(defensive ECM units)*: Auto-trigger deception chance, bands, and live **`DECM Channels: X / Y`** saturation readout.
2. **`TACTICAL MAP LAYERS`**
   - 4 toggle checkboxes: **`Effective Radar Coverage`**, **`Enemy ESM Exposure Ring`**, **`Active Jammer Beams & Halo`**, and **`Escort Cover Bubbles`**.
   - **`Map Overlay Scope:`** **`Ship`** *(selected unit only)*, **`Group`** *(entire task group)*, or **`Fleet`** *(up to 16 friendly units)*.

---

### Row 3 — Docked Fleet Default Footer

Sets the baseline policy for every friendly unit that does **not** have a custom override:
- **`Fleet Default:`** **`Stealth`** · **`Balanced`** · **`Burn-Through`**
- **`Fleet Jammer:`** **`Wide`** · **`Focused`**

---

### How to Use `RACETRACK ORBIT` (Step-by-Step)

You can configure Racetrack Orbits from **either** the **`RACETRACK ORBIT`** card inside the EW panel **or** by **right-clicking any friendly aircraft → `Racetrack Orbit ▸`**. Both stay completely synced.

#### Top Status Pill
- **`STANDBY`** — Inactive; aircraft follows normal waypoints.
- **`ARMED · LAST WP`** — Will automatically enter the racetrack once it reaches its final waypoint *(auto-armed for eligible offensive EW aircraft)*.
- **`ACTIVE · N SLOTS`** — Currently orbiting with `N` aircraft phased around the pattern.
- **`PICKING MAP`** — Waiting for your left-click on the tactical map (`Right-Click` or `Esc` cancels).

#### 1. Choose Orbit Size
- **`Tight 12×4`** — Short corridor or tight standoff near threats.
- **`Standard 20×5`** — Best default for EW jamming and patrol orbits.
- **`Wide 35×8`** — High-speed CAP, AEW, or wide tanker tracks.

#### 2. Choose Track Pattern & Toggles
- **`Trail`** — All aircraft in the flight fly the **same direction**, spaced evenly around the oval.
- **`Counter-Rotate`** — Alternating aircraft fly **opposite directions** so one jet is always flying straight down the hot leg while the other reverses turn. *(Automatically enables **`Alt Stagger`**.)*
- **`Alt Stagger`** *(amber = ON)* — Separates elements vertically by **`±2,000 ft`** steps to prevent stacking.
- **`Last WP`** *(amber = ON)* — Automatically enters the orbit at the end of the flight's waypoint route.
- **`Eco`** *(amber = ON, offensive EW aircraft only)* — Drops to loiter speed to conserve fuel (reduces RAT pod output below `355 kt`). Leave **OFF** during combat for full `≥ 355 kt` power.

#### 3. Choose Anchor Mode *(sub-controls change automatically)*
- **`Fixed Map`** — Locks the orbit to a static point. Click **`Place & Aim on Map (2-Click)`**:
  - *Click 1/2:* Left-click the orbit **center** on the map *(shows jammer/radar reach ring)*.
  - *Click 2/2:* Left-click the **direction to face** *(`Right-Click`/`Esc` on Click 2 keeps **`Auto`** heading)*.
- **`Standoff`** — Automatically places the orbit behind a chosen target facing it:
  - Pick **`Range (nm):` `40` | `60` | `80` | `100` | `120`**.
  - Click **`Pick Target / Point on Map`**, then left-click an enemy contact or map point. *(Changing range live-shifts an active standoff orbit.)*
- **`Follow Carrier`** — Tethers the orbit to your Carrier/Flagship so it moves automatically with the fleet:
  - Pick station: **`Ahead`**, **`Port`**, **`Stbd`**, or **`Keep Offset`**.
  - Pick **`Dist (nm):` `15` | `25` | `40` | `60` | `80`** *(hidden for `Keep Offset`)*.
  - *Tip:* If you have multiple carriers or task groups, **right-click the aircraft → `Racetrack Orbit ▸` → `Anchor Mode ▸`** to pick a **specific ship by name**.

#### 4. Trim Heading (`Hdg:`) & Commit
- **`-15°`** / **`+15°`** — Rotate the hot leg counter-clockwise or clockwise in 15° steps.
- **`Auto`** — Aligns the hot leg broadside to the nearest threat or carrier course.
- **`Face Pt`** — Click any map point to aim the hot leg directly at it.
- **`✓ Start Orbit`** / **`✓ Apply`** — Immediately routes the flight onto the racetrack (or refreshes an active orbit with new settings).
- **`✕ Stop`** / **`✕ Cancel Pick`** — Exits and disarms the orbit (or cancels an active map-click pick).

## In-Game Screenshots

> **[Screenshot Placeholder]** *Full Electronic Warfare tab on a flagship (`Task Group` quick-roster across the top, `EMITTER POWER`, `RADAR EMISSION POSTURE`, `Incoming Spectrum Picture` with `Datalink / CEC` tooltip, `JAMMER POWER SPLIT` with `Focused Band` open, and `TACTICAL MAP LAYERS`).*
<!-- Future screenshot: ew-panel-ship-overview.png -->

> **[Screenshot Placeholder]** *Electronic Warfare tab on a two-ship `EA-18G` Growler flight showing the `Airborne EW Quick-Roster`, `RACETRACK ORBIT` set to `Standard 20×5` + `Counter-Rotate` + `Standoff 60 nm`, `Auto Split` pod strategy, `RAT`/`Bank` telemetry, and `COOPERATIVE SHOT CALLER`.*
<!-- Future screenshot: ew-panel-aircraft-racetrack-focus-band.png -->

> **[Screenshot Placeholder]** *Right-click aircraft context menu expanded to `Racetrack Orbit ▸` showing `Place & Aim on Map (2-Click)`, `Standoff Orbit from Point`, and named `Follow <Ship>` options.*
<!-- Future screenshot: ew-racetrack-context-menu.png -->

## Further Details

### Quick Tactical Recipes

- **Standoff Strike Escort (2× `EA-18G`):** Select flight → EW tab → **`RACETRACK ORBIT`**: **`Standard 20×5`** → **`Counter-Rotate`** *(auto-staggers `±2,000 ft`)* → **`Standoff`** **`60`** or **`80 nm`** → **`Pick Target / Point on Map`** → **`✓ Start Orbit`**. Leave **`Eco`** OFF so RAT pods hold `≥ 355 kt`. Under **`JAMMER POWER SPLIT`**, choose **`Auto Split`** + **`Focused Band`** → **`Auto`** (or **`Fire Ctrl`** when suppressing SAMs).
- **Carrier Group Sneak & Peek:** Click **`Group: Stealth`** in the Task Group roster to cut enemy passive ESM detection power by **70%**, keep **`Map Overlay Scope: Group`** ON, and only flip the picket ship to **`Burn-Through`** when jamming appears.
- **Incoming Sea-Skimming Salvo:** Switch escort jammers to **`Focused Band` → `Seekers`**, hit **`SURGE`** once missiles enter terminal range, and watch the red/amber **`Thermal Load`** bar so you can toggle off cleanly before **`COOLING`** hits.
- **No-Micromanagement Default:** Click **`Auto-EW: ON`** and **`Apply Grp`** on the flagship; you can still click any individual button (`Burn-Through`, `Focused Band`, `SURGE`) at any time and only that single control locks to manual until you press **`Unlock`**.

### Troubleshooting & Quick Notes

- **Can't click `Stealth` or `Burn-Through`?** Mechanical rotating dishes cannot electronically steer beams, so only PESA, AESA, and LPI radars unlock those buttons. On fighters, **`Burn-Through`** also locks out if an active jammer shares the electrical bus—silence the nose radar or jammer first.
- **`SURGE` button says `SURGE (JAM FIRST)`:** You must have an active offensive/universal jam order running before overdrive can engage.
- **`RACETRACK ORBIT` panel isn't visible?** The card only appears on **player-owned aircraft** when Racetrack Orbits are enabled in `BepInEx/config/com.spear.seapower.cfg`.
- **Two-Click / Map-Pick stuck?** Right-click anywhere on the map, press **`Esc`**, or click **`✕ Cancel Pick`** in the Racetrack card.
- **Playing with DCM / Pacific 2027?** For DCM-managed jammers, SPEAR automatically yields racetrack entry and macro ON/OFF positioning to DCM while keeping all power-split, Surge, C2, and ELINT physics active.

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
