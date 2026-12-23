# RWR & Missile Launch Warnings (MAWS)

Replaces *Sea Power*'s thin, truth-leaking radar and missile alerts with a unified, physically grounded warning engine shared across both player and AI units—separating radar lock, CW/command missile launch, active Pitbull seekers, and equipment-gated infrared/UV plume warnings (MAWS) with crisp 2D tactical map cones and optional procedural audio tones.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s warning system has several major realism and usability gaps:
- **Truth-leaking missile warnings:** Vanilla triggers incoming missile alerts by checking whether a missile's hidden target variable points at your unit—even during radar-silent SM-2 mid-course datalink flight before any illuminator has turned on, or when your receiver is off or out of band.
- **No AI RWR:** Vanilla explicitly skips RWR evaluation for AI units while feeding enemy AI raw incoming-weapon ground truth directly into their threat list.
- **Fleet-wide silence & stale alerts:** A single global fleet cooldown silences simultaneous missile alerts across other ships in your task force, while a single 30-second per-unit lock cooldown suppresses urgent escalations (`LOCK` → `LAUNCH` → `PITBULL`).
- **Grid-vs-true bearing drift & false precision:** Vanilla mixes Unity grid yaw with true compass headings (creating up to 15–30° bearing drift at high latitudes) and announces exact rounded degrees even on coarse Cold War quadrant receivers like `SPO-10`.

## How It Works in the Real World

Real warning receivers only react to **energy physically hitting their antennas or optical sensors**:
1. **RWR / ESM (`LOCK`, `LAUNCH`, `PITBULL`):**
   - A scanning search radar (`SEARCH`) or track-while-scan update (`TRACK`) is logged passively in your ELINT table—not spammed onto your tactical map.
   - A continuous fire-control lock (`LOCK`) triggers an amber warning cone.
   - A **Missile Launch (`LAUNCH`)** warning fires only when an illuminating CW radar or radio-command guidance beam actually illuminates your unit. Bursty mid-course datalink uplinks (such as Aegis `SPY-1` guiding an SM-2) stay silent on the target's RWR until terminal CW illumination begins.
   - An **Active Seeker (`PITBULL`)** warning fires only when an active radar missile turns its own seeker on and sweeps across you—including Bearing-Only anti-ship missiles searching ahead!
   - **Wingman & escort spill:** Because warnings follow real antenna beam geometry rather than hidden target pointers, an escort or wingman flying inside the same illuminated beam naturally receives a warning too.
2. **Equipment-Gated MAWS (`MAWS`):**
   - Passive rocket-plume warnings belong only to platforms equipped with real Missile Approach Warning Systems (`AAR-47`, `AAR-54`, `AAR-57`, `EODAS`, `101KS-P/V`, `Vampir`, `Gatekeeper`, `Sirius`, `EOMS-NG`) or modern DIRCM suites (`LAIRCM`, `DAIRCM`, `CIRCM`, `101KS-O`).
   - Cold War and unequipped platforms receive **no** free plume warnings—they rely strictly on RWR, radar, or visual detection.

## The Math Behind It

Parameters marked **`[Gameplay Estimate]`** are calibrated to open-source receiver generations.

### 1. Threat State Hierarchy

| Warning State | Physical Trigger | 2D Tactical Map | ELINT Table | Selected-Unit Audio |
| --- | --- | --- | --- | --- |
| **Search / Track** | Search sweep or TWS revisit *(Analog RWR misses modern LPI/AESA TWS)* | Hidden | `SEARCH` / `TRACK` | Silent |
| **Lock** | Continuous FCR / targeting radar mainlobe illumination | Steady amber cone | `LOCK` | Medium pulse every `~4.0 s` |
| **Launch** | Active CW SARH illuminator or Radio Command guidance beam | Pulsing bright red cone | `LAUNCH` | Urgent warble every `~1.8 s` |
| **Pitbull** | Active radar seeker (`ARH`) sweeping across receiver | Fast-pulsing crimson cone | `PITBULL` | Rapid double-chirp every `~0.9 s` |
| **MAWS** | Passive IR/UV rocket plume (or hot post-burnout glide on dual-band EODAS/360° IRST) | Pulsing orange-magenta cone | `MAWS` | Urgent two-tone beep every `~1.2 s` |

