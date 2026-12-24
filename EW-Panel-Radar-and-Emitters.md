# EW Panel Ch. 1 — Emitter Power, Radar Posture & Map Overlay

How to control ship/aircraft emitters, shift phased-array radar energy between **Stealth**, **Balanced**, and **Burn-Through**, read **`Incoming Spectrum Picture`**, and interpret SPEAR's live **Tactical Map EW Overlay**.

*← Back to [EW Panel User Manual](EW-Panel-Guide)*

---

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, radars are simply ON or OFF, and jamming draws a flat 360° `"Jammed"` warning with no way to dwell into a jamming corridor, dial down passive ESM exposure, or toggle individual emitters cleanly inside one panel.

## How It Works in the Real World

Modern phased-array (**PESA / AESA / LPI**) crews trade **detection range**, **off-axis coverage**, and **enemy passive ESM risk** constantly:
- **Stealth / LPI** lowers peak power and spreads spectrum energy so enemy RWR/ESM receivers struggle to spot your ship.
- **Balanced** divides array beam time evenly across 360°.
- **Burn-Through** focuses extra dwell time down the jamming bearing to punch through noise—starving your flanks and turning your radar into a bright ESM beacon.

## The Math Behind It

*(Calibrated tuning values marked `[Gameplay Estimate]`.)*

| Posture | Jammed Corridor | Off-Axis Flank Range | Enemy Passive ESM Power |
| --- | ---: | ---: | ---: |
| **`Stealth`** (`LPI`) | `0.78×` range (**−22%**) | `0.78×` range (**−22%**) | `0.30×` (**−70%**) |
| **`Balanced`** | `1.00×` | `1.00×` | `1.00×` |
| **`Burn-Through`** *(PESA)* | `3.0×` power | `0.62×` (**−38%**) | `2.60×` |
| **`Burn-Through`** *(AESA)* | `3.5×` power | `0.78×` (**−22%**) | `1.95×` |
| **`Burn-Through`** *(LPI)* | `3.5×` power | `0.80×` (**−20%**) | `1.60×` |

- **Worked example (AESA ship):** In **`Balanced`**, suppose a hostile jammer cuts your corridor detection down while flanking arcs hold `100%`. Switching to **`Burn-Through`** boosts corridor signal power **`3.5×`**, trims off-axis flanks to **`78%`** range, and raises enemy ESM power to **`1.95×`**.

![Radar Emission Posture Comparison — Stealth vs Balanced vs Burn-Through](images/ew/ew-radar-posture-diagram.png)

*Figure 3 — Polar comparison of **Stealth (LPI)**, **Balanced**, and **Burn-Through** envelopes and enemy ESM exposure rings.*

---

## What to Expect In-Game

### 1. Quick-Roster Bar (Top of Panel)
- **Vessels (2+ ships):** Click any ship card to switch without hunting on the map. Each mini-card shows a status dot (green = clear, red = jammed, amber = EMCON), active mode (`EMCON` / `FIXED` / `STEALTH` / `BAL` / `BURN`), and **`A S J`** indicators (Air radar, Surface radar, Jammer). Use **`Group:`** (**`EMCON`**, **`Stealth`**, **`Balanced`**, **`Burn`**) to command the entire task group at once.
- **Aircraft / Helicopters:** Shows your offensive EW aircraft (`JAM` / `ECO` / `CORR` / `EMCON` / `STBY` + live airspeed in **`kt`**).

### 2. `EMITTER POWER` Card
- **`EMCON`** — Turns all radars and jammers OFF (also mutes `Relay`).
- **`Air: ON/OFF`** & **`Surf: ON/OFF`** — Toggles all air-search or surface-search radars together.
- **`Relay: ON (links/max)`** *(relay-capable units only)* — Works even while radar-silent! See [Comms Relay](EW-Comms-Relay).
- **Individual Emitter Chips** — Click any chip (`Air`, `Surf`, `OECM`, `SSJ/DECM`, `DECM`) to flip just that single sensor or jammer ON/OFF.

### 3. `RADAR EMISSION POSTURE` & `Live Radar & Signature Impact`
- Click **`Stealth`**, **`Balanced`**, or **`Burn-Through`** *(greyed out on mechanical rotating dishes, and `Burn-Through` locks out on fighters sharing a single electrical bus with an active jammer)*.
- The 3 bars underneath (**`Jammed Corridor Detection`**, **`Off-Axis Flank Search`**, **`Enemy Passive ESM Risk`**) update instantly in nautical miles.

### 4. `Incoming Spectrum Picture`
- Top-right badge: **`SPECTRUM CLEAR`** (green), **`JAMMED @ BBB°`** (red), or **`EMI @ BBB°`** (amber).
- Shows hostile bearing & range loss (plus **`Sea-Level Look-Under`** when an airborne jammer is `≥ 3°` high), **Friendly Interference**, and **`Datalink / CEC`** status.
- **Hover over `Datalink / CEC`** to see exact per-peer **Direct Clear**, **Relayed (1-Hop)**, and **Disrupted** lists!
- Under enemy [Compass Call](EW-Compass-Call) jamming, a C2 disruption badge also appears here.

### 5. Reading the Tactical Map EW Overlay (`Alt+E` or Bottom-Right `EW`)

![Annotated Tactical Map EW Overlay](images/ew/ew-map-overlay-annotated.png)

*Figure 2 — Live `Ticonderoga CG-47` tactical map showing every overlay layer: **①** cyan radar coverage envelope, **②** red hostile jamming wedge, **③** collapsed burn-through notch, **④** purple self-screen/escort halo, and **⑤** dashed amber enemy ESM exposure ring.*

## In-Game Screenshots

*This chapter includes live annotated screenshots (`Figure 2`) and a posture diagram (`Figure 3`). Future update: add a live ship-panel screenshot capturing the `Task Group` quick-roster and `Datalink / CEC` hover tooltip.*
<!-- Future screenshot: ew-panel-ship-task-group-tooltip.png -->

---

[Next: Ch. 2 — Jammer Power Split, Focused Band & Surge →](EW-Panel-Focused-Band-and-Surge) · [EW Panel User Manual](EW-Panel-Guide) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
