# DynamicIR — Thermal Signatures

SPEAR's DynamicIR replaces vanilla *Sea Power*'s flat, hardcoded infrared values with a unified dual-band (**MWIR 3–5 µm** + **LWIR 8–12 µm**) thermal model shared across aircraft, missiles, surface ships, surfaced submarines, helicopters, IRST/FLIR sensors, and infrared missile seekers.

Every unit emits realistic heat from its engines, funnels, fires, and supersonic airflow — and every infrared sensor and seeker reacts dynamically to aspect angle, clouds, ocean glint, night sky contrast, and the sun.

## Features

- **[Afterburner & Thermal Inertia](IR-Afterburner-and-Thermal-Inertia)** — Dual-band jet exhaust and supersonic Mach² skin heating with realistic spool-up/cool-down lag, stealth nozzle shielding, high-altitude stability, and numeric IR value parsing.
- **[Warships, Fires & Helicopters](IR-Warships-Fires-and-Helicopters)** — Propulsion-specific ship funnels (gas turbine, steam, diesel, nuclear/AIP), stealth exhaust cooling, intense all-aspect shipboard fire beacons, and HIRSS helicopter suppressors.
- **[Extended IRST & FLIR Ranges](IR-Extended-IRST-and-FLIR)** — Lifts vanilla's 15 nmi infrared sensor cap, auto-promotes mislabeled Workshop IRST/FLIR systems, and models early single-band MWIR vs. modern dual-band sensors.
- **[IR Seekers, Flares & DIRCM](IR-Seekers-Flares-and-DIRCM)** — Calibrated Gen 1–5 missile seekers, uncaged EMCON locks without radar, throttle- and stealth-aware flare resistance, plus a unit-level DIRCM equipment catalog. *(Active laser jamming is planned for a future update.)*
- **[Weather, Sea Glint & Chase the Sun](IR-Weather-Sea-Glint-and-Sun)** — Cold night sky contrast boost, band-dependent sunlit ocean clutter, cloud/precipitation attenuation with close-range burn-through, and true 4-tier solar seeker spoofing.

## Quick Controls

| Control / Setting | Purpose |
| --- | --- |
| **`Ctrl+Shift+F11`** or **`F10 → Dynamic IR`** | Opens the **Thermal Inspector** showing the selected unit's live MWIR/LWIR breakdown, 3-aspect detection ranges, mounted IR sensors, live IRST telemetry, DIRCM equipment entry, and missile launch-gate readout. |
| **`F10 → SPEAR`** or **`Ctrl+Shift+F8`** | Opens the main SPEAR menu with a **Diagnostics** button beside **IR** and master toggles. |
| **`BepInEx/config/com.spear.seapower.cfg`** | Master switches `[IR] Enabled = true` and `[IR.General] EnableDynamicIR = true`, plus per-feature toggles under `[IR.Parsing]`, `[IR.Sensors]`, `[IR.Seekers]`, `[IR.Countermeasures]`, and `[IR.Environment]`. |

## Quick At-a-Glance Comparison

| Aspect | Vanilla *Sea Power* | SPEAR DynamicIR |
| --- | --- | --- |
| **Aircraft heat on IRST/FLIR** | Completely ignored (hardcoded flat signature) | Live dual-band MWIR/LWIR by throttle, afterburner, aspect, speed, and stealth tier |
| **Throttle & AB transitions** | Instant jump between 5 discrete steps | Smooth exponential spool-up and nozzle cool-down lag |
| **Ships & helicopters** | Flat `1.0` for ships; flat offset for helicopters | Gas turbine vs. nuclear stacks, hull aspect, stealth cooling, fire beacons, and HIRSS |
| **IRST/FLIR max range** | Hard-capped at `15.0 nmi` base | Lifted to `50–88 nmi` (sensor-dependent), with Workshop IRST auto-detection |
| **IR seekers in overcast** | Harsh `0.001×` cliff (~10 m lock range) | Smooth weather attenuation with safe `0.80–1.15 nmi` burn-through |
| **Solar effects** | None | Band-aware sea glint, blinding glare, and Chase-the-Sun seeker spoofing |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/README.md)
