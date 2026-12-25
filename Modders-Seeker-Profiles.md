# Seeker External Profiles (`seeker_profiles.ini`)

Use `seeker_profiles.ini` (or modular files under `<ModRoot>/seeker/*.ini`) to customize **RF seekers**, **IR/IIR seekers**, **expanding chaff clouds**, **active RF repeaters** (such as Nulka), and **IR flares/decoys** in SPEAR's **Seeker** pillar.

- **Starter template:** [`seeker_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/seeker_profiles.template.ini)
- **Verify in-game:** **`Ctrl+Shift+F7`** → check `RF / IR / CM / IRD / Clamped / Blocked` counts and click **Reload Profiles**.
- **Config section:** `[Seeker.ExternalProfiles]` in `BepInEx/config/com.spear.seapower.cfg` (`EnableExternalProfiles = true`, `AllowExternalOverrides = false`).

## File Placement & Syntax Notes

- Place `<ModRoot>/seeker_profiles.ini` next to `_info.ini`, or split files into `<ModRoot>/seeker/*.ini` (loaded alphabetically after `seeker_profiles.ini`). Files ending in `.template.ini` are skipped automatically.
- Use `;` or `#` for comments (do **not** use `//`).
- Every field is optional — later files replace only the fields they specify.
- Out-of-range numbers are clamped with a warning. Built-in IDs are protected unless `AllowExternalOverrides = true`.

| Section Header | Where `<id>` Comes From |
| --- | --- |
| `[RfSeeker:<id>]` | Ammunition INI filename **without** `.ini` (e.g., `my_mod_arh_missile`) |
| `[IrSeeker:<id>]` *(alias `[Seeker:<id>]`)* | Ammunition INI filename **without** `.ini` (e.g., `my_mod_iir_missile`) |
| `[Countermeasure:<id>]` | Countermeasure/decoy INI filename **without** `.ini` (supports both RF and IR decoy keys in the same section) |

## Minimal Copy-Paste Example

```ini
[RfSeeker:my_mod_arh_missile]
Generation = ModernMonopulsePd
Antenna = ElectronicallySteered
Band = X
GimbalHalfAngleDeg = 55
InsDriftDegPerMin = 0.05
ChaffRejectionScale = 1.25
HasGpsAidedIns = true
HasCollaborativeSwarm = false

[IrSeeker:my_mod_iir_missile]
IrGeneration = DualBandIir
IrRole = AirToAir
IrSlewRateDegPerSec = 60
IrGimbalHalfDeg = 45
IrTrackIfovHalfDeg = 1.5
IrTwoColorReject = 0.75
IrRiseTimeReject = 0.60
IrKinematicReject = 0.65
IrSunConeDeg = 12
IrDircmResist = 1.2
IrFlareResist = 1.5

[Countermeasure:my_mod_decoy]
Kind = ActiveRfRepeater
PeakRcsSqm = 12000
BloomSec = 1.5
SustainSec = 45
DecaySec = 10
LaunchOffsetMeters = 110
RepeaterRcsMult = 1.85
RepeaterMaxRcsSqm = 45000
```

## Section Reference

### `[RfSeeker:<id>]`

| Key | Valid Values / Clamped Bounds | Description |
| --- | --- | --- |
| `Generation` | `ConicalScan`, `EarlyMonopulsePd`, `ModernMonopulsePd`, `AesaDigital` | RF seeker processing generation. |
| `Antenna` | `Mechanical`, `ElectronicallySteered` | Dish/gimbal vs. electronically steered seeker array. |
| `Band` | `Vhf`, `Uhf`, `L`, `S`, `C`, `X`, `Ku`, `K`, `Ka` | Operating RF seeker frequency band. |
| `GimbalHalfAngleDeg` | Float `10`–`85` *(degrees)* | Maximum seeker off-boresight gimbal angle. |
| `InsDriftDegPerMin` | Float `0`–`1` *(deg/min)* | Mid-course inertial navigation drift rate during blind coast. |
| `ChaffRejectionScale` | Float `0.25`–`2.5` | Chaff/decoy resistance multiplier (`> 1.0` rejects chaff better). |
| `HasGpsAidedIns` | `true` \| `false` | Enables GPS-aided mid-course INS accuracy. |
| `HasCollaborativeSwarm` | `true` \| `false` | Marks collaborative swarm-capable RF seekers. |

### `[IrSeeker:<id>]` *(alias: `[Seeker:<id>]`)*

| Key | Valid Values / Clamped Bounds | Description |
| --- | --- | --- |
| `IrGeneration` | `RearAspectUncooled`, `RearAspectCooled`, `AllAspectCooledMwir`, `DualBandIir`, `ThermalContrastAsuw`, `ImagingIirAsuwLand` | Thermal/IIR seeker detector generation. |
| `IrRole` | `AirToAir`, `DualAirSurface`, `AntiShipIir`, `LandIirTerminal`, `DualPassiveRfIir`, `ExcludedNonThermal` | Primary engagement role. |
| `IrSlewRateDegPerSec` | Float `5`–`180` *(deg/sec)* | Maximum optical/gimbal slew rate. |
| `IrGimbalHalfDeg` | Float `5`–`90` *(degrees)* | Maximum off-boresight seeker tracking angle. |
| `IrTrackIfovHalfDeg` | Float `0.2`–`10` *(degrees)* | Instantaneous field-of-view half-angle while tracking. |
| `IrTwoColorReject` | Float `0`–`1` | Two-color spectral ratio flare rejection capability. |
| `IrRiseTimeReject` | Float `0`–`1` | Flare rise-time discrimination capability. |
| `IrKinematicReject` | Float `0`–`1` | Kinematic/separation flare rejection capability. |
| `IrSunConeDeg` | Float `0`–`45` *(degrees)* | Solar capture cone half-angle. |
| `IrDircmResist` | Float `0.25`–`4.0` | Resistance multiplier against active closed-loop laser DIRCM. |
| `IrFlareResist` | Float `0.25`–`4.0` | Overall flare resistance multiplier. |

### `[Countermeasure:<id>]`

RF and IR keys can be placed together in the same `[Countermeasure:<id>]` section for dual-spectral or multi-mode decoys.

**RF Countermeasure Keys**

| Key | Valid Values / Clamped Bounds | Description |
| --- | --- | --- |
| `Kind` | `NonRf`, `PassiveAirChaff`, `PassiveShipChaff`, `ActiveRfRepeater` | RF countermeasure behavior. |
| `PeakRcsSqm` | Float `0`–`100000` *(m²)* | Peak blooming RCS of the chaff cloud or decoy. |
| `BloomSec` | Float `0.05`–`30` *(seconds)* | Time to reach peak bloom. |
| `SustainSec` | Float `0`–`300` *(seconds)* | Time held near peak effectiveness. |
| `DecaySec` | Float `0.5`–`300` *(seconds)* | Dispersion/decay duration. |
| `LaunchOffsetMeters` | Float `0`–`500` *(meters)* | Initial deployment offset from the launching platform. |
| `RepeaterRcsMult` | Float `0.25`–`5.0` | RCS multiplier relative to protected ship (`ActiveRfRepeater` only). |
| `RepeaterMaxRcsSqm` | Float `100`–`150000` *(m²)* | Maximum repeater output cap (`ActiveRfRepeater` only). |

**IR Decoy / Flare Keys**

| Key | Valid Values / Clamped Bounds | Description |
| --- | --- | --- |
| `IrDecoyKind` | `None`, `AirMtvFlare`, `AirSpectralFlare`, `ShipIrDecoy`, `ShipMultiSpectralDecoy`, `RfOnlyDecoy` | Thermal decoy type. |
| `IrPeakIntensity` | Float `0`–`50` | Peak radiant intensity scale. |
| `IrMwirShare` | Float `0`–`1` | Fraction of energy emitted in the MWIR band. |
| `IrRiseSec` | Float `0.01`–`30` *(seconds)* | Flare ignition/rise time. |
| `IrSustainSec` | Float `0`–`300` *(seconds)* | Peak burn duration. |
| `IrDecaySec` | Float `0.1`–`300` *(seconds)* | Burnout/fade duration. |

## Technical Reference

- [RF Seeker Kinematics & External Profiles Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_2_KINEMATICS_COAST_SALVO.md)
- [Physical Chaff & Decoys Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_3_PHYSICAL_CHAFF.md)
- [IR/IIR Seekers & Decoys Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_5_IR_SEEKERS_AND_SPLIT.md)
- [Seeker Internal Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/README.md)

---

[← Back to For Modders](For-Modders) · [Seeker Pillar Guide](Seeker)
