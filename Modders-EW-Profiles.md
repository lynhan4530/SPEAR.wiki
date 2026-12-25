# EW External Profiles (`ew_profiles.ini`)

Use `ew_profiles.ini` (or modular files under `<ModRoot>/ew/*.ini`) to define custom ECM jammers, multi-face conformal EW arrays, Compass Call-style C2 attack platforms, ESM receiver tiers, and airborne power buses for SPEAR's **DynamicEW** pillar.

- **Starter template:** [`ew_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/ew_profiles.template.ini)
- **Verify in-game:** **`Ctrl+Shift+F12`** → inspect loaded counts & warnings and click **Reload External Profiles**.
- **Config section:** `[EW]` in `BepInEx/config/com.spear.seapower.cfg` (`EnableExternalEwProfiles = true`, `AllowExternalEwOverrides = false`).

## File Placement & Syntax Notes

- Place `<ModRoot>/ew_profiles.ini` next to `_info.ini`, or split files into `<ModRoot>/ew/*.ini` (loaded alphabetically after `ew_profiles.ini`). Files ending in `.template.ini` are skipped automatically.
- Use `;` or `#` for comments (do **not** use `//`).
- Built-in verified `[ECM:...]` and `[ESM:...]` entries are protected by default when `AllowExternalEwOverrides = false`. Custom `[Airframe:<id>]` entries always register.

| Section Header | Where `<id>` Comes From |
| --- | --- |
| `[ECM:<id>]` | Exact ECM sensor section/system name in your unit |
| `[ESM:<id>]` | Exact ESM/RWR receiver name (normalized ignoring `AN/`, `_`, `-`, spaces, and parentheses) |
| `[Airframe:<id>]` | Aircraft INI filename **without** `.ini` |

## Minimal Copy-Paste Example

```ini
[ECM:my_compass_call_port]
CopyFrom = AN/ALQ-249
Architecture = MultiBeamAESA
SimultaneousBands = 3
DefaultCoverRangeNm = 12.0
PowerSource = AirborneInternalGen
Capabilities = C2Attack
DefaultEaMode = C2Attack
C2PowerScale = 1.0
ArrayGroup = MyCompassCallSuite
SectorDeg = -150, -30

[ECM:my_compass_call_starboard]
CopyFrom = my_compass_call_port
SectorDeg = 30, 150

[ESM:my_compass_call_esm]
Tier = Wideband

[Airframe:my_compass_call_aircraft]
BusClass = HeavyApuBus
Capabilities = C2Attack
DefaultEaMode = C2Attack
```

## Section Reference

### `[ECM:<id>]`

| Key | Type / Bounds | Default *(no `CopyFrom`)* | Description |
| --- | --- | --- | --- |
| `CopyFrom` | ECM ID | *(none)* | Inherit all fields from an existing built-in or earlier-loaded external ECM profile. Unknown targets skip the section with a warning. |
| `Architecture` | `Barrage` \| `Spot` \| `Deceptive` \| `MultiBeamAESA` | `Barrage` | Jammer modulation and multi-beam architecture. |
| `SimultaneousBands` | Integer `1`–`4` | `1` | Frequency bands jammed at full power before power splitting (clamped if out of range). |
| `DefaultCoverRangeNm` | Float `0`–`20` | `0` | Escort screening bubble radius in nautical miles (clamped). |
| `PowerSource` | `ShipOrLand` \| `AirborneInternalGen` \| `AirborneRatPod` | `ShipOrLand` | Electrical power source model (airborne generator vs. airspeed-driven RAT pod). |
| `Capabilities` | Flags *(comma-separated)* | `None` | `None` or `C2Attack` (enables Hybrid and C2 Attack modes). |
| `DefaultEaMode` | `RadarEa` \| `Hybrid` \| `C2Attack` | `RadarEa` | Starting EA mode. Forced back to `RadarEa` with a clamp warning if `C2Attack` capability is missing. |
| `C2PowerScale` | Float `0.5`–`1.5` | `1.0` | Scaling multiplier for C2/datalink attack power (clamped). |
| `ArrayGroup` | String | *(none)* | Optional logical suite name uniting multiple conformal array faces (port/starboard/nose/tail) with damage-aware sector routing. |
| `SectorDeg` | `min, max` *(degrees)* | Full 360° | Body-relative azimuth sector (`0` = nose, `+90` = starboard, `-90` = port, `±180` = tail). Wraps cleanly across `±180°` (e.g., `150, -150` or `150, 210`). Span must be `> 0.1°` and `<= 360°`. |

### `[ESM:<id>]`

| Key | Valid Values | Description |
| --- | --- | --- |
| `Tier` | `Analog` \| `EarlyDigital` \| `Wideband` | Required. Controls passive receiver sensitivity, intercept capability, and ELINT fidelity. |

### `[Airframe:<id>]`

| Key | Valid Values | Default | Description |
| --- | --- | --- | --- |
| `BusClass` | `None` \| `TacticalFighterBus` \| `HeavyApuBus` | `None` | Shared airborne electrical/cooling bus class. |
| `Capabilities` | `None` \| `C2Attack` *(comma-separated)* | `None` | Airframe-level EA capabilities. |
| `DefaultEaMode` | `RadarEa` \| `Hybrid` \| `C2Attack` | `RadarEa` | Default airborne EA mode (clamped to `RadarEa` if `C2Attack` capability is absent). |

## Technical Reference

- [Compass Call C2 Attack & Conformal Arrays Spec](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/COMPASS_CALL_C2_ATTACK.md)
- [EW Internal Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/README.md)

---

[← Back to For Modders](For-Modders) · [DynamicEW Pillar Guide](DynamicEW)
