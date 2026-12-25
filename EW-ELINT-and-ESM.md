# Live ELINT Panel & Passive ESM

Tracks hostile radars, jammers, and active datalink relays silently over time—adding progressive emitter identification, a resizable Live/History intercept table, player notes, multi-platform cross-bearing triangulation, and Look-through listening modes.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, passive listening feels shallow and overly generous: receivers don't progressively classify unknown jammers from raw bearing strobes, there is no persistent mission journal for emitters that go dark, and active jammers never need look-through pauses to listen past their own screaming transmitters.

SPEAR turns passive **Electronic Support Measures (ESM)** and **ELINT** into a realistic hunt—staying quiet, watching bearings sharpen, pinning notes on silent contacts, and triangulating jammers across cooperating ships and aircraft.

## How It Works in the Real World

Turning on a search radar is like shining a flashlight in a dark room—everyone spots you first. Real warships and recon aircraft instead rely on **passive receivers** that soak up enemy radio energy silently:

- **Progressive classification:** A fresh intercept doesn't arrive with a magic nameplate. Operators see an **Unknown** bearing first, then match pulse patterns and frequencies against threat libraries as more observations roll in. Modern **LPI** and **AESA** emitters take much longer for older receivers to pin down.
- **Emitter ID ≠ platform ID:** Identifying a search radar or jammer never magically identifies the hull carrying it—multiple classes mount similar electronics.
- **Cross-bearing triangulation:** One passive ship only knows a **line of bearing**. When two or more friendly platforms hear the same emitter at a wide enough cross-angle, their bearings intersect into a fuzzy **position fix** that shrinks as geometry improves.
- **Look-through silence:** An aircraft or ship actively jamming can drown out its own passive ears. Brief periodic **look-through** pauses cut its own transmitter for a heartbeat so its receivers can hear the battlefield cleanly again.

## The Math Behind It

### 1. Progressive Identification Speed

Each observation advances emitter classification progress based on three multiplied factors *(Gameplay Estimate)*:

```math
\text{ID Rate} = (\text{Crew ESM ID Speed}) \times (\text{Emitter Base Rate}) \times (\text{Receiver Quality})
```

| Receiver Tier / Condition | Quality Multiplier *(Gameplay Estimate)* |
| --- | ---: |
| **Wideband Digital** | **`1.25×`** |
| **Early Digital** | **`1.00×`** |
| **Analog** | **`0.85×`** |
| **Non-Wideband vs. AESA / LPI emitters** | **`0.40×` / `0.75×`** penalty |

### 2. Retention, Table Caps & Look-Through Timing

| Parameter | Calibrated Value *(Gameplay Estimate)* | Notes |
| --- | ---: | --- |
| **Default intercept retention** | **`120 s`** *(configurable `1–3600 s`)* | How long a silent contact stays live before moving to History |
| **Active table caps** | **`32 jammers` / `64 radars` / `32 relays`** | Per-unit live tracking limits |
| **Session journal cap** | **`256 records`** | Pin important contacts so they aren't evicted |
| **`Look-through: Auto` window** | Pause **`1.5 s`** every **`12 s`** | Pauses own non-Wideband jamming contributions without toggling unit switches |

### 3. Multi-Platform Triangulation Geometry

| Parameter | Calibrated Value *(Gameplay Estimate)* | Notes |
| --- | ---: | --- |
| **Triangulation update cadence** | Every **`1.5 s`** | Shared across friendly cooperative receivers |
| **Minimum cross-bearing angle** | **`≥ 5°`** | Shallower angles cannot form a valid intersection |
| **Max receiver baseline** | **`≤ 300 nmi`** | Beyond this range, bearings aren't combined |
| **Max contributing receivers** | Up to **`8`** | More geometry narrows uncertainty |
| **Uncertainty ellipse bounds** | **`800–45,000 m`** / **`1.5°–12°`** | Tightest at clean perpendicular geometry |

### Worked Example — `Wideband` vs. `Analog` Receiver Classifying an `AESA` Radar

Suppose two crews of identical skill (same base speed, same emitter rate) listen to a hostile **`AESA`** radar:

