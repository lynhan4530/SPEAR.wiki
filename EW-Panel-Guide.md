# Electronic Warfare Panel — User Manual

Your illustrated quick-start manual for SPEAR's **Electronic Warfare** tab (**Radio Routine → Electronic Warfare**). Every major control group also has its own focused visual sub-guide below.

![Electronic Warfare Panel Annotated Layout Tour](images/ew/ew-panel-tour.png)

*Figure 1 — Complete Electronic Warfare panel layout (`VAQ-138` Prowler) showing zones **①–⑩** and button color meanings.*

---

## User Manual Sub-Guides (4 Chapters)

| Chapter | What You Will Learn | Visuals Included |
| --- | --- | --- |
| **[1. Emitter Power, Radar Posture & Map Overlay](EW-Panel-Radar-and-Emitters)** | Task Group quick-roster, `EMCON`, `Air` / `Surf` / `Relay`, `Stealth` / `Balanced` / `Burn-Through`, `Incoming Spectrum Picture`, `Datalink / CEC`, and reading the map cones | Polar posture diagram + annotated `CG-47` tactical map overlay |
| **[2. Jammer Power Split, Focused Band & Surge](EW-Panel-Focused-Band-and-Surge)** | `Wide Coverage` vs. **`Focused Band`** (`Auto` / `Search` / `Fire Ctrl` / `Seekers`), **Pod Strategy**, **`EA Mission Mode`** (Compass Call), **`SURGE`** & `Thermal Load`, and airborne `RAT`/bank telemetry | Band-bar comparison + thermal profiles + real Compass Call panel crop |
| **[3. Racetrack Orbit & Anchor Modes](EW-Panel-Racetrack-Orbits)** | **`Tight / Standard / Wide`**, **`Trail`** vs. **`Counter-Rotate`** (`±2,000 ft`), **`Alt Stagger`**, **`Last WP`**, **`Eco`**, **`Fixed Map` (2-Click)**, **`Standoff`**, **`Follow Carrier`**, heading trim, and the **right-click menu** | Orbit pattern & bank-masking diagram + 3-panel anchor workflow diagram |
| **[4. 3D Profile, ELINT, Map Layers & Coordination](EW-Panel-Tools-and-Coordination)** | Pop-out **`ELINT`** & **`3D Profile`**, `Passive intercepts` (`Look-through`), `TACTICAL MAP LAYERS` (`Ship` / `Group` / `Fleet`), **`COOPERATIVE SHOT CALLER`**, **`COUNTER-ARM`**, and `Fleet Default` footer | Annotated real `ELINT` & `3D EW Elevation Profile` windows |

---

## How to Open & Navigate the Panel

1. Select any friendly ship, aircraft, helicopter, or land SAM site.
2. Open **Radio Routine → Electronic Warfare**.
   - *EMI Shortcut:* When two friendly ships cause tight-formation backlobe interference, the bottom-right **`EW`** button turns amber (**`EW !`**). Click it to jump straight to that ship's EW tab.
3. **Color Key** (consistent across every card):

| Color | Meaning |
| --- | --- |
| **Sky Blue (Cyan)** | Selected mode or preset (`Standard 20×5`, `Balanced`, `Follow Carrier`, `Ship`) |
| **Amber** | Active toggle, armed state, warning, or primary action (`Auto-EW: ON`, `Eco`, `EMCON`, `SURGING!`, `✓ Start Orbit`) |
| **Green** | Healthy / active status pill (`SPECTRUM CLEAR`, `ACTIVE · 2 SLOTS`) |
| **Red** | Overheat `COOLING`, hostile jamming badge, `✕ Stop`, or heavy bank masking |
| **Purple** | Active jamming status dot, `Focused Band`, or `Full Corridor` |

---

## Zone Quick Reference (Matches Fig 1 Above)

