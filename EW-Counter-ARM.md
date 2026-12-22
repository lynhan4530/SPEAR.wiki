# Counter-ARM & Radar Blinking

Gives land SAM sites and ground radars realistic SEAD survival doctrine—auto-shutoff, 2-site radar blinking, smart self-defense triage, era-tiered warm-up times, and 3-generation ARM seeker physics using strictly observable cues.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, land SAM sites and ground radars suffer from a fatal habit: the moment an Anti-Radiation Missile (ARM) triggers an alert, vanilla AI alert logic actually turns **all** radars **on**—painting a giant bullseye straight onto the battery.

SPEAR's Counter-ARM system replaces that suicidal reflex with authentic SEAD survival behavior on **land SAM sites and ground radars** with **zero peeking** at hidden missile identities.

## How It Works in the Real World

Real integrated air-defense crews survive SEAD attacks through **emission discipline, teamwork, and triage**:

- **Shoot or shut down:** A modern anti-missile SAM battery (`Patriot`, `SA-10`, `SA-11`) with ammo can stay active to intercept the inbound ARM. A pure early-warning radar, an empty SAM site, or a legacy battery with no umbrella goes dark immediately and lets the missile starve.
- **2-site radar blinking:** Two allied radars positioned a few miles apart take turns radiating for short intervals. As the first radar shuts down, the second lights up—pulling early ARMs sideways back and forth until they run out of energy and miss wide.
- **Tube warm-up reality:** Switching a radar back on is never instant. Cold War vacuum-tube/magnetron sets need several seconds to re-stabilize before tracking again, creating a genuine tactical window for strike aircraft to slip through.
- **ARM seeker evolution:** Going dark defeats a 1960s Shrike outright, only partially spoils a HARM with inertial memory, and cannot stop a dual-mode MMW AARGM once it enters its terminal radar basket.

## The Math Behind It

### 1. Observable "Probable ARM" Gate

To avoid cheating against hidden missile names, crews classify a contact as a probable ARM strictly from observable kinematics *(Gameplay Estimate)*:

- **Speed:** **`≥ 750 kt`**
- **Heading offset toward site:** **`≤ 18°`**
- **Altitude gate:** **`≥ 1,000 ft`** while beyond **`8 nmi`**

### 2. Reaction, Dark, Blink & Era Warm-Up Timers

| Parameter | Calibrated Value *(Gameplay Estimate)* | Notes |
| --- | ---: | --- |
| **Crew reaction delay** | **`4–10 s`** | `Green 8–10 s` → `Ultra 4–5 s` |
| **Heavy-jamming delay** | **`+0–5 s`** | Added when site is jammed **`> 20%`** |
| **Auto-Shutoff dark duration** | **`20–45 s`** | Radars stay off before warm-up starts |
| **2-site blink interval** | **`14–18 s`** | Alternates with partner within `0.25–8 nmi` |
| **Legacy tube / magnetron warm-up** | **`6–9 s`** | Cold War search & fire-control sets |
| **Solid-state (1970s–80s) warm-up** | **`3.5–5.5 s`** | Transitional generation |
| **PESA warm-up** | **`1.5–3.0 s`** | Phased-array batteries |
| **AESA warm-up** | **`0.8–1.5 s`** | Modern digital arrays |

*(Compass Call C2 jamming adds an extra **`+2–8 s`** to Counter-ARM reaction and blink handoff timers; see [Compass Call C2 Attack](EW-Compass-Call).)*

### 3. 3-Generation ARM Seeker Physics

| ARM Generation | Representative Missiles | Behavior When Radar Goes Dark |
| --- | --- | --- |
| **Gen 1 — No Memory** | Shrike, Sidearm, Kh-28, Martel | Loses lock immediately and drifts **`1.6–2.4 nmi`** wide; easily seduced by 2-site blinking. |
| **Gen 2 — INS Memory** | Standard ARM, HARM, Kh-31P, Kh-58 | Coasts on inertial memory toward last known position; only relocks a blinking partner inside **`≤ 12°` / `3 nmi`**. |
| **Gen 3 — Dual-Mode MMW** | AARGM, AARGM-ER, Kh-31PD | Coasts to target basket and turns on a terminal millimeter-wave radar at **`≤ 5.0 nmi`**, forcing hard-kill defense. |

### Worked Example — `Green` Crew vs. `Ultra` Crew Under Heavy Jamming

Suppose a Cold War magnetron SAM site is jammed past **`20%`** when a probable ARM appears (`≥ 750 kt`, `≤ 18°` off bearing, `> 1,000 ft` outside `8 nmi`):

- **`Green` crew (worst case):** `10 s` reaction + `5 s` jamming delay = **`15 s`** before shutting down → **`30 s`** dark *(mid-range of `20–45 s`)* → **`9 s`** tube warm-up = **`54 s`** from detection to full tracking again.
- **`Ultra` crew (clean spectrum):** `4 s` reaction + `0 s` jamming delay = **`4 s`** to shut down → **`20 s`** dark → **`6 s`** warm-up = **`30 s`** total cycle.

Notice how pairing SEAD jamming with slower enemy crews stretches the vulnerable gap—and adds an even larger opening against a blinking pair!

## What to Expect In-Game

- **Doctrine modes** *(select any friendly land SAM or ground radar → **Radio Routine → Electronic Warfare**)*:
  - **`Off`** *(player default)*: Full manual control; never shuts down automatically.
  - **`Auto-Shutoff`**: Drops dark after reaction delay, waits `20–45 s`, then warms up by era.
  - **`Blinking`**: Alternates emissions every **`14–18 s`** with a nearby allied land radar (`0.25–8 nmi`). If an ARM salvo saturates every blinking site in a cluster, all sites abort blinking and drop dark together.
- **Smart land-site triage:**
  - *Stays ON:* Armed anti-missile SAMs (`Patriot`, `SA-10`, `SA-11`), sites facing non-ARM bombs/missiles, sites with hostile aircraft closing inside **`14 nmi`** while the ARM is far out, batteries guiding an outgoing SAM (until the ARM closes inside **`8 nmi`**), and legacy radars (`P-18`, `SA-2`) under an allied anti-missile umbrella (unless an ARM leaks inside **`8–10 nmi`**).
  - *Goes dark / blinks:* Pure search radars, empty SAMs, `Weapons Hold` sites, and uncovered legacy batteries.
- **Exact controls & overrides:** Click **`Apply Nearby`** to copy your mode to allied land sites within **`8 nmi`**. Manually switching a radar back on engages **`Manual Override`** until the threat clears, and strict **`EMCON`** always wins.
- **Honest scope limit:** Counter-ARM applies strictly to **land SAM sites and ground radars** (not ships or aircraft), and it cannot defeat a **Gen 3 MMW** seeker inside **`5.0 nmi`** once the terminal radar activates.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Land SAM site Electronic Warfare tab displaying the Counter-ARM Doctrine selector (`Off` / `Auto-Shutoff` / `Blinking`), `Apply Nearby` button, and active dark/warm-up countdown.*
<!-- Future screenshot: ew-counter-arm-doctrine-card.png -->

> **[Screenshot Placeholder]** *Two allied land radar sites alternating `Blinking` emissions while a Gen 1 Shrike drifts ~2 nmi wide off the battery.*
<!-- Future screenshot: ew-counter-arm-blinking-miss.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/EPIC_2_COUNTER_ARM.md)
