# EW Panel Ch. 4 — 3D Profile, ELINT, Map Layers & Coordination

How to use the dockable **`3D`** and **`ELINT`** rail tabs (each pop-outable into a native resizable *Sea Power* window), **`DEFENSE & ESM`**, **`MAP OVERLAY`**, and the **`⚙` Gear Hub** (Fleet Policy, Group Quick Actions, Auto-EW Crew, Cooperative Shot Caller, and Task Group roster).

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

![Docked ELINT Drawer — Live 14-Row Intercept Table](images/ew/ew-drawer-elint-live.png)

*Figure 9 — Live **`ELINT`** right-edge drawer on `VAQ-138` showing `LIVE | HIST | ALL | ALRT`, flat receiver summary line, pinned rows (`7002` / `7001`) at the top, Tactical Display track IDs, `Tracked` fix badges, 4-bar signal meters, and shared header `Layers` / **`POP OUT`**.*

![Popped-Out 3D Elevation Profile — EA-6B VAQ-138 Belly Cone of Silence](images/ew/ew-drawer-3d-pinned.png)

*Figure 10 — **`3D`** popped out as a native draggable/resizable *Sea Power* window (`DOCK` returns it to the rail), displaying `VAQ-138`'s green Belly Cone of Silence (`3.9 nm Ground Radius, 0% EMI`).*

![Docked 3D Elevation Profile — CG-47 Ticonderoga Horizon Curve](images/ew/ew-drawer-3d-docked.png)

*Figure 11 — Docked **`3D`** drawer on `CG-47 Ticonderoga` showing the 4/3 Earth radar horizon curve, **`AUTO`** + `RANGE` slider (`25–300 nm`), and 3-cell telemetry strip.*

---

## What to Expect In-Game

### 1. `ELINT` Rail Tab *(or `Radio Routine → ELINT Intercepts`)*
- Default **`740 px`** wide (min `520 px` with horizontal scrolling), **`460 px`** tall when docked. Click **`POP OUT`** to detach into a native resizable window; **`DOCK`** returns it to the rail.
- **Filters:** **`LIVE`** (active emitters), **`HIST`** (silent mission log), **`ALL`**, and **`ALRT`** (`LOCK` / `LAUNCH` / `PITBULL` / `MAWS` threats only).
- **7-Column Table:** `Emitter | ID | Brg | Bnd | St | Sig | Fix` — `ID` displays the Tactical Display track number (`7001`, `7002`) when correlated to a localized plotting-table contact (`Known` otherwise); `Fix` distinguishes **`Tracked`**, **`Shared fix`**, and **`Bearing only`**.
- **Double-Click Minimap Jump:** Double-clicking any `Tracked` or `Shared fix` row pans the Tactical Display minimap to that estimated position **without** changing your selected unit.
- **Timeline, Pinning & Notes:** Click any row to expand its event timeline, **`Pin / Unpin`** (pinned rows float to the top across `LIVE`, `HIST`, and `ALL`), **`Personal label`**, and **`My note`** (game hotkeys automatically mute while typing). See [ELINT & ESM](EW-ELINT-and-ESM).

### 2. `3D` Rail Tab *(or `Radio Routine → 3D Elevation Profile`)*
- Default **`648 px`** wide, auto-fitted height. Click **`POP OUT`** to float **`3D`** alongside **`EW`** or **`ELINT`**.
- Shows **`HOSTILE`** (left) vs. **`OWN`** (right), 4/3 Earth radar horizon, active radar/jammer beams, belly cones of silence (`0% EMI`), **`AUTO`** / manual range slider (`25–300 nm`), and 3 summary cells (**`STATUS`**, **`ENVELOPE`**, **`GEOMETRY`**).
- Strictly friendly-only: selecting a hostile unit shows a clean placeholder without exposing enemy equipment.

### 3. `COUNTER-ARM DEFENSE` & Inline `ESM` Strip *(Inside `EW` Drawer)*
- **`COUNTER-ARM DEFENSE`** *(eligible land SAMs & ground radars only)*: **`DOCTRINE`** recessed tray (**`OFF | SHUTOFF | BLINK`**) + **`GRP`** toggle (applies to allied sites within `8 nmi`). See [Counter-ARM](EW-Counter-ARM).
- **Inline `ESM` Strip:** Compact one-line **`ESM · N LIVE  OPEN ELINT ▸`** button (+ **`LT: AUTO/CONT`** look-through toggle when applicable).

### 4. Shared Header `Layers` (`ON`/`OFF`) Popover *(All 4 Tabs)*
Click the **`Layers`** button in the drawer header on any tab (`EW`, `3D`, `ELINT`, `ORBIT`) to toggle tactical map overlays:
- **`OVERLAYS: ON/OFF`** master switch + **`SCOPE`** tray (**`SHIP | GROUP | FLEET`**).
- 5 LED push-keys: **`RDR`** (Radar Envelope & Burn-Through) · **`ESM`** (Enemy ESM Exposure) · **`JAM`** (Active Jammer Beams) · **`ESC`** (Escort Cover Bubbles) · **`FIX`** (Triangulation Strobes).

### 5. `⚙` Gear Hub *(Header Icon Inside `EW` Drawer)*
Click **`⚙`** in the **`EW`** header to toggle all fleet, group, and automation controls without cluttering the main console:
- **Fleet Default Policy:** **`Stealth`** / **`Balanced`** / **`Burn-Through`**, **`Wide`** / **`Spot`**, and **Reset Fleet Policy**.
- **Group Quick Actions:** **`EMCON`**, **`Stealth`**, **`Balanced`**, **`Burn`**.
- **Auto-EW Crew:** Per-unit toggle, **`Apply Grp`**, and **`Unlock`**.
- **Cooperative Shot Caller:** **`Coord: ON/OFF`**, **`Return Unit to Auto`** / **`Return Group to Auto`**, member role chips (`Lead`, `Flank Cover`, `Band Split`, `Outer Picket`, `Close Escort`, plus tight-formation EMI alerts).
- **Task Group & Airborne EW Roster:** Click any friendly ship or EW aircraft chip to select it directly.

## In-Game Screenshots

*This chapter includes live captures of **`ELINT`** (`Figure 9`), popped-out **`3D`** (`Figure 10`), and docked **`3D`** (`Figure 11`). Future update: add a live screenshot of the expanded **`⚙` Gear Hub** and **`ELINT`** row Timeline & Notes editor.*
<!-- Future screenshot: ew-drawer-gear-hub.png -->

---

[← Ch. 3 — Racetrack Orbits](EW-Panel-Racetrack-Orbits) · [EW Panel User Manual](EW-Panel-Guide) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