- **① Quick-Roster Bar** — Jump between Task Group ships (with one-click **`Group: EMCON / Stealth / Balanced / Burn`**) or airborne EW flights (`JAM` / `ECO` / `CORR` / `EMCON` / `STBY` + `kt`).
- **② Header, Auto-EW & Pop-Out Tools** — Primary radar/tier/beam badge, `Policy`, `Reset to Fleet Policy`, **`Auto-EW`**, **`Apply Grp`**, **`Unlock`**, plus **`3D Profile`**, **`ELINT`**, and **`Map Overlay`** (**`Alt+E`**).
- **③ Emitter Power** — Group toggles (`EMCON`, `Air`, `Surf`, optional `Relay`) and individual sensor chips. → [Chapter 1](EW-Panel-Radar-and-Emitters)
- **④ Radar Posture & Live Impact** — `Stealth`, `Balanced`, `Burn-Through` + live range/ESM bars. → [Chapter 1](EW-Panel-Radar-and-Emitters)
- **⑤ Incoming Spectrum Picture** — Hostile bearing/loss, friendly EMI, and hoverable **`Datalink / CEC`** peer breakdown. → [Chapter 1](EW-Panel-Radar-and-Emitters)
- **⑥ Passive Intercepts** — Receiver tier, look-through, `Look-through` toggle, and `Intercept details`. → [Chapter 4](EW-Panel-Tools-and-Coordination)
- **⑦ Racetrack Orbit Card** — Full orbit size, pattern, anchor, heading, and Start/Stop controls *(appears in the left column on offensive EW aircraft, right column on other player aircraft)*. → [Chapter 3](EW-Panel-Racetrack-Orbits)
- **⑧ Jammer Power Split** — Pod Strategy, `Wide` vs. `Focused Band`, `SURGE` thermal bar, EA Mission Mode, pod/beam/RAT/bank telemetry, and DECM channels. → [Chapter 2](EW-Panel-Focused-Band-and-Surge)
- **⑨ Tactical Map Layers** — 4 map checkboxes + `Ship` / `Group` / `Fleet` scope. → [Chapter 4](EW-Panel-Tools-and-Coordination)
- **⑩ Fleet Default Footer** — Default Radar Posture and Jammer Mode for units without custom overrides. → [Chapter 4](EW-Panel-Tools-and-Coordination)

---

## Quick Tactical Recipes

- **Standoff Strike Escort (2× `EA-18G`):** `RACETRACK ORBIT` → **`Standard 20×5`** → **`Counter-Rotate`** *(auto-staggers `±2,000 ft`)* → **`Standoff`** **`60`** or **`80 nm`** → **`Pick Target / Point on Map`** → **`✓ Start Orbit`**. Leave **`Eco`** OFF so RAT pods hold **`≥ 355 kt`**. Set **`Auto Split`** + **`Focused Band` → `Auto`** (or **`Fire Ctrl`** against SAM sites).
- **Carrier Group Sneak & Peek:** Click **`Group: Stealth`** in the Task Group roster (−70% enemy ESM power), keep `Map Overlay Scope: Group`, and only switch the picket ship to **`Burn-Through`** when jamming appears.
- **Incoming Sea-Skimming Salvo:** Switch escort jammers to **`Focused Band` → `Seekers`**, trigger **`SURGE`** inside terminal range, and watch **`Thermal Load`** so you can turn it off before red **`COOLING`** locks you out.
- **Low-Micromanagement Default:** Turn **`Auto-EW: ON`** + **`Apply Grp`** on the flagship. Clicking any single button (`Burn-Through`, `Focused Band`, `SURGE`) locks only that control to manual until you hit **`Unlock`**.

## Quick Troubleshooting

- **`Stealth` or `Burn-Through` greyed out?** Only PESA, AESA, and LPI phased arrays can steer beams electronically. Fighters sharing one electrical bus with an active jammer also lock out `Burn-Through` until you silence the nose radar or stop jamming.
- **`SURGE` says `SURGE (JAM FIRST)`:** Start an active offensive/universal jam order first.
- **`RACETRACK ORBIT` card missing?** It only appears on player-owned aircraft when Racetrack Orbits are enabled in `BepInEx/config/com.spear.seapower.cfg`.
- **Map-pick stuck?** Right-click anywhere on the map, press **`Esc`**, or click **`✕ Cancel Pick`**.
- **Using DCM / Pacific 2027?** For DCM-managed jammers, SPEAR automatically yields macro positioning/racetrack entry to DCM while keeping all power-split, Surge, C2, and ELINT physics active.

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
