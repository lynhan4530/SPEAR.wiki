# EW Panel Ch. 3 — Racetrack Orbit Patterns & Anchor Modes

Complete step-by-step visual guide to configuring automated **`RACETRACK ORBIT`** patrols from **either** the EW panel card **or** the **right-click `Racetrack Orbit ▸`** aircraft menu.

*← [Ch. 2 — Focused Band & Surge](EW-Panel-Focused-Band-and-Surge) · [EW Panel User Manual](EW-Panel-Guide)*

---

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* has no automated oval racetrack holding pattern—players have to draw multi-point loops by hand, with no altitude stagger for two-ship flights, no carrier-tethered escort orbit, and no automatic broadside alignment against threats.

## How It Works in the Real World

Real electronic attack aircraft (`EA-6B`, `EA-18G`, `EA-37B`) fly elongated **racetracks** broadside to the enemy radar network:
- On the long straight **hot leg**, the aircraft flies wings-level so its pods stay unmasked and radiate maximum power straight down the corridor.
- On turns past **35° bank**, an aircraft's wing/fuselage shadows its external pod. Two-ship flights fix that blind gap by flying **`Counter-Rotate`** (opposite directions, staggered **`±2,000 ft`** in altitude) so one jet is always flying straight on the hot leg while the other reverses.
- External **Ram-Air Turbine (RAT)** pods also depend on airflow, so EW racetracks automatically hold **`≥ 355 kt`** unless you enable **`Eco`**.

## The Math Behind It

*(Calibrated tuning values marked `[Gameplay Estimate]`.)*

| Preset | Hot Leg × Track Width | Altitude Stagger | Default EW Cruise Speed |
| --- | ---: | ---: | ---: |
| **`Tight 12×4`** | `12 × 4 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |
| **`Standard 20×5`** | `20 × 5 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |
| **`Wide 35×8`** | `35 × 8 nmi` | **`±2,000 ft`** per slot | **`≥ 355 kt`** *(100% RAT)* |

- **RAT airspeed curve (external pods):** `≤ 180 kt` → **`0.75×`**, `240 kt` → **`0.85×`**, `≥ 350 kt` → **`1.00×`**. *(Internal-generator jets like `EA-37B` stay `1.00×` at any speed.)*
- **Bank masking (`> 35°` roll):** Standard single/asymmetric pod **`−6 dB` at 60° → `−12 dB` at 85°+**; dual-pod AESA **`−3 dB` → `−6 dB`**.

![Racetrack Orbit Patterns — Trail vs Counter-Rotate, Alt Stagger & Size Presets](images/ew/ew-racetrack-patterns.png)

*Figure 5 — **`Trail`** vs. **`Counter-Rotate`** (with side-view `±2,000 ft` **`Alt Stagger`**), relative size presets, **`RAT` / `Eco`** speed thresholds, and turn bank masking.*

---

## Anchor Modes (3 Ways to Place the Orbit)

![Racetrack Anchor Modes — Fixed Map, Standoff & Follow Carrier](images/ew/ew-racetrack-anchors.png)

*Figure 6 — Exact click sequence for all 3 anchor modes: **① `Fixed Map` (2-Click)**, **② `Standoff` (1-Click Target)**, and **③ `Follow Carrier / Flagship`**.*

---

## What to Expect In-Game

### Status Pill (Top-Right of Card)
- **`STANDBY`** — Inactive; aircraft follows normal waypoints.
- **`ARMED · LAST WP`** *(amber)* — Will auto-enter the orbit when reaching its final waypoint *(auto-armed on eligible offensive EW aircraft)*.
- **`ACTIVE · N SLOTS`** *(green)* — Actively orbiting with `N` phased aircraft.
- **`PICKING MAP`** *(amber)* — Waiting for your left-click on the map (`Right-Click` / `Esc` cancels).

### Step-by-Step Controls
1. **Size Preset:** **`Tight 12×4`** (tight standoff corridor) · **`Standard 20×5`** (best EW default) · **`Wide 35×8`** (CAP / AEW / tanker).
2. **Track Pattern:** **`Trail`** (same direction) · **`Counter-Rotate`** (opposite directions — auto-enables **`Alt Stagger`**).
3. **Behavioral Toggles (amber = ON):**
   - **`Alt Stagger`** — Separates flight elements by **`±2,000 ft`**.
   - **`Last WP`** — Auto-enters orbit when the flight finishes its waypoint route.
   - **`Eco`** *(offensive EW aircraft only)* — Drops to loiter telegraph to save fuel (reduces RAT output below `355 kt`).
4. **Anchor Mode:**
   - **`Fixed Map`** → **`Place & Aim on Map (2-Click)`** (*Click 1:* orbit center + reach ring; *Click 2:* direction to face; `Right-Click`/`Esc` keeps `Auto` heading).
   - **`Standoff`** → pick **`40 / 60 / 80 / 100 / 120 nm`** → **`Pick Target / Point on Map`** *(changing range live-shifts active orbits)*.
   - **`Follow Carrier`** → pick **`Ahead`**, **`Port`**, **`Stbd`**, or **`Keep Offset`** + **`15 / 25 / 40 / 60 / 80 nm`** *(hidden on `Keep Offset`)*.
5. **Heading Trim (`Hdg:`):** **`-15°`** · **`Auto`** · **`+15°`** · **`Face Pt`** (click any map point).
6. **Commit / Stop:** **`✓ Start Orbit`** (or **`✓ Apply`** when already active) · **`✕ Stop`** (or **`✕ Cancel Pick`** while picking).

### Using the Right-Click Context Menu (`Racetrack Orbit ▸`)
Right-click any friendly aircraft and hover **`Racetrack Orbit ▸`**. Every control above is mirrored there—**plus one extra feature:**
- **Named Ship Selection:** Under **`Anchor Mode ▸`**, you can pick a **specific friendly carrier or formation leader by name** (up to 6 ships: `Ahead`, `Port`, `Stbd`, or `Keep Current Offset`) when you have more than one task group on the map.

## In-Game Screenshots

*This chapter includes illustrated diagrams (`Figure 5` and `Figure 6`). Future update: add live in-game screenshots of the expanded right-click `Racetrack Orbit ▸` menu and two Growlers flying a `Counter-Rotate` orbit on the map.*
<!-- Future screenshot: ew-racetrack-context-menu.png -->
<!-- Future screenshot: ew-racetrack-live-map-orbit.png -->

---

[← Ch. 2 — Focused Band & Surge](EW-Panel-Focused-Band-and-Surge) · [Next: Ch. 4 — Tools, Map Layers & Coordination →](EW-Panel-Tools-and-Coordination) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
