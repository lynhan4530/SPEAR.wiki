# Radar External Profiles (`radar_profiles.ini`)

Use `radar_profiles.ini` (or modular files under `<ModRoot>/radar/*.ini`) to override or define radar hardware classifications, phased-array layouts, scan cadences, elevation envelopes, and clutter/coast tuning for SPEAR's **Radar** pillar.

- **Starter template:** [`radar_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/radar_profiles.template.ini)
- **Verify in-game:** **`Ctrl+Shift+F6`** → inspect `Files / Applied / Warnings` and click **Reload Profiles**.
- **Config section:** `[Radar.External]` in `BepInEx/config/com.spear.seapower.cfg` (`EnableExternalProfiles = true`, `AllowExternalOverrides = true`).

## File Placement & Syntax Notes

- Place `<ModRoot>/radar_profiles.ini` next to `_info.ini`, or split files into `<ModRoot>/radar/*.ini` (loaded alphabetically after `radar_profiles.ini`). Files ending in `.template.ini` are skipped automatically.
- Supports `;`, `#`, and `//` comments.
- Only include the keys you want to change — omitted keys keep their catalog or auto-classified values. Later files merge into earlier overrides for the same radar ID.
- Note that unlike CEC, EW, and Seeker, `Radar.External.AllowExternalOverrides` defaults to `true`.

| Section Header | Where `<id>` Comes From |
| --- | --- |
| `[Radar:<id>]` | Exact `sensors.ini` radar section name (e.g., `Example_AESA_Search`) |

## Minimal Copy-Paste Example

```ini
[Radar:Example_AESA_Search]
AntennaKind = Aesa
SignalClass = ModernDigitalPd
Band = S-Band
Is3D = true
IsAwacs = false
ArrayTopology = FourFaceFixed
FaceCantDeg = 15
MaxElevationDeg = 70
NotchHalfWidthKt = 28
LookdownSeaScale = 1.0
LookdownLandScale = 1.0
MultipathResistance = 0.80
FcrCoastSeconds = 3.5

[Radar:Example_MPA_Periscope_Radar]
AntennaKind = Mechanical3D
SignalClass = Mti
Band = X-Band
Is3D = true
IsMaritimePeriscopeOptimized = true
FcrCoastSeconds = 2.0

[Radar:Example_Slaved_CW_Illuminator]
AntennaKind = Mechanical3D
SignalClass = Mti
Band = X-Band
IsSlavedIlluminator = true
```

## Key Reference (`[Radar:<id>]`)

| Key | Valid Values / Clamped Bounds | Description |
| --- | --- | --- |
| `AntennaKind` | `Mechanical2D`, `Mechanical3D`, `Pesa`, `Aesa` *(aliases: `Mech2D`/`2D`, `Mech3D`/`3D`)* | Physical antenna architecture. |
| `SignalClass` | `NonCoherentPulse`, `Mti`, `EarlyPulseDoppler`, `ModernDigitalPd` *(aliases: `Pulse`, `EarlyPD`/`PD`, `DigitalPD`/`DigPD`)* | Signal processing tier (controls look-down clutter rejection and Doppler notching). |
| `Band` | `Vhf`, `Uhf`, `L`, `S`, `C`, `X`, `Ku`, `K`, `Ka` *(also accepts `S-Band`, `I-Band`, `J-Band`, `MMW`, etc.)* | Radar operating frequency band. |
| `Is3D` | `true` \| `false` *(also `1`/`0`, `yes`/`no`)* | Marks whether the radar measures target altitude directly (2D-only radars mask airborne altitude). |
| `IsAwacs` | `true` \| `false` | Enables AWACS-specific zenith/underbelly blind cone and airborne search handling. |
| `IsSlavedIlluminator` | `true` \| `false` | Marks dedicated slaved CW/SARH illuminators (e.g., SPG-62 style). |
| `IsMaritimePeriscopeOptimized` | `true` \| `false` | Gives maritime patrol radars improved periscope/sea-clutter performance. |
| `NotchHalfWidthKt` | Float `>= 0` *(knots)* | Clutter-gated Doppler notch half-width. Values `<= 0.1` disable the Doppler notch. |
| `LookdownSeaScale` | Multiplier `0.25`–`1.5` | Scales baseline sea look-down retention (final floor clamped `0.15`–`1.0`). |
| `LookdownLandScale` | Multiplier `0.25`–`1.5` | Scales baseline land look-down retention (final floor clamped `0.12`–`1.0`). |
| `MultipathResistance` | Float `0.0`–`0.95` | Resistance to low-altitude over-water multipath fading. |
| `FcrCoastSeconds` | Float `0.5`–`6.0` *(seconds)* | Fire-control radar memory coast duration after losing lock. |
| `ArrayTopology` | `None`, `SingleFixedFace`, `RepositionableFace`, `FourFaceFixed`, `SixFaceFixed`, `ThreeFaceFixed`, `SideLookingEndfire`, `SideLookingDual`, `RotatingPhasedArray` *(aliases: `Dish`/`Mechanical`, `SingleFace`, `Swashplate`, `4Face`/`6Face`/`3Face`, `MESA`, `Erieye`, `RotPA`)* | Phased-array face geometry used for off-boresight scan loss and blind zones. |
| `FaceAzimuthOffsetDeg` | Float *(degrees)* | Azimuth offset of the primary array face relative to platform bow/nose. |
| `FaceCantDeg` | Float `-30`–`45` *(degrees)* | Upward/downward tilt of planar array faces. |
| `ElevationRollOffStartDeg` | Float `0`–`(MaxElevationDeg - 1)` | Elevation angle where beam roll-off begins before reaching the zenith cone. |
| `MaxElevationDeg` | Float `10`–`90` *(degrees)* | Maximum elevation coverage angle (defines overhead cone of silence). |
| `NominalSweepPeriodSec` | Float `0.5`–`30.0` *(seconds)* | Physical antenna rotation/scan revisit period. |
| `UsesSingleSweepConfirm` | `true` \| `false` | `true` enables 1-sweep electronic confirmation; `false` uses 2-sweep confirmation. |

## Technical Reference

- [Radar Propagation Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_1_RADAR_PROPAGATION.md)
- [Radar Antenna & Scan Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/PHASE_2_ANTENNA_AND_SCAN.md)
- [Radar Internal Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Radar/README.md)

---

[← Back to For Modders](For-Modders) · [Radar Pillar Guide](Radar)
