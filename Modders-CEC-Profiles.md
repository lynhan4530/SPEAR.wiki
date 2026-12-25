# CEC External Profiles (`cec_profiles.ini`)

Use `cec_profiles.ini` (or modular files under `<ModRoot>/cec/*.ini`) to give custom ships, aircraft, land SAM sites, radars, and missiles authentic networked datalink capabilities in SPEAR's **CEC** pillar — with zero DLL dependency.

- **Starter template:** [`cec_profiles.template.ini`](https://github.com/lynhan4530/SPEAR/blob/main/workshop/cec_profiles.template.ini)
- **Verify in-game:** **`Alt+F10`** / **`Ctrl+F10`** → check **External Profiles** summary and click **Reload External Profiles**.
- **Config section:** `[CEC.ExternalProfiles]` in `BepInEx/config/com.spear.seapower.cfg` (`EnableExternalProfiles = true`, `AllowExternalOverrides = false`).

## File Placement & Section Headers

- Place `<ModRoot>/cec_profiles.ini` next to `_info.ini`, or split files into `<ModRoot>/cec/*.ini` (loaded alphabetically after `cec_profiles.ini`; keep `.template.ini` files out of `cec/`).
- The hyphenated filename `cec-profiles.ini` is accepted as a fallback, but logs a warning reminding you to rename it to `cec_profiles.ini`.
- Supports `;`, `#`, and `//` comments (single `/` inside radar names like `AN/SPY-6(V)1` is preserved).

| Section Header | Where `<id>` Comes From |
| --- | --- |
| `[Platform:<id>]` | Ship, aircraft, helicopter, or land unit INI filename **without** `.ini` (e.g., `my_ddg_01`) |
| `[Radar:<id>]` | Exact radar sensor section/system name used by your unit (e.g., `MY_SPY_VARIANT`) |
| `[Missile:<id>]` | Ammunition INI filename **without** `.ini` (e.g., `my_sam_er`) |

> Trailing `(P2027)` suffixes on radar keys are normalized automatically, and boolean keys accept `true`/`false`, `yes`/`no`, `1`/`0`, or `on`/`off`.

## Minimal Copy-Paste Example

```ini
[Platform:my_mod_ddg_01]
CopyFrom = usn_ddg_burke_f2a_079
DisplayName = My Custom DDG

[Radar:MY_SHIP_AESA_MFR]
DisplayName = My Ship AESA MFR
CecTier = Tier1
Datalinks = Usg2Cec, Link16
IsMfr = true

[Missile:my_mod_arh_sam]
DisplayName = My Long-Range ARH SAM
CecTier = Tier1
GuidanceFamily = ARH
AllowLaunchOnRemote = true
AllowMidCourseHandoff = true
```

## Section Reference

### `[Platform:<id>]`

| Key | Type | Default *(no `CopyFrom`)* | Description |
| --- | --- | --- | --- |
| `CopyFrom` | Entity ID | *(none)* | Inherit unspecified fields from a built-in or external `[Platform:...]` profile. |
| `DisplayName` | String | `<id>` | Display label shown in diagnostics (never inherited from `CopyFrom`). |
| `CecTier` | `CecTier` | `Tier3` | Platform datalink qualification tier. |
| `Datalinks` | List of flags | `None` | Standards carried, separated by `,`, `|`, or `+`. |
| `SarhIllumFamily` | `SarhIllumFamily` | `None` | Primary physical SARH/TVM illumination family aboard the platform. |
| `IsGateway` | Bool | `false` | `true` for airborne stealth-to-network gateways (e.g., E-2D / F/A-18E/F Blk III). |

### `[Radar:<id>]`

| Key | Type | Default *(no `CopyFrom`)* | Description |
| --- | --- | --- | --- |
| `CopyFrom` | Entity ID | *(none)* | Inherit unspecified fields from a built-in or external `[Radar:...]` profile. |
| `DisplayName` | String | `<id>` | Display label shown in diagnostics. |
| `CecTier` | `CecTier` | `Tier3` | Sensor tier. |
| `Datalinks` | List of flags | `None` | Datalink standard(s) associated with this radar/combat system. |
| `SarhIllumFamily` | `SarhIllumFamily` | `None` | Illumination waveform family (physical illuminators / MFRs only — never AWACS). |
| `IsAwacs` | Bool | `false` | `true` for AEW&C / AWACS surveillance radars (32-channel expansion, no SARH illumination). |
| `IsSyntheticDatalink` | Bool | `false` | `true` for invisible datalink proxy sensors. |
| `IsPureCwIlluminator` | Bool | `false` | `true` for dedicated CW illuminator dishes (e.g., SPG-62, STIR). |
| `IsMfr` | Bool | `false` | `true` for phased-array multi-function radars (32-channel mid-course expansion). |

### `[Missile:<id>]`

| Key | Type | Default *(no `CopyFrom`)* | Description |
| --- | --- | --- | --- |
| `CopyFrom` | Entity ID | *(none)* | Inherit unspecified fields from a built-in or external `[Missile:...]` profile. |
| `DisplayName` | String | `<id>` | Display label shown in diagnostics. |
| `CecTier` | `CecTier` | `Tier3` | Munition tier. |
| `GuidanceFamily` | `GuidanceFamily` | `Unknown` | Seeker/guidance architecture. |
| `AllowLaunchOnRemote` | Bool | Auto (`Tier1` non-SARH/TVM) | Allows blind OTH/EMCON Launch-on-Remote via a Tier 1 cooperator. |
| `AllowMidCourseHandoff` | Bool | Auto (`Tier1` or `Tier2`) | Allows mid-course datalink handoff / rescue. |
| `RequiredSarhFamily` | `SarhIllumFamily` | `None` | Required terminal CW/TVM illuminator family for `SARH`/`TVM` missiles (enables Forward Pass & Own-Ship Terminal LOR on Tier 1 shooters). |

## Valid Enum Values

| Enum | Valid Values |
| --- | --- |
| `CecTier` | `Tier1` (Full CEC / A-Shoot-B-Guide), `Tier2` (Link 16 / HN-900 / Fort-TVM mid-course handoff), `Tier3` (Cold War Link 11 / local FCR), `Tier0` (Autonomous / non-networked) |
| `Datalinks` | `None`, `Usg2Cec`, `Ttnt`, `Link16`, `Link11`, `Ifdl`, `Madl`, `Jsidls`, `Hn900`, `RuFortTvm`, `Tks2Apd518`, `RuNavalTactical`, `SatcomUplink` |
| `SarhIllumFamily` | `None`, `UsNatoXBandCw`, `RuFortTvm`, `RuShtilCw`, `PlanHhq9`, `PlanHhq16`, `RuZaslonPesa` |
| `GuidanceFamily` | `ARH`, `SARH`, `TVM`, `Command`, `IR`, `ARM`, `Other`, `Unknown` |

## `CopyFrom` Inheritance Notes

- You can inherit from any built-in CEC entry or any external entry of the same section type (even across mods or later in the same file).
- When promoting a copied `Tier2`/`Tier3` ARH missile to `Tier1`, explicitly set `AllowLaunchOnRemote = true` and `AllowMidCourseHandoff = true` (since those flags inherit from the parent).
- Self-cycles, circular loops, chains deeper than 16 hops, and missing `CopyFrom` targets are safely skipped with a warning.

## Real-World Doctrinal Guardrails

SPEAR automatically clamps physically invalid combinations and logs a warning in the F10 overlay and `BepInEx/LogOutput.log`:

| Rule | Automatic Result |
| --- | --- |
| `IsAwacs = true` | Forces `IsPureCwIlluminator = false` and `SarhIllumFamily = None` |
| `IsSyntheticDatalink = true` | Forces `IsAwacs = false`, `IsPureCwIlluminator = false`, `SarhIllumFamily = None` |
| `IsPureCwIlluminator = true` | Forces `IsMfr = false` |
| `CecTier = Tier0` *(Platform / Radar)* | Forces `Datalinks = None` (and `IsGateway = false` on platforms) |
| `CecTier = Tier3` *(Platform)* | Forces `IsGateway = false` |
| `CecTier = Tier0` or `Tier3` *(Missile)* | Forces `AllowLaunchOnRemote = false` and `AllowMidCourseHandoff = false` |
| `CecTier = Tier2` *(Missile)* | Forces `AllowLaunchOnRemote = false` (`AllowMidCourseHandoff` stays allowed) |
| `GuidanceFamily = SARH` or `TVM` | Forces blind `AllowLaunchOnRemote = false` (use `RequiredSarhFamily` for Forward Pass / Own-Ship Terminal LOR) |
| Non-`SARH`/non-`TVM` missile | Forces `RequiredSarhFamily = None` |

## Technical Reference

- [CEC Legacy Modder Guide (Historical Reference)](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/Standalone/docs/MODDER_GUIDE.md)
- [CEC Internal Docs](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/README.md)

---

[← Back to For Modders](For-Modders) · [CEC Pillar Guide](CEC)
