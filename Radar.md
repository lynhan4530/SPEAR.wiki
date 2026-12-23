# SPEAR Radar

Realistic radar physics across ships, submarines, land sites, and aircraft — replacing vanilla flat penalties and omnidirectional detection bubbles with real-world clutter, weather attenuation, fire-control track memory, planar array scan loss, physical sweep cadences, overhead blind cones, SNR-driven track uncertainty, and 3D passive chaff clutter.

Covers **1,254** pre-classified Vanilla and Workshop radars out of the box, with automatic classification for any new mod radar.

## Features

- **[Propagation, Clutter, Weather & FCR Memory](Radar-Propagation-and-Weather)** — Sea and land look-down clutter, clutter-gated Doppler notching, sea-skimmer multipath and wave-crest shadowing, size-aware ship and periscope sea clutter, ITU-R P.838-3 rain/snow/fog attenuation, and fire-control coast memory.
- **[Planar Array Scan Loss, Scan Cadence & Cone of Silence](Radar-Antenna-and-Scan)** — Off-boresight aperture loss across nine real-world array topologies, physical sweep speeds with 1-sweep electronic confirmation, and overhead plus AWACS underbelly cones of silence.
- **[Track Uncertainty, 2D/3D Altitude & Live Sensor Info](Radar-Tracking-and-Sensor-Info)** — Monopulse beamwidth and SNR/EW-driven track uncertainty rings, FCR lock tightening and coast expansion, true 2D altitude blindness, live `[DL CUE]` uplink coupling, and a physics-driven in-mission **Sensor Info** panel.
- **[Passive Chaff Clutter & CW Illuminator Shadowing](Radar-Passive-Chaff-Clutter)** — Symmetric 3D passive chaff ellipsoid clutter affecting both friendly and enemy radars, frequency-band dipole weights, moving-host Doppler vs. drifting clouds, STC standoff rolloff, and one-way CW/SARH illuminator beam attenuation.

## Quick Controls

| Control / Panel | What It Shows |
| --- | --- |
| **`F10 → SPEAR → Radar`** | Live enable/disable toggles for every radar realism layer and debug logging. |
| **`Ctrl+Shift+F6`** | Opens **SPEAR Radar Diagnostics** showing live sea state, precipitation, cloud top, catalog count, active passive chaff clouds, selected unit radar stats, and contact evaluation tags (`[LOOK-DOWN]`, `[NOTCH]`, `[MULTIPATH]`, `[WAVE]`, `[CLUTTER]`, `[RAIN]`, `[FOG]`, `[SCAN]`, `[BLIND]`, `[ZENITH]`, `[CHAFF]`). |
| **Config File** | `BepInEx/config/com.spear.seapower.cfg` under `[Radar.*]` sections (`[Radar.Propagation]`, `[Radar.Antenna]`, `[Radar.Tracking]`, `[Radar.UI]`). |
| **Modder Overrides** | Optional `radar_profiles.ini` (or `radar/*.ini`) in any mod folder to customize radar class, array layout, cant angle, elevation limits, sweep speed, or confirmation mode. |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/README.md)