1. **Modern `Wideband` receiver:** Gets full **`1.25×`** quality multiplier with no penalty against AESA emitters.
2. **Cold War `Analog` receiver:** Starts at **`0.85×`**, then takes the **`0.40×`** non-Wideband penalty vs. AESA → $0.85 \times 0.40 = \mathbf{0.34\times}$.
3. **Comparison:** $1.25 / 0.34 \approx \mathbf{3.68\times}$ faster classification on the modern wideband ship!

And if two friendly ships sit **`40 nmi`** apart catching that jammer at a **`30°`** cross-angle (`≥ 5°`, `≤ 300 nmi`), triangulation refreshes every **`1.5 s`** to publish a shared map fix bounded within **`800–45,000 m`**.

## What to Expect In-Game

- **Open via the right-edge `ELINT` rail tab** *(or **Radio Routine → ELINT Intercepts**, or click the `ESM N →` pill inside the **`EW`** drawer)*. Click **`POP OUT`** to float **`ELINT`** as a native draggable/resizable *Sea Power* window, or **`DOCK`** to return it to the rail.

![Docked ELINT Drawer — Live 14-Row Intercept Table](images/ew/ew-drawer-elint-live.png)

*Live `ELINT` right-edge drawer on `VAQ-138` showing `LIVE | HIST | ALL | ALRT`, flat receiver summary line, pinned rows (`7002` / `7001`) floated to the top, Tactical Display track IDs, `Tracked` fix badges, 4-bar signal meters, and shared header `Layers` / `POP OUT`.*

| Column | What It Shows |
| --- | --- |
| **Emitter & ID** | **`Unknown`** (`%` progress) while classifying, then emitter name once confirmed. The **`ID`** column displays the **Tactical Display track number** (e.g., `7001`, `7002`) when correlated to a plotting-table contact with a position estimate, **`Known`** when classified without a localized track yet, or **`RWR`** / **`MAWS`** for warning-only rows. |
| **Bearing & Band** | Rounded bearing (`000°–359°`) and confirmed frequency band (or `—` if unknown). |
| **State** | `SEARCH`, `TRACK`, `LOCK`, `LAUNCH`, `JAM`, or **`RELAY`** *(active hostile datalink relay; see [Anti-Jam Comms & Relay](EW-Comms-Relay))*. |
| **Strength** | `Weak`, `Medium`, or `Strong` relative to receiver sensitivity. |
| **Fix** | **`Tracked`** (correlated plotting-table track), **`Shared fix`** (triangulated cross-bearing fix), or **`Bearing only`**. |

- **Filters, Journal, Pinning & Minimap Jump:**
  - Switch between **`LIVE`**, **`HIST`** *(frozen silent snapshots—never updated by hidden world changes)*, and **`ALL`**.
  - Click **`ALRT`** to isolate **`LOCK`**, **`LAUNCH`**, **`PITBULL`**, and **`MAWS`** threats.
  - **Double-click any `Tracked` or `Shared fix` row** to pan the Tactical Display minimap directly to that estimated position **without** changing your currently selected unit. *(Bearing-only rows never leak unlocalized enemy positions.)*
  - Click any row to open its timeline, **`Pin / Unpin`** priority emitters (**pinned rows float to the top across `LIVE`, `HIST`, and `ALL`** and are protected from eviction), and add a **`Personal label`** or **`My note`** (game hotkeys automatically mute while typing).
  - Click **`POP OUT`** to drag and resize **`ELINT`** freely alongside **`EW`** or **`3D`**, and **`DOCK`** (or click the highlighted **`ELINT`** rail tab) to return it to the right scroll rail.
- **Look-through mode:** **`Continuous`** *(default)* never interrupts jamming; **`Auto`** pauses non-Wideband jamming for **`1.5 s`** every **`12 s`** so your unit listens cleanly through self-interference.
- **Edge cases:** Idle relays (`0` active links) and analog receivers against relays stay completely silent.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Movable `ELINT` window docked side-by-side with `3D Profile`, showing `Unknown` and classified emitters, a `RELAY` row, `Warnings only` toggle, and an expanded row displaying the timeline and `My note` field.*
<!-- Future screenshot: ew-live-elint-panel-and-notes.png -->

> **[Screenshot Placeholder]** *Tactical map (`Alt+E`) displaying two friendly units' converging bearing strobes triangulating a hostile jammer into a shared uncertainty ellipse.*
<!-- Future screenshot: ew-esm-triangulation-fix.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Anti-Jam Comms & Relay](EW-Comms-Relay) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/EPIC_3_ELINT.md)
