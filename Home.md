# SPEAR Wiki

Welcome to the player documentation for **SPEAR** (*Sea Power: Enhanced All-Domain Realism*) — an all-in-one realism overhaul combining **DynamicRCS**, **DynamicIR**, **CEC**, **DynamicEW**, **Radar**, **Seeker**, and **CIC** into a single unified package with zero `.ini` overrides.

Every feature below has its own dedicated guide covering **what vanilla *Sea Power* does**, **how it works in the real world**, **the math behind it** (with worked examples), **what to expect in-game**, and **screenshot placeholders**.

## Start Here

- [Getting Started](Getting-Started) — Installation, load order, mod compatibility (Standalones & DCM), hotkeys, and settings
- [Pillars Overview](Pillars-Overview) — Quick summary of all 7 active SPEAR modules

## All Feature Guides (45 Pages Across 7 Modules + Unit Reference)

### [DynamicRCS](DynamicRCS) — Radar Signatures (5)
- [External Stores & Loadouts](RCS-External-Stores-and-Loadouts)
- [3D Aspect & Banking](RCS-3D-Aspect-and-Banking)
- [Internal Weapon Bay Bloom](RCS-Internal-Weapon-Bay-Bloom)
- [Missile Plumes & Chaff](RCS-Missile-Plumes-and-Chaff)
- [Stealth Warships & Damage](RCS-Stealth-Warships-and-Damage)

### [DynamicIR](DynamicIR) — Thermal Signatures & IRST (5)
- [Afterburner & Thermal Inertia](IR-Afterburner-and-Thermal-Inertia)
- [Warships, Fires & Helicopters](IR-Warships-Fires-and-Helicopters)
- [Extended IRST & FLIR Ranges](IR-Extended-IRST-and-FLIR)
- [Thermal Feed for Seekers, Flares & DIRCM](IR-Seekers-Flares-and-DIRCM)
- [Weather, Sea Glint & Chase the Sun](IR-Weather-Sea-Glint-and-Sun)

### [CEC](CEC) — Network Datalink (6)
- [4-Tier Datalink Sharing](CEC-4-Tier-Datalink-Sharing)
- [Aegis Terminal Illumination Time-Sharing](CEC-Aegis-Time-Sharing)
- [Realistic Datalink Horizons & 1-Hop Relay](CEC-Datalink-Horizons-and-Relay)
- [Progressive Radar Damage](CEC-Progressive-Radar-Damage)
- [Repair Recovery](CEC-Repair-Recovery)
- [Equipment Diagnostics Panel](CEC-Equipment-Diagnostics)

### [DynamicEW](DynamicEW) — Electronic Warfare, RWR & ELINT (14)
- [EW Panel User Manual (Illustrated Hub)](EW-Panel-Guide)
  - [Ch. 1 — Emitter Power, Radar Posture & Map Overlay](EW-Panel-Radar-and-Emitters)
  - [Ch. 2 — Jammer Power Split, Focused Band & Surge](EW-Panel-Focused-Band-and-Surge)
  - [Ch. 3 — Racetrack Orbit Patterns & Anchor Modes](EW-Panel-Racetrack-Orbits)
  - [Ch. 4 — 3D Profile, ELINT, Map Layers & Coordination](EW-Panel-Tools-and-Coordination)
- [Directional Jamming & Era Separation](EW-Directional-Jamming-and-Eras)
- [Terminal Missile Defense & Escort Bubbles](EW-Terminal-Defense-and-Escorts)
- [Airborne Power, 3D Cones & Cooperative EW](EW-Airborne-Power-3D-and-Coop)
- [Counter-ARM & Radar Blinking](EW-Counter-ARM)
- [Auto-EW Crew & AI EW Doctrine](EW-Auto-EW-Crew)
- [Compass Call C2 Attack](EW-Compass-Call)
- [Anti-Jam Comms & 1-Hop Datalink Relay](EW-Comms-Relay)
- [Passive ESM & Live ELINT Panel](EW-ELINT-and-ESM)
- [RWR & Missile Launch Warnings (MAWS)](EW-RWR-and-Missile-Warnings)

### [Radar](Radar) — Search & Fire-Control Radar (4)
- [Propagation, Clutter, Weather & FCR Memory](Radar-Propagation-and-Weather)
- [Planar Array Scan Loss, Scan Cadence & Cone of Silence](Radar-Antenna-and-Scan)
- [Track Uncertainty, 2D/3D Altitude & Live Sensor Info](Radar-Tracking-and-Sensor-Info)
- [Passive Chaff Clutter & CW Illuminator Shadowing](Radar-Passive-Chaff-Clutter)

### [Seeker](Seeker) — RF, Optical & IR/IIR Missile Seekers (5)
- [RF Propagation (Look-Down, Notch & Multipath)](Seeker-RF-Propagation)
- [Antenna Kinematics, Blind 3D INS Coast & BOL Salvos](Seeker-Kinematics-INS-and-BOL)
- [Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)
- [Optical Seekers (TV/EO Contrast & Two-Leg Laser Extinction)](Seeker-Optical-TV-and-Laser)
- [IR & IIR Seekers, Zero-Dice Flares & Active Laser DIRCM](Seeker-IR-and-IIR-Seekers)

### [CIC](CIC) — Combat Information Center & OODA Loop (3)
- [Datalink Tiers, Battle Damage & EW Disruption](CIC-Datalink-Tiers-and-Battle-Damage)
- [Observable Threat Perception & Surface Orient Lane](CIC-Threat-Perception-and-Surface-Lane)
- [Save/Load Persistence & Live OODA Board](CIC-Save-Load-and-OODA-Board)

### [Unit Reference](Unit-Reference) — Native Encyclopedia & Sensor Info Stat Cards (3)
- [Platform Stat Cards & Loadout-Reactive Signatures](Unit-Reference-Platform-Cards)
- [Weapon & Missile Guidance Templates](Unit-Reference-Weapon-Templates)
- [Sensor Reference & Live In-Mission Sensor Info](Unit-Reference-Sensor-Info)

## For Modders

- **[Custom `.ini` Profile Guides](For-Modders)** — Zero-code, zero-DLL external profiles for Workshop ships, aircraft, radars, jammers, missiles, and decoys
  - [CEC Profiles (`cec_profiles.ini`)](Modders-CEC-Profiles)
  - [EW Profiles (`ew_profiles.ini`)](Modders-EW-Profiles)
  - [Radar Profiles (`radar_profiles.ini`)](Modders-Radar-Profiles)
  - [Seeker Profiles (`seeker_profiles.ini`)](Modders-Seeker-Profiles)

## Repository & Technical Reference

- **[SPEAR on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3861854208)**
- [SPEAR GitHub Repository](https://github.com/lynhan4530/SPEAR) (GPLv3 open source & full development roadmap)
- [Changelog](https://github.com/lynhan4530/SPEAR/blob/main/CHANGELOG.md)
- [Internal Developer Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/README.md) — Architecture, specs, QA matrices, and contributor notes
