# SPEAR Seeker

Unified, zero-dice missile and guided-bomb seeker physics across **RF** (`ARH`, `SARH`, `RadioCommand`), **Optical** (`TV/EO`, `Laser`), and **Infrared** (`IR`, `IIR`) guidance — replacing vanilla dice rolls, missing weather/clutter math, and live-position cheats with real-world propagation, antenna/gimbal kinematics, blind 3D INS coasting, physical countermeasures, and active laser DIRCM.

Covers **990** pre-classified Vanilla and Workshop guided munitions, **27** countermeasures, and **59** laser designators out of the box, with automatic classification for any new mod weapon.

## Feature Guides

- **[RF Propagation: Look-Down, Doppler Notch & Multipath](Seeker-RF-Propagation)** — Curved-earth look-down sea and land clutter, monostatic and bistatic Doppler notching, Rayleigh sea-skimmer multipath fading, wave-crest shadowing at Sea State 3+, and physical low-altitude interception retention.
- **[Antenna Kinematics, Blind 3D INS Coast & BOL Salvos](Seeker-Kinematics-INS-and-BOL)** — Flat-plate AESA scan loss vs. gimbaled planar arrays, cited mechanical gimbal limits, zero-cheat blind 3D INS extrapolation with IMU drift, post-pitbull datalink cueing (`[DL CUE]`), Bearing-Only salvo sector staggering, and LRASM collaborative swarming.
- **[Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)** — Zero-dice expanding chaff blooms with wind drift and sink, hovering active RF repeaters (`Nulka`, `Sealem`, `Siren`, `C-GEM`, `BriteCloud`), Doppler velocity filtering, leading-edge discrimination, EW jammer-to-chaff seduction, and smooth centroid pull into blind INS reacquire.
- **[Optical Seekers: TV/EO Contrast & Two-Leg Laser Extinction](Seeker-Optical-TV-and-Laser)** — Two-leg 1.064 µm laser attenuation through clouds, rain, snow, fog, and sea spray; historically daylight-only targeting pods; overcast hard-blocks; airborne pod banking/body masking; TV/EO background contrast, dusk washout, and sun glare; honest datalink track errors; and optical gimbal/ballistic coasting.
- **[IR & IIR Seekers, Zero-Dice Flares & Active Laser DIRCM](Seeker-IR-and-IIR-Seekers)** — Six-tier IR/IIR air and anti-ship/land seekers, zero-dice spectral flare and ship-decoy competition, active closed-loop laser DIRCM (`LAIRCM`, `DAIRCM`, `CIRCM`, `101KS-O`) with 2-threat saturation, legacy reticle IRCM, sun spoofing, gimbal slew/coast, and verified non-thermal exclusions.

## Quick Controls

| Control / Panel | What It Shows / Does |
| --- | --- |
| **Native Missile Seeker Panel** | Click any in-flight guided weapon to view its seeker tier and live tags across RF (`[LOOK-DOWN]`, `[NOTCH]`, `[MULTIPATH]`, `[WAVE SHADOW]`, `[DL CUE]`, `[CHAFF]`, `[DECOY]`, `[JAM+CHAFF]`), Optical (`[CLOUD BLOCKED]`, `[DAY-ONLY POD]`, `[POD MASKED]`, `[SUN GLARE]`, `[LOW CONTRAST]`, `[WEATHER/HAZE]`, `[BEAM RIDER]`), IR (`[DIRCM]`, `[SUN LOCK]`, `[FLARE]`, `[IR DECOY]`, `[WX EXT]`), and shared kinematics (`[GIMBAL LIMIT]`, `[SCAN LOSS]`, `[CENTROID]`, `[COASTING]`, `[REACQ]`). |
| **`Ctrl+Shift+F7`** | Opens **SPEAR Seeker Diagnostics** showing live sea state, wind, active chaff/decoy clouds, CW illuminator attenuation (`Illum -X.XdB`), RF/Optical/IR telemetry tables, and external profile reload. |
| **`F10 → SPEAR` / `Ctrl+Shift+F8`** | Opens the main SPEAR settings menu (`BepInEx/config/com.spear.seapower.cfg`). Toggle native badges via `[Seeker.UI] EnableNativeSeekerUiBadges`, verbose logs via `[Seeker.Diagnostics] VerboseLogging`, and mod overrides via `[Seeker.ExternalProfiles]`. |
| **Optional Modder Overrides** | Drop a `seeker_profiles.ini` (or `seeker/*.ini`) into an enabled mod folder to add or override RF, Optical, or IR seekers and countermeasures without touching vanilla files. |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/README.md)
