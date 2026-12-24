# EW Panel Ch. 4 — 3D Profile, ELINT, Map Layers & Coordination

How to use the pop-out **`ELINT`** and **`3D EW Elevation Profile`** windows, **`Passive intercepts`**, **`TACTICAL MAP LAYERS`**, **`COOPERATIVE SHOT CALLER`**, **`COUNTER-ARM DOCTRINE`**, and the **`Fleet Default`** footer.

*← [Ch. 3 — Racetrack Orbits](EW-Panel-Racetrack-Orbits) · [EW Panel User Manual](EW-Panel-Guide)*

---

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* gives instant omniscient radar names with zero passive classification progress, no 3D elevation view of jamming cones or cones of silence, no multi-ship jamming deconfliction, and no automatic land SAM Counter-ARM blinking.

## How It Works in the Real World

- **Passive ESM & ELINT** operators build a picture over time—starting with a bearing and frequency band before classifying the radar's exact identity. Jamming aircraft briefly pause emissions (**Look-through**) to keep listening.
- **Elevation Geometry** matters: antennas cannot radiate straight overhead or underneath (**Cone of Silence**), and high-altitude jammers can create a "look-under" gap below their main beam.
- **Cooperative EW & Counter-ARM** prevent ships from blinding each other with backlobe EMI and let land SAM sites blink in pairs to defeat anti-radiation missiles.

## The Math Behind It

- **Belly / Overhead Cone of Silence `[Gameplay Estimate]`:** `0 dB` out to **40°** depression on standard pods/ships (fading to **−18 dB** at 70°, **−20 dB** beyond); **60°** on AESA arrays (**−14 dB** at 80°+).
- **Shot Caller deconfliction `[Gameplay Estimate]`:** Splits uncovered threat bearings separated by **`≥ 15°`**, and separates bands when shipboard backlobe EMI occurs within **`≤ 3.5 nmi`**.
- **Counter-ARM 2-site Blinking:** Partners must be **`0.25–8 nmi`** apart; swaps transmit/dark cycles every **`14–18 s`** (with **`4–10 s`** human CIC reaction delay on Auto-Shutoff).

![Pop-Out EW Tools — Live ELINT Window & 3D EW Elevation Profile](images/ew/ew-tools-elint-3d-annotated.png)

*Figure 7 — Live `VAQ-138` pop-out tools: **`ELINT`** window (**①–③**) and **`3D EW Elevation Profile`** (**④–⑥**).*

---

## What to Expect In-Game

### 1. `ELINT` Window *(Header → `ELINT`)*
- **① Filters:** **`Live`** (active emitters), **`History`** (mission log), **`All`**, and **`Warnings only`** (`LOCK` / `LAUNCH`).
- **② Receiver Header:** Receiver tier, live **`Look-through %`**, active emitter count, and live warning counts.
- **③ Progressive Classification Table:** Advances from `Unknown radar (12% → 77%)` to `Known` (e.g., *Top Steer*, *Top Pair*) with `Bearing`, `Band`, `State`, `Strength`, and triangulation status. Click any row for its timeline and custom pins, labels, or notes. See [ELINT & ESM](EW-ELINT-and-ESM).

### 2. `3D EW Elevation Profile` *(Header → `3D Profile`)*
- **④ Escort Screen Bubble:** Side-view vertical slice (**`ENEMY`** left, **`FRIENDLY`** right) showing up to 3 active beams when jamming.
- **⑤ Belly Cone of Silence:** Green cone beneath the aircraft showing exact ground radius with **`0% EMI`**.
- **⑥ `Auto` / Manual Range Slider:** Zooms between close escort bubbles and long standoff corridors.

### 3. `Passive intercepts` Card *(Left Column)*
- Displays receiver tier, lowest look-through across monitored bands, and up to **4** platform groups (live first).
- **`Look-through`** toggles **Continuous** (uninterrupted jamming) vs. **Auto** (briefly pauses jamming to listen).
- **`Intercept details`** expands individual jammer observation progress percentages.

### 4. `TACTICAL MAP LAYERS` Card *(Right Column)*
Toggle any of the 4 map layers individually:
- **`Effective Radar Coverage`** · **`Enemy ESM Exposure Ring`** · **`Active Jammer Beams & Halo`** · **`Escort Cover Bubbles`**
- **`Map Overlay Scope:`** **`Ship`** *(selected unit only)* · **`Group`** *(this task group)* · **`Fleet`** *(up to 16 friendly units)*.

### 5. Conditional Doctrine Cards
- **`COOPERATIVE SHOT CALLER`** *(eligible EW flights & ship groups)* — Top-right **`Coord: ON/OFF`**, live member roster (`Lead`, `Flank Cover`, `Band Split`, `Outer Picket`, `Close Escort`, plus `▲ Tight Backlobe EMI` warnings), and **`Return Unit to Auto`** / **`Return Group to Auto`** buttons to clear `[MANUAL]` overrides.
- **`COUNTER-ARM DOCTRINE`** *(land SAMs & ground radars)* — **`Off`**, **`Auto-Shutoff`**, or **`Blinking`**, plus **`Apply Nearby`** (applies to eligible allied sites within `8 nmi`). See [Counter-ARM](EW-Counter-ARM).

### 6. Docked `Fleet Default` Footer
Sets the global baseline for every friendly unit without a custom override:
- **`Fleet Default:`** **`Stealth`** · **`Balanced`** · **`Burn-Through`**
- **`Fleet Jammer:`** **`Wide`** · **`Focused`**

## In-Game Screenshots

*This chapter includes annotated live captures of the `ELINT` and `3D EW Elevation Profile` windows (`Figure 7`). Future update: add a live `COOPERATIVE SHOT CALLER` + `COUNTER-ARM` card capture.*
<!-- Future screenshot: ew-panel-shot-caller-counter-arm.png -->

---

[← Ch. 3 — Racetrack Orbits](EW-Panel-Racetrack-Orbits) · [EW Panel User Manual](EW-Panel-Guide) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
