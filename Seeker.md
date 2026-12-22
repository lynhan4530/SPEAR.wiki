# SPEAR Seeker

Realistic missile seeker physics across active radar (`ARH`), semi-active radar (`SARH`), and radio-command (`CMD`) guidance — replacing vanilla dice rolls, missing clutter math, and live-position cheats with authentic RF propagation, antenna kinematics, blind 3D INS coasting, and physical countermeasures.

## Feature Guides

- **[RF Propagation: Look-Down, Doppler Notch & Multipath](Seeker-RF-Propagation)** — Curved-earth look-down sea and land clutter, monostatic and bistatic Doppler notching, Rayleigh sea-skimmer multipath fading, wave-crest shadowing at Sea State 3+, and physical low-altitude interception retention.
- **[Antenna Kinematics, Blind 3D INS Coast & BOL Salvos](Seeker-Kinematics-INS-and-BOL)** — Flat-plate AESA scan loss vs. gimbaled planar arrays, cited mechanical gimbal limits, zero-cheat blind 3D INS extrapolation with IMU drift, post-pitbull datalink cueing (`[DL CUE]`), Bearing-Only salvo sector staggering, and LRASM collaborative swarming.
- **[Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)** — Zero-dice expanding chaff blooms with wind drift and sink, hovering active RF repeaters (`Nulka`, `Sealem`, `Siren`, `C-GEM`, `BriteCloud`), Doppler velocity filtering, leading-edge discrimination, EW jammer-to-chaff seduction, and smooth centroid pull into blind INS reacquire.

## Quick Controls

| Control / Panel | What It Shows / Does |
| --- | --- |
| **Native Missile Seeker Panel** | Click any in-flight RF missile to view its seeker tier (`Conical`, `Early PD`, `Modern PD`, `AESA`) and live tags: `[LOOK-DOWN]`, `[NOTCH]`, `[MULTIPATH]`, `[WAVE SHADOW]`, `[GIMBAL LIMIT]`, `[SCAN LOSS]`, `[DL CUE]`, `[COASTING X.Xs]`, `[REACQ]`, `[BOL GATE]`, `[SWARM]`, `[CHAFF]`, `[DECOY]`, `[JAM+CHAFF]`, `[CENTROID]`. |
| **`Ctrl+Shift+F7`** | Opens the **SPEAR Seeker Diagnostics** overlay showing live sea state, wind speed, active chaff/decoy clouds, seduction/coast/gimbal counters, **`BALLISTIC`** abort state, radial velocity vs. notch gate, and external profile reload. |
| **`F10 → SPEAR` / `Ctrl+Shift+F8`** | Opens the main SPEAR settings menu (`BepInEx/config/com.spear.seapower.cfg`). Toggle native badges via `[Seeker.UI] EnableNativeSeekerUiBadges`, verbose logs via `[Seeker.Diagnostics] VerboseLogging`, and mod overrides via `[Seeker.ExternalProfiles]`. |
| **Optional Modder Overrides** | Drop a `seeker_profiles.ini` (or `seeker/*.ini`) into an enabled mod folder to add or override RF seekers and countermeasures without touching vanilla files. |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/README.md)
