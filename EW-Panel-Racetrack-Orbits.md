# EW Panel Ch. 3 — Racetrack Orbit Patterns & Anchor Modes

Complete step-by-step visual guide to configuring automated **`ORBIT`** patrols from **either** the dedicated right-edge **`ORBIT`** rail tab (available on **all** player aircraft without opening **`EW`**) **or** the streamlined **right-click `Racetrack Orbit ▸`** aircraft menu.

*← [Ch. 2 — Focused Band & Surge](EW-Panel-Focused-Band-and-Surge) · [EW Panel User Manual](EW-Panel-Guide)*

---

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* has no automated oval racetrack holding pattern—players have to draw multi-point loops by hand, with no altitude stagger for two-ship flights, no carrier-tethered escort orbit, and no automatic broadside alignment against threats.

## How It Works in the Real World

Real electronic attack, AEW, and CAP aircraft (`EA-6B`, `EA-18G`, `EA-37B`, `E-2C`, `F-14A`) fly elongated **racetracks** broadside to the threat axis or ahead of the carrier:
- On the long straight **hot leg**, the aircraft flies wings-level so pods and radars stay unmasked and radiate cleanly down the corridor.
- On turns past **35° bank**, an aircraft's wing/fuselage shadows its external pod. Two-ship flights fix that blind gap by flying **`COUNTER`** (opposite directions, staggered **`±2,000 ft`** in altitude) so one jet is always flying straight on the hot leg while the other reverses.
- External **Ram-Air Turbine (RAT)** pods also depend on airflow, so EW racetracks automatically hold **`≥ 355 kt`** unless you enable **`ECO`**.

## The Math Behind It

*(Calibrated tuning values marked `[Gameplay Estimate]`.)*

| Preset | Hot Leg × Track Width | Altitude Stagger | Default EW Cruise Speed |
| --- | ---: | ---: | ---: |
| **`12×4`** *(Tight)* | `12 × 4 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |
| **`20×5`** *(Standard)* | `20 × 5 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |
| **`35×8`** *(Wide)* | `35 × 8 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |

- **RAT airspeed curve (external pods):** `≤ 180 kt` → **`0.75×`**, `240 kt` → **`0.85×`**, `≥ 350 kt` → **`1.00×`**. *(Internal-generator jets like `EA-37B` stay `1.00×` at any speed.)*
- **Bank masking (`> 35°` roll):** Standard single/asymmetric pod **`−6 dB` at 60° → `−12 dB` at 85°+**; dual-pod AESA **`−3 dB` → `−6 dB`**.

![Racetrack Orbit Drawer — EA-6B VAQ-138 Active with ECO](images/ew/ew-drawer-orbit-ew.png)

*Figure 5 — Live **`ORBIT`** drawer on `VAQ-138` Prowler (`ACTIVE · 1`, showing **`ECO`** option for EW aircraft).*

![Racetrack Orbit Drawer — E-2C VAW-112 Non-EW Aircraft](images/ew/ew-drawer-orbit-aew.png)

*Figure 6 — Live **`ORBIT`** drawer on `E-2C VAW-112` (non-EW aircraft — **`ECO`** hides automatically, giving **`ALT±`** and **`WP`** a clean 50/50 row without ever opening **`EW`**).*

![Racetrack Orbit Patterns — Trail vs Counter-Rotate, Alt Stagger & Size Presets](images/ew/ew-racetrack-patterns.png)

*Figure 7 — **`Trail`** vs. **`Counter-Rotate`** (with side-view `±2,000 ft` **`Alt Stagger`**), relative size presets, **`RAT` / `Eco`** speed thresholds, and turn bank masking.*

---

## Anchor Modes (3 Ways to Place the Orbit)

![Racetrack Anchor Modes — Fixed Map, Standoff & Follow Carrier](images/ew/ew-racetrack-anchors.png)

*Figure 8 — Exact click sequence for all 3 anchor modes: **① `MAP` (2-Click)**, **② `STANDOFF` (1-Click Target)**, and **③ `CV` (Follow Carrier / Flagship)**.*

---

## What to Expect In-Game

### Opening the `ORBIT` Drawer
- Click **`ORBIT`** on the right-edge rail whenever any player aircraft is selected *(you never need to open **`EW`**)*.
- Click **`POP OUT`** to float **`ORBIT`** as a draggable, resizable *Sea Power* window, or **`DOCK`** to return it to the rail.
- Status badge (top-right): **`STANDBY`**, **`ARMED · WP`**, **`ACTIVE · N`**, or **`PICKING`**.

### Step-by-Step Controls
1. **Top Action Bar:** **`PLACE & AIM`** (2-click map placement), **`START`** / **`ACTIVE`** (green when orbiting), and **`⏻`** cancel.
2. **Anchor (`ANCHOR`):**
   - **`MAP`** — Fixed map point placed with **`PLACE & AIM`** (*Click 1:* center + reach ring; *Click 2:* direction to face; `Right-Click` / `Esc` keeps `AUTO` heading).
   - **`STANDOFF`** — Reveals **`Pick Target`** + range chips (**`40 | 60 | 80 | 100 | 120`** nm; changing range live-shifts active orbits).
   - **`CV`** — Reveals friendly carrier/flagship cycle selector + station (**`AHEAD | PORT | STBD | OFFSET`**) + distance chips (**`15 | 25 | 40 | 60 | 80`** nm).
3. **Size (`SIZE`):** **`12×4`** · **`20×5`** · **`35×8`**.
4. **Pattern (`PAT`):** **`TRAIL`** (same direction) · **`COUNTER`** (opposite directions — auto-enables **`ALT±`**).
5. **Heading (`HDG`):** **`-15°`** · **`AUTO`** · **`+15°`** · **`FACE PT`**.
6. **Options (`OPT`):**
   - **`ALT±`** — Separates flight elements by **`±2,000 ft`**.
   - **`WP`** — Auto-enters orbit when the flight reaches its final waypoint.
   - **`ECO`** *(offensive EW aircraft only)* — Drops to loiter speed to save fuel (reduces RAT output below `355 kt`).

### Streamlined Right-Click Menu (`Racetrack Orbit ▸`)
Right-click any friendly aircraft and hover **`Racetrack Orbit ▸`** for fast one-click orders:
- **`Place & Aim on Map (2-Click)...`**
- **`Standoff Orbit from Point (<N> nm)...`**
- **`Follow <TopCarrier>`** (`Ahead` / `Port` / `Stbd`)
- **`Orbit Settings...`** — slides open the right-edge **`ORBIT`** drawer directly.
- **`Cancel Racetrack Now`** *(shown when armed or active)*.

## In-Game Screenshots

*This chapter includes live captures of **`ORBIT`** on both `VAQ-138` (`Figure 5`) and `E-2C VAW-112` (`Figure 6`) alongside illustrated pattern/anchor diagrams (`Figures 7–8`). Future update: add a live screenshot of two Growlers flying a `COUNTER` orbit on the map.*
<!-- Future screenshot: ew-racetrack-live-map-orbit.png -->

---

[← Ch. 2 — Focused Band & Surge](EW-Panel-Focused-Band-and-Surge) · [Next: Ch. 4 — Tools, Map Layers & Coordination →](EW-Panel-Tools-and-Coordination) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
