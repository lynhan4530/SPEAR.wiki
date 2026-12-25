# DynamicEW — Electronic Warfare, RWR & ELINT

DynamicEW replaces *Sea Power*'s flat, omnidirectional jamming bubbles and truth-leaking warnings with directional RF beams, era-accurate radar and missile resistance, airborne power and 3D cone geometry, realistic RWR/ESM/MAWS threat warnings, anti-ARM survival doctrine, human-paced crew automation, C2 attack, anti-jam relaying, and live passive ELINT.

Everything in DynamicEW runs symmetrically for both player and AI forces using observable physics—no hidden peeking at enemy unit data.

## Features

- **Electronic Warfare drawer user manual** — Illustrated walkthrough of the 4-tab right-edge rail (**`EW` · `3D` · `ELINT` · `ORBIT`**) and all controls (`EMCON`, `LPI`/`BAL`/`BURN`, `WIDE`/`SPOT`, `SPLIT`/`CORR`/`ECO`, `SURGE`, `ORBIT`, `ELINT`, `3D`, `Shot Caller`, and `Counter-ARM`). → [EW Panel User Manual](EW-Panel-Guide)
  - [Ch. 1 — Emitter Power, Radar Posture & Map Overlay](EW-Panel-Radar-and-Emitters)
  - [Ch. 2 — Jammer Power Split, Focused Band & Surge](EW-Panel-Focused-Band-and-Surge)
  - [Ch. 3 — Racetrack Orbit Patterns & Anchor Modes](EW-Panel-Racetrack-Orbits)
  - [Ch. 4 — 3D Profile, ELINT, Map Layers & Coordination](EW-Panel-Tools-and-Coordination)
- **Directional jamming & era separation** — Focused mainlobe/sidelobe beams, finite transmitter power split across bands, friendly co-band EMI, LPI/Balanced/Burn-Through radar postures, and Cold War vs. AESA resistance. → [Directional Jamming & Eras](EW-Directional-Jamming-and-Eras)
- **Terminal missile defense & escort bubbles** — Continuous burn-through, wide-miss soft-kills, unified jammer + chaff seduction, escort cover bubbles, thermal Jammer Surge, and multi-salvo channel saturation. → [Terminal Defense & Escorts](EW-Terminal-Defense-and-Escorts)
- **Airborne power, 3D cones & cooperative EW** — Ram-air turbine speed scaling, fuel drag, shared fighter electrical buses, overhead cones of silence, bank masking, multi-beam AESA splits, Racetrack Orbits, and Shot Caller coordination. → [Airborne Power, 3D & Co-op](EW-Airborne-Power-3D-and-Coop)
- **Counter-ARM & radar blinking** — Land SAM sites and ground radars automatically go dark, warm up by era, or blink in pairs against Gen 1–3 anti-radiation missiles using smart self-defense triage. → [Counter-ARM & Radar Blinking](EW-Counter-ARM)
- **Auto-EW Crew & AI EW doctrine** — Human-paced crew automation for radar posture, focus bands, airborne pods, Quiet Jamming, and thermal-safe Surge with instant per-control manual overrides. → [Auto-EW Crew & AI Doctrine](EW-Auto-EW-Crew)
- **Compass Call C2 attack** — Specialized aircraft trade radar jamming for enemy command-and-control disruption, slowing reaction loops, blocking remote cueing, and breaking SAM coordination. → [Compass Call C2 Attack](EW-Compass-Call)
- **Anti-jam comms & 1-hop datalink relay** — Per-standard datalink horizons, airborne and warship 1-hop OTH/anti-jam relaying, covert radar-silent forwarding, Compass Call isolation relief, and huntable relay ELINT. → [Anti-Jam Comms & Relay](EW-Comms-Relay)
- **Passive ESM & Live ELINT panel** — Progressive passive classification, Live/History intercept tables, warning filters, player notes, multi-platform triangulation, and Look-through listening modes. → [Live ELINT & Passive ESM](EW-ELINT-and-ESM)
- **RWR & Missile Launch Warnings (MAWS)** — Physically gated `LOCK`, `LAUNCH`, `PITBULL`, and equipment-gated `MAWS` warnings with crisp 2D tactical map cones, coarse-receiver error arcs, procedural selected-unit RWR tones, fixed alert cadences, and full AI parity. → [RWR & Missile Launch Warnings](EW-RWR-and-Missile-Warnings)

## Quick Controls

- **Unit EW Controls:** Click the right-edge **`EW`** rail tab (or **Radio Routine → Electronic Warfare**). Open **`⚙`** in the header for Fleet Default, Group Quick Actions, **Auto-EW** (`Apply Grp` / `Unlock`), **Shot Caller**, and Task Group roster.
- **3D Profile & Live ELINT:** Click **`3D`** or **`ELINT`** on the right-edge rail (click **`POP OUT`** on any tab to float it as a draggable, resizable window; **`DOCK`** returns it to the rail).
- **Racetrack Orbit:** Select any friendly aircraft and click **`ORBIT`** on the right-edge rail (or right-click → **Racetrack Orbit ▸**).
- **Map EW Overlay:** Click the bottom-right **`EW`** button (turns amber **`EW !`** on tight-formation ship EMI) or press **`Alt+E`**.
- **Diagnostics & Settings:** Press **`Ctrl+Shift+F12`** (or open **`F10 → Dynamic EW`**) for EW diagnostics, and **`Ctrl+Shift+F8`** (or **`F10 → SPEAR`**) for the main SPEAR menu.
- **DCM / Pacific 2027 Coexistence:** Automatically yields macro jammer positioning and ON/OFF holds on DCM-managed units (`[EW.Compatibility] YieldJammerControlToDcm = true`) while keeping all SPEAR EW physics, Surge, C2 Attack, and ELINT active.

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)
