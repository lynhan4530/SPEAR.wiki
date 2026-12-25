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

### 1. Task Group Quick-Roster & Group Actions *(Inside `⚙` Gear Hub)*
- Click **`⚙`** in the **`EW`** drawer header to jump between friendly ships or offensive EW aircraft without hunting on the map, or command the entire task group at once with **`Group:`** (**`EMCON`**, **`Stealth`**, **`Balanced`**, **`Burn`**).

### 2. `RADAR & EMCON` Controls
- **`EMCON`** — Turns all radars and jammers OFF (also mutes `RELAY`).
- **`AIR`** & **`SURF`** — Toggles all air-search or surface-search radars together.
- **`RELAY`** *(relay-capable units only; shows **`EMC`** when silent)* — Works even while radar-silent! See [Comms Relay](EW-Comms-Relay).
- **Split Radar Emitter Switches** — Individual search radars sit at the bottom of `RADAR & EMCON` (deduplicated `#1/#2/#3`); jammer pods sit at the bottom of `JAMMERS / EA`. Clicking an individual radar or pod wakes **only** that emitter without snapping back to `EMCON`.

### 3. Radar Posture & Live Impact Bars
- Click **`LPI`**, **`BAL`**, or **`BURN`** inside the recessed **`POSTURE`** tray *(mechanically scanned radars display **`FIXED`** and lock out `LPI`/`BURN`; fighters sharing one electrical bus with an active jammer also lock out `BURN`)*.
- The 3 bars below (**`CORR`**, **`FLANK`**, **`ESM RISK`**) update instantly in nautical miles.

### 4. Jamming Loss & `DL` Peer Datalink Status
- Top-right borderless status: **`● CLEAR`** (green), **`● JAM -X%`** (red), or **`● EMI -X%`** (amber).
- **Hover over `DL N`** to see exact per-peer **Direct Clear**, **Relayed (1-Hop)**, and **Disrupted** lists!
- Under enemy [Compass Call](EW-Compass-Call) jamming, a C2 disruption badge also appears.

### 5. Reading the Tactical Map EW Overlay (`Alt+E` or Bottom-Right `EW`)

![Annotated Tactical Map EW Overlay](images/ew/ew-map-overlay-annotated.png)

*Figure 2 — Live `Ticonderoga CG-47` tactical map showing every overlay layer: **①** cyan radar coverage envelope, **②** red hostile jamming wedge, **③** collapsed burn-through notch, **④** purple self-screen/escort halo, and **⑤** dashed amber enemy ESM exposure ring.*

## In-Game Screenshots

*This chapter includes live annotated screenshots (`Figure 2`) and a posture diagram (`Figure 3`). Future update: add a live ship-panel screenshot capturing the `Task Group` quick-roster and `Datalink / CEC` hover tooltip.*
<!-- Future screenshot: ew-panel-ship-task-group-tooltip.png -->

---

[Next: Ch. 2 — Jammer Power Split, Focused Band & Surge →](EW-Panel-Focused-Band-and-Surge) · [EW Panel User Manual](EW-Panel-Guide) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
