# Electronic Warfare Drawer — User Manual

Your illustrated quick-start manual for SPEAR's **4-tab right-edge Electronic Warfare rail** (**`EW` · `3D` · `ELINT` · `ORBIT`**). Every control group also has its own focused visual sub-guide below.

![Electronic Warfare Right-Edge Drawer — VAQ-138 Prowler](images/ew/ew-drawer-ew-air.png)

*Figure 1 — Docked **`EW`** drawer on `VAQ-138` Prowler showing the right-edge 4-tab rail (**`EW` · `3D` · `ELINT` · `ORBIT`**), icon-driven hardware rows, `⚙` Gear hub button, **`POP OUT`**, and **`×`**.*

![Electronic Warfare Right-Edge Drawer — CG-47 Ticonderoga](images/ew/ew-drawer-ew-ship.png)

*Figure 2 — Docked **`EW`** drawer on `CG-47 Ticonderoga` (`ORBIT` automatically dimmed on surface ships; **`DL 3`** peer datalink badge, **`RLY EMC`**, and individual emitter chips visible).*

---

## User Manual Sub-Guides (4 Chapters)

| Chapter | What You Will Learn | Visuals Included |
| --- | --- | --- |
| **[1. Emitter Power, Radar Posture & Map Overlay](EW-Panel-Radar-and-Emitters)** | `EMCON`, `AIR` / `SRF` / `RLY`, `LPI` / `BAL` / `BURN`, `CORR` / `FLANK` / `ESM` bars, `DL` peer tooltip, individual emitter chips, and reading the map cones | Polar posture diagram + annotated `CG-47` tactical map overlay |
| **[2. Jammer Power Split, Focused Band & Surge](EW-Panel-Focused-Band-and-Surge)** | `WIDE` vs. **`SPOT`** (`AUTO` / `AIR` / `FC` / `SEEK`), **Pod Strategy** (`SPLIT` / `CORR` / `ECO`), **`EA Mission Mode`** (Compass Call), **`SURGE`** & `HEAT` bar, and airborne `RAT` / bus telemetry | Band-bar comparison + thermal profiles + real Compass Call panel crop |
| **[3. Racetrack Orbit & Anchor Modes](EW-Panel-Racetrack-Orbits)** | Independent **`ORBIT`** rail tab for **all** player aircraft, **`12×4 / 20×5 / 35×8`**, **`TRAIL`** vs. **`COUNTER`**, **`ALT±`**, **`WP`**, **`ECO`**, **`MAP` / `STANDOFF` / `CV`**, heading trim, and streamlined **right-click menu** | Live `VAQ-138` & `E-2C` `ORBIT` drawer screenshots + orbit & anchor diagrams |
| **[4. 3D Profile, ELINT, Map Layers & Coordination](EW-Panel-Tools-and-Coordination)** | Docked & popped-out **`3D`** and **`ELINT`**, `LT` look-through, **`MAP OVERLAY`** layers & scope, and the **`⚙` Gear Hub** (Fleet Policy, Group Quick Actions, Auto-EW, Shot Caller, Task Group roster) + **`COUNTER-ARM`** | Live `3D` (docked + popped-out) & `ELINT` (14 live rows) screenshots |

---

## How to Open, Pin & Navigate the Rail

The old Unit Status EW tab and separate pop-up windows have been replaced by one **right-edge slide-out rail** styled to match vanilla *Sea Power* (keeping Unit Status 100% vanilla):

| Rail Tab | Default Width | Availability | Status Dot |
| --- | ---: | --- | --- |
| **`EW`** | `412 px` | Any selected friendly unit | **Green** = actively jamming · **Red** = tight-formation EMI alert |
| **`3D`** | `648 px` | Any selected friendly unit | — |
| **`ELINT`** | `740 px` *(min `520 px`, `460 px` tall)* | Any selected friendly unit with a receiver or MAWS | **Red** = active `LOCK` / `LAUNCH` / `PITBULL` / `MAWS` threat |
| **`ORBIT`** | `412 px` | **Every** player aircraft *(dimmed on ships/subs/land)* | **Green** = racetrack armed or active |

- **Slide Open / Closed:** Click any tab on the right edge to slide its panel out (click again or press **`×`** to tuck it flush away).
- **Pop Out (`POP OUT`):** Detaches the tab into a **native, draggable, resizable *Sea Power* window** that interleaves cleanly with *Tactical Display*, *Unit Status*, and *Event Log*. You can keep **`3D`** and **`ELINT`** popped out side-by-side while working inside **`EW`** or **`ORBIT`**.
- **Return to Rail (`DOCK`):** Click **`DOCK`** in the window header (or click its highlighted rail tab) to snap the panel straight back into the right scroll rail.
- **Shortcuts & Right-Click:**
  - **Radio Routine → `Electronic Warfare` / `ELINT Intercepts` / `3D Elevation Profile`** jumps straight to the matching drawer tab.
  - **Right-click any friendly aircraft → `Racetrack Orbit ▸`** offers quick orders (`Place & Aim`, `Standoff`, `Follow <Carrier>`, `Orbit Settings...`, `Cancel`) without opening `EW`.
  - **Bottom-right `EW` button** (or **`Alt+E`**) toggles the map overlay; when it turns amber (**`EW !`**), clicking it jumps to the affected ship and slides open **`EW`**.