### 2. Receiver Angular Uncertainty & Sector Rounding

Bearing error is driven directly by the platform's equipped receiver resolution and generation floor (`[Gameplay Estimate]`):
- **Receiver resolution examples:** `SPO-3` = `180°` hemisphere (`±90°`), `SPO-10` = `90°` quadrant (`±45°`), `SPO-15` = `45°` octant (`±22.5°`), standard `AircraftRWR` / `VesselRWR` = `25°`, `AN/SLQ-32` = `10°`.
- **Tier precision floors:** Analog `±15°`, Early Digital `±5°`, Wideband `±1.5°`.
- **Coarse-receiver display:** On receivers with `>= 45°` resolution, OrderLog and voice callouts round bearings to the **sector center** (e.g., `~090°` on `SPO-10`) and the 2D tactical map adds a thin outer uncertainty arc spanning `±HalfError` at tactical zoom (`zoom >= 8.5`).

### 3. MAWS Plume Detection Envelopes `[Gameplay Estimate]`
- **UV / Early-MWIR MAWS:** Detects burning rocket motors inside **`~12–18 nmi`** with clear line-of-sight; goes blind once the motor burns out.
- **Modern Dual-Band EODAS / 360° IRST:** Detects burning motors inside `~12–18 nmi` **and** continues tracking hot unpowered gliding missiles inside **`~5–8 nmi`**.

### Worked Example: SM-2 vs. SM-1 Against a Soviet Fighter (`SPO-15`)
1. **Aegis cruiser launches an `SM-2` (mid-course datalink) at `40 nmi`:** The cruiser's `SPY-1` sends bursty datalink updates—the fighter's `SPO-15` sees only `SEARCH`/`TRACK` in ELINT and **zero** `LAUNCH` cone on the map.
2. **At `8 nmi`, `AN/SPG-62` begins terminal CW illumination:** The fighter immediately gets a pulsing red **`LAUNCH`** cone centered on the `SPO-15`'s 45° octant (`±22.5°` outer error rim) and an urgent warble tone.
3. **Compare an older `SM-1` (Home-All-The-Way SARH):** Because the illuminator lights up from launch, the fighter receives a pulsing red `LAUNCH` warning immediately at launch.

## What to Expect In-Game

- **Crisp 2D tactical map cones (independent of `Alt+E`):** Selected units display a crisp `38 px` cone at tactical zoom (`28 px` for unselected fleet units at softer alpha) that tapers smoothly to compact ticks when zoomed out to theater scale, avoiding dense red clutter in tight formations.
- **Submerged submarines stay blind to RF:** Retracted ESM masts never receive underwater RF warnings—raise the mast to listen.
- **Audio respects pause and speed:** Procedural selected-unit RWR tones follow *Sea Power*'s SFX volume and automatically mute when paused or above `4×` time compression.
- **Full AI parity:** Enemy aircraft and ships now react strictly to real physical illumination, active seekers, and MAWS—never to hidden incoming missile pointers.
- **Configuration** in `BepInEx/config/com.spear.seapower.cfg` under `[EW.Warnings]`:
  - `EnableMapWarningWedges = true`
  - `EnableRwrAudioTones = true`
  - `RwrAudioVolume = 0.35`
  - `EnableNativeWarningVoice = true`

## In-Game Screenshots

> **[Screenshot Placeholder]** *2D Tactical Map showing crisp `LOCK` (amber), `LAUNCH` (red), and `PITBULL` (crimson) cones plus a coarse Cold War receiver's outer bearing-uncertainty rim arc.*
<!-- Future screenshot: ew-rwr-map-cones-and-error-arc.png -->

> **[Screenshot Placeholder]** *Live ELINT panel displaying active `LOCK`, `LAUNCH`, `PITBULL`, and `MAWS` rows alongside clickable OrderLog alerts.*
<!-- Future screenshot: ew-rwr-elint-and-orderlog.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/RWR_AND_MISSILE_WARNINGS.md)
