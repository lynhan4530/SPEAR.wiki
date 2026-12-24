# Sensor Reference & Live In-Mission Sensor Info

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* provides two separate places to inspect sensors:
1. The **Sensor Reference** popup (from the Encyclopedia or Unit Reference).
2. The live in-mission **Sensors** tab (**Sensor Info**) on a selected unit.

In vanilla, neither screen tells you whether a radar is a 2D dish or a 4-face fixed AESA array, whether it has a zenith blind cone, how fast it sweeps and confirms tracks, whether an ECM jammer is barrage vs. deceptive DRFM, whether an ESM receiver is analog or wideband digital, or whether a laser designator pod actually works at night.

SPEAR adds **distinct per-sensor templates** to standalone Sensor Reference popups **and** extends the live in-mission Sensor Info tabs to match.

## How It Works in the Real World

A ship or aircraft's sensor suite mixes fundamentally different hardware roles:

- **Search & Multi-Function Radars** sweep mechanically or electronically across fixed faces, with specific confirmation cadences, maximum elevation angles, 2D vs. 3D altitude measurement, and ECCM tiers.
- **AWACS Radars** are horizon-stabilized airborne arrays with both **zenith and nadir** blind cones (`±XX°`).
- **Fire-Control Radars (FCRs)** track designated targets with finite coast memory rather than wide-area search sweeps.
- **CW Illuminators** (such as `AN/SPG-62`) are slaved terminal illumination dishes — they do not perform autonomous wide-area search sweeps, 2-sweep confirmation, or 3D altitude reporting.
- **ECM Jammers** differ sharply by offensive/escort vs. defensive self-screen role, architecture (barrage, spot, deceptive DRFM, multi-beam AESA), simultaneous bands, and C2-attack capability.
- **ESM Receivers** span analog RWR, early digital ESM, and wideband digital ELINT tiers.
- **IR / IRST / FLIR / MAWS** sensors are passive and immune to RF jamming, but attenuated by clouds, rain, and fog.
- **Laser Designator Pods** include historically daylight-only Cold War TV/laser pods (such as `Pave Spike`, `ATLIS`, `Klen-PS`, and `Kaira-23L`) alongside FLIR night-capable pods.

## The Math Behind It

Every sensor popup uses the exact same classification tables as SPEAR's live combat engine, and reads Sea Power's additive dB jamming values (`JamResistanceDB`) converted back cleanly to SPEAR's ECCM scale:

| Sensor Type | Section Header | Fields Shown |
| --- | --- | --- |
| **Search / MFR Radar** | `Radar Characteristics` | `Class`, `Array` *(topology & face cant)*, `Scan` *(period & 1-/2-sweep confirm)*, `Elevation`, `Capabilities` *(2D/3D, Look-Down, Periscope)*, `ECCM`, `CEC Role` |
| **AWACS Radar** | `Airborne Early Warning Radar` | `Class`, `Array`, `Scan`, `Elevation` *(±XX° zenith & nadir cone)*, `Capabilities`, `ECCM`, `CEC Role` |
| **Fire-Control Radar** | `Fire-Control Radar` | `Class`, `Array`, `Coast Memory`, `Elevation`, `Capabilities`, `ECCM`, `CEC Role` |
| **Pure CW Illuminator** | `CW Illuminator` | `Mode`, `Band`, `Elevation`, `ECCM`, `SARH Family` *(no search `Scan` or `2-sweep` traits)* |
| **ECM Jammer** | `Electronic Attack (ECM)` | `Role`, `Architecture`, `Simultaneous Bands`, `Cover Radius` *(offensive)*, `Capabilities` *(replaces vanilla `Jam Chance %`)* |
| **ESM / ELINT / RWR** | `Electronic Support (ESM)` | `Receiver Tier`, `Role` *(Passive Intercept · Bearing DF / Triangulation)* |
| **IR / IRST / FLIR / MAWS** | `Infrared / Electro-Optical Sensor` | `Sensor Class`, `EW Immunity`, `Weather` |
| **Laser Designator Pod** | `Laser Designator Pod` | `Pod Mode` *(Daylight TV / Laser Only vs. FLIR Night-Capable)*, `Weather` |

**Worked Example:** Opening **Sensor Reference** for `SPY-1A` shows the vanilla range/channel table plus the `Radar Characteristics` block with its phased-array topology, scan cadence, max elevation, 3D/look-down capabilities, ECCM tier, and CEC multi-function role. Opening `SPG-62` shows `CW Illuminator` with its band, elevation, ECCM tier, and `SARH Family: US/NATO X-Band CW` — without bogus search-sweep stats.

## What to Expect In-Game

- **Standalone Sensor Reference popups** display the matching template cleanly at the bottom of the description block, with zero edits to game or mod `.ini` files.
- **In-mission Sensor Info tabs** stay in sync:
  - **Radar tab:** Shows live class, array, scan/mode/coast memory, elevation, traits, **`ECCM`** tier, and the live 251-point Signal Excess range graph.
  - **Visual / IRST tab:** Adds IR band class (or MAWS role), passive RF-jam immunity, and weather attenuation notes for recognized IR/IRST/FLIR/EOTS sensors.
  - **ESM tab:** Adds receiver tier (`Analog RWR / ESM`, `Early Digital ESM`, or `Wideband Digital ELINT`) and passive DF/triangulation role.
- **Toggling off:** Turning off **Unit Reference & Sensor Info cards** in **F10 → SPEAR** (**Ctrl+Shift+F8**) restores vanilla Sensor Reference descriptions and hides the added Sensor Info parity blocks immediately.

## In-Game Screenshots

<!-- Screenshot placeholder: Sensor Reference popup for AN/SPY-1A and SPG-62, plus in-mission Sensors tab on a modern frigate showing SPG-62 ECCM + live Signal Excess graph -->
*Planned screenshot: Standalone Sensor Reference popup (`SPY-1A`) alongside the live in-mission Sensors tab (`SPG-62` with `ECCM` and range graph).*

---

**Technical Reference:** [UNIT_REFERENCE.md](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Shared/UNIT_REFERENCE.md)

[← Weapon & Missile Guidance Templates](Unit-Reference-Weapon-Templates) · [Unit Reference Overview](Unit-Reference)
