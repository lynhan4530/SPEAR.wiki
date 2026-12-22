# Compass Call C2 Attack

Lets dedicated command-and-control attack aircraft like the `EC-130H` and `EA-37B Compass Call` trade radar jamming for deep enemy comms and datalink disruption—slowing reaction times, breaking remote cueing, and forcing air defenses to fight blind and isolated.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, electronic warfare only targets radar screens. Command-and-control links, voice radios, and off-board track sharing are magically invulnerable—so enemy air defenses always coordinate seamlessly, launch CAP and strikes on schedule, and cue distant batteries from AWACS even with a dedicated Compass Call aircraft circling overhead.

SPEAR adds a full C2 Attack model so disrupting the **radio glue** between enemy units becomes just as decisive as blinding their radars.

## How It Works in the Real World

Modern integrated air defenses rely on constant chatter: radar plots sent to command posts, SAM batteries receiving off-board target cues from AEW aircraft, fighters getting scramble vectors, and blinking radars coordinating handoffs.

Compass Call aircraft sit safely at standoff range and pour high-power digital jamming straight into those communications bands. Instead of wiping a single radar dish off the map, they clog the enemy's **OODA loop** (Observe–Orient–Decide–Act)—first making crews sluggish, then severing remote target sharing, and finally isolating individual ships and SAM sites onto whatever their own local sensors can see.

## The Math Behind It

### 1. EA Mission Modes

| Mission Mode | C2 Disruption Share | Radar Jamming Share | Map Overlay Colors | Best Used When |
| --- | ---: | ---: | --- | --- |
| **C2 Attack** | **100%** | **0%** | Amber & violet | Isolating enemy IADS, delaying CAP/strike launches, or breaking SAM coordination from standoff. |
| **Hybrid** | **65%** | **65%** | Teal & amber | Supporting a strike package entering radar range needing both C2 friction and radar screening. |
| **Radar EA** | **0%** | **100%** | Standard EW colors | Pure radar jamming and escort screening. |

### 2. Disruption Load Thresholds & Penalties

Every half second, active C2 jammers accumulate disruption load on eligible hostile units inside range and line of sight (multiple jammers stack). All ceilings and timers are calibrated **Gameplay Estimate** tuning figures:

| Disruption Level | Load Threshold | Key Combat Penalties |
| --- | ---: | --- |
| **Light** | **`≥ 0.35`** | Slower target orientation and sensor acquisition (scaled by unit OODA difficulty). |
| **Heavy** | **`≥ 0.75`** | Loses an orientation slot; blocks **remote orientation, datalink broadcast, and target deconfliction**; AI CAP/strike launch checks delayed **`20 s`**; breaks land blinking beyond `5 nmi`. |
| **Severe (Isolated)** | **`≥ 1.20`** | Orientation slots cut in half; restricted to **local plot only** (no off-board AWACS/scout targeting); AI CAP/strike launch checks delayed **`45 s`**; alert radar activation deferred **`15–30 s`** *(unless an inbound weapon is positively identified)*. |

- **Maximum OODA multipliers:** Orientation delay up to **`2.50×`** (`OrientMult`); sensor acquisition delay up to **`1.85×`** (`AcqMult`).
- **Counter-ARM synergy:** Adds **`+2–8 s`** to enemy Counter-ARM reaction and blink handoff timers (see [Counter-ARM & Radar Blinking](EW-Counter-ARM)).
- **SATCOM resilience:** Units with explicit SATCOM links cap their C2 load at **`0.74`** (`SatcomMax`)—stopping just shy of `Heavy` (`0.75`) so a single C2 jammer cannot push them into `Severe` isolation.
- **Friendly 1-hop relay relief:** An active, unjammed 1-hop relay to a non-isolated peer clamps a `Severe` victim down to **`1.15`** (restoring off-board track sharing as amber **`Heavy`** while local OODA friction remains; see [Anti-Jam Comms & Relay](EW-Comms-Relay)).

### Worked Example — `SATCOM`-Equipped Cruiser vs. Unprotected Picket Ship

Suppose an `EA-37B` in **`C2 Attack`** (`100% / 0%`) builds **`1.40`** raw C2 load on two enemy ships at the same range:

1. **Unprotected picket ship:** `1.40 ≥ 1.20` → hits **`Severe (Isolated)`**! Orientation slots halve, off-board AWACS targeting cuts off, AI launch checks stall **`45 s`**, and alert radars defer **`15–30 s`**.
2. **If a flank `E-2C` establishes a clean 1-hop relay:** Effective load clamps to **`1.15`** (`< 1.20`)—stepping the ship back to **`Heavy`** so off-board tracks return, though its local OODA slowdown and **`20 s`** launch delay persist.
3. **`SATCOM`-equipped cruiser:** Load caps at **`0.74`** (`< 0.75`)—it suffers **`Light`** OODA friction without losing off-board cueing or remote datalink broadcast.

## What to Expect In-Game

- **Switching modes doesn't auto-transmit:** Changing **`EA MISSION MODE`** selects how your transmitter splits its power, so you still issue a standard offensive jam order when ready. Your manual mode always overrides AI automation.
- **Exact UI labels & feedback:**
  - Select a friendly C2-capable aircraft → **Radio Routine → Electronic Warfare → `EA MISSION MODE`** (above Pod Strategy) → choose **`C2 Attack`**, **`Hybrid`**, or **`Radar EA`**.
  - On your jammer, the EW status line tracks how many hostile units are currently disrupted and how many have hit **`Severe`**.
  - Toggle **`Alt+E`** (or bottom-right **`EW`**) to display amber/violet (`C2 Attack`) or teal/amber (`Hybrid`) corridors on the tactical map.
  - When *you* are hit, check **`Incoming Spectrum Picture`** for a **`C2`** badge (turning amber **`Heavy (Relay holding off-board link · local OODA slowed)`** if a friendly relay is keeping your network alive).
- **Tactical play:** Open an air raid in **`C2 Attack`** to isolate enemy air defenses and stall CAP scrambles; shift to **`Hybrid`** once strikers enter SAM engagement rings. Pair with SEAD—breaking blinking coordination beyond `5 nmi` makes HARM/AARGM salvos deadlier.
- **Honest scope limit:** Pure **`C2 Attack`** applies **0%** radar jamming, so don't expect it to screen strike jets from fire-control tracking radars—switch to **`Hybrid`** or bring an `EA-18G` escort when radars lock on.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Electronic Warfare panel for an `EA-37B` showing the `EA MISSION MODE` buttons (`C2 Attack` / `Hybrid` / `Radar EA`) alongside amber/violet C2 corridors on the tactical map (`Alt+E`).*
<!-- Future screenshot: ew-compass-call-mode-overlay.png -->

> **[Screenshot Placeholder]** *`Incoming Spectrum Picture` badge showing a disrupted unit stepped back to amber `Heavy (Relay holding off-board link · local OODA slowed)` via a flanking airborne relay.*
<!-- Future screenshot: ew-compass-call-relay-relief.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Anti-Jam Comms & Relay](EW-Comms-Relay) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/COMPASS_CALL_C2_ATTACK.md)