### Color Key

| Color | Meaning |
| --- | --- |
| **Light Ivory / Sand** | Selected mode or active toggle (`BAL`, `WIDE`, `EMCON`, `MAP: ON`, `WP`) |
| **Cyan / Teal** | Active strategy / anchor / filter (`SPLIT`, `MAP`, `TRAIL`, `AUTO`, `SHIP`) |
| **Green** | Healthy / active status (`CLEAR`, `ACTIVE`, `QUIET BUS`, 4-bar strong signal) |
| **Amber** | Warning / armed / standby notice (`Radars OFF / EMCON`, `ECO`, `SURGING!`) |
| **Red** | Overheat `COOLING`, hostile jamming badge, `LOCK` / `LAUNCH` / `PITBULL` alert, or `⏻` cancel |
| **Purple** | Active `DECM` / `JAM` layer / `CORR` corridor / `C2` attack mode |

---

## EW Drawer Section Quick Reference

All explanatory text lives inside **hover tooltips**—hover any button, chip, or pill for exact numbers and trade-offs.

- **Header **`⚙`** Gear Hub** — Fleet Default Policy (`Stealth / Balanced / Burn-Through`, `Wide / Spot`, Reset), Group Quick Actions (`EMCON / Stealth / Balanced / Burn`), **Auto-EW Crew** (`Auto-EW`, `Apply Grp`, `Unlock`), **Cooperative Shot Caller** (`Coord`, `Return Unit/Group to Auto`, member roles + EMI alerts), and clickable **Task Group / Airborne EW** quick-jump roster. → [Chapter 4](EW-Panel-Tools-and-Coordination)
- **`JAMMERS / EA`** — `HEAT %` bar, **`WIDE | SPOT`**, **`SURGE`**, `AIR / FC / SEEK` power bars, airborne **`SPLIT | CORR | ECO`**, `POD` / `COR` / `ESC` / `RAT %` / `QUIET BUS` telemetry, `EA Mode` (`RDR | C2 | MIX` on C2 aircraft), and `DECM` salvo channels. → [Chapter 2](EW-Panel-Focused-Band-and-Surge)
- **`RADAR & EMCON`** — `CLEAR` / live jamming loss pill, hoverable **`DL`** peer datalink pill, **`CORR / FLANK / ESM`** impact bars, **`EMCON | AIR | SRF | RLY`** (`RLY EMC` when eligible), **`LPI | BAL | BURN`** + `AUTO/MAN`, and individual emitter chips. → [Chapter 1](EW-Panel-Radar-and-Emitters)
- **`DEFENSE & ESM`** — **Counter-ARM** (`GRP`, Off / Shutoff / Blink on eligible ground units), clickable **`ESM N →`** threat badge (jumps straight to **`ELINT`**), and **`LT`** look-through toggle. → [Chapter 4](EW-Panel-Tools-and-Coordination)
- **`MAP OVERLAY`** — **`MAP: ON/OFF`**, scope **`SHIP | GRP | FLT`**, and **`RDR | ESM | JAM | ESC | FIX`** layer toggles. → [Chapter 4](EW-Panel-Tools-and-Coordination)

---

## Quick Tactical Recipes

- **Standoff Strike Escort (2× `EA-18G`):** Open **`ORBIT`** directly on the right rail → **`20×5`** → **`COUNTER`** *(auto-staggers `±2,000 ft`)* → **`STANDOFF`** `60` or `80` → **`PLACE & AIM`** → **`START`**. Leave **`ECO`** OFF so RAT pods hold **`≥ 355 kt`**. Open **`EW`** → **`SPLIT`** + **`SPOT` → `AUTO`** (or **`FC`** against SAM sites).
- **Carrier Group Sneak & Peek:** Click **`⚙`** in **`EW`** → **`Group: Stealth`** (−70% enemy ESM power), keep scope **`GRP`**, and flip only the picket ship to **`BURN`** when jamming appears.
- **Incoming Sea-Skimming Salvo:** Switch escort jammers to **`SPOT` → `SEEK`**, press **`SURGE`** inside terminal range, and watch **`HEAT %`** so you toggle off before red **`COOLING`** locks you out.
- **Low-Micromanagement Default:** Open **`⚙`** → **`Auto-EW: ON`** + **`Apply Grp`** on the flagship. Clicking any single button (`BURN`, `SPOT`, `SURGE`) locks only that control to manual until you press **`Unlock`**.

## Quick Troubleshooting

- **`LPI` or `BURN` greyed out?** Only PESA, AESA, and LPI phased arrays can steer beams electronically. Fighters sharing one electrical bus with an active jammer also lock out `BURN` until you silence the nose radar or stop jamming.
- **`ORBIT` dimmed on the right rail?** `ORBIT` is only active for player-owned aircraft when Racetrack Orbits are enabled in `BepInEx/config/com.spear.seapower.cfg`.
- **Map-pick stuck?** Right-click anywhere on the map, press **`Esc`**, or press the red **`⏻`** cancel button in **`ORBIT`**.
- **Using DCM / Pacific 2027?** For DCM-managed jammers, SPEAR displays a compact DCM yield notice and leaves macro positioning/racetrack entry to DCM while keeping power-split, Surge, C2, and ELINT physics active.

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
