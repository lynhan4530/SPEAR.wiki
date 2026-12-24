# Weapon & Missile Guidance Templates

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* summarizes missile guidance with simple flat percentages (`Jam Resistance %`, `Chaff Resistance %`, `Decoy Spoof Chance %`) built around legacy dice rolls. Under SPEAR's physics-first seeker, chaff, flare, and EW models, those percentages no longer match how the weapon actually behaves — and worse, a single generic RF label can misstate how a missile guides (for example, showing active-homing concepts like *pitbull* on a semi-active missile).

SPEAR replaces misleading vanilla summary values and appends a **distinct, doctrinally accurate guidance template** for every weapon family.

## How It Works in the Real World

Different missile seekers operate on completely different physical principles:

- **Active Radar Homing (`ARH`)** missiles carry their own radar transmitter and transition to autonomous terminal tracking (*going pitbull*). Modern missiles may also receive **1-way launcher** or **2-way networked** post-pitbull updates.
- **Semi-Active Radar Homing (`SARH`)** missiles **never go pitbull** — they have no onboard radar transmitter. Early missiles (`SM-1`, `AIM-7`) are *Home-All-The-Way* and need continuous illumination; midcourse-datalink missiles (`SM-2`, `S-300 TVM`) cruise via datalink and need terminal illumination from a compatible illuminator family.
- **Command-Guided (`Radio / CLOS`)** missiles are steered directly from the launching radar via radio uplink rather than an onboard seeker.
- **Anti-Radiation (`ARM`)** missiles home passively on hostile RF emissions rather than target radar echoes or chaff clouds.
- **IR / Imaging IR (`IR/IIR`)**, **TV / Electro-Optical (`TV/EO`)**, and **Laser (`SALH` / `Beam-Rider`)** weapons are immune to RF noise jamming and governed instead by flare counter-countermeasures, optical contrast, daylight/dusk limits, overcast clouds, rain, and smoke.

## The Math Behind It

Each Weapon Reference entry selects exactly one template based on its real guidance class and displays only the physical parameters that actually apply to that weapon:

| Guidance Class | Section Header | Fields Shown | Excluded (Never Shown) |
| --- | --- | --- | --- |
| **ARH** | `Active Radar Homing` | `Seeker`, `Gimbal`, `Doppler`, **`Post-Pitbull DL`**, `Chaff Reject`, `ECCM`, `CEC / Link` | `Illuminator` |
| **SARH** | `Semi-Active Radar Homing` | `Guidance` *(Midcourse + Terminal Illum. vs. Home-All-The-Way)*, `Seeker`, `Gimbal`, `Doppler`, `Chaff Reject`, `Illuminator`, `ECCM`, `CEC / Link` | **`Post-Pitbull DL`** |
| **Radio Command** | `Command-Guided (Radio / CLOS)` | `Guidance`, `Link ECCM`, `Chaff Reject` | `Post-Pitbull DL`, onboard `Seeker`/`Gimbal` |
| **ARM** | `Anti-Radiation Homing` | `Seeker` *(Passive RF Receiver)*, `Gimbal`, `ECCM` | `Post-Pitbull DL`, `Doppler`, `Chaff Reject` |
| **IR / IIR** | `IR / Imaging IR Homing` | `Seeker`, `Flare CCM`, `Gimbal`, `Dual Mode` *(if fitted)*, `EW / Weather` | `Post-Pitbull DL`, `ECCM`, `Chaff` |
| **TV / EO** | `TV / Electro-Optical Homing` | `Seeker`, `Gimbal`, `Conditions` *(Daylight Only vs. Night-Capable)*, `EW` | `Post-Pitbull DL`, `ECCM`, `Chaff` |
| **Laser SALH / Beam-Rider** | `Laser Homing (SALH)` / `Laser Beam-Rider` | `Seeker`, `Weather`, `EW` | `Post-Pitbull DL`, `ECCM`, `Chaff` |
| **Chaff** | `RF Countermeasure (Chaff)` | `Effect` *(Physical Expanding Bloom)* | Seeker fields |

Stealth cruise missiles also add `RCS Signature: Low-Observable Cruise Airframe`.

**Worked Example:** `SM-2MR Block I (RIM-66C)` is a `SARH` missile with midcourse datalink and terminal CW illumination, so its card shows `Guidance: Midcourse Datalink + Terminal Illum.`, `Illuminator: US/NATO X-Band CW`, and `CEC / Link: Midcourse Handoff · US/NATO X-Band CW` — with **no** `Post-Pitbull DL` line. By contrast, an `AIM-120D` (`ARH`) shows `Post-Pitbull DL: 2-Way Networked (CEC / Midcourse)` and **no** `Illuminator` line.

## What to Expect In-Game

- Summary fields update automatically to match SPEAR physics: `Guidance` distinguishes IR generations and laser beam-riders; `Jam Resistance` displays `RF Jam Immune` for optical/IR weapons and real ECCM tiers for RF missiles; `Chaff Resistance` shows physical discrimination/flare-CCM tiers; and chaff decoys display `Physical Bloom (RCS / Doppler)`.
- The bottom of each weapon's description appends its clean per-type section block without altering or duplicating vanilla historical text.
- All appended text is safely escaped for *Sea Power*'s UI markup and works cleanly with both vanilla and Workshop munitions.

## In-Game Screenshots

<!-- Screenshot placeholder: Side-by-side Weapon Reference cards for RIM-66C SM-2MR (SARH, no pitbull), AIM-120D (ARH, 2-Way Post-Pitbull DL), and AIM-9X (Imaging IIR, RF Jam Immune) -->
*Planned screenshot: Weapon Reference cards comparing SARH (`SM-2MR`), ARH (`AIM-120D`), and IIR (`AIM-9X`) templates.*

---

**Technical Reference:** [UNIT_REFERENCE.md](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Shared/UNIT_REFERENCE.md)

[← Platform Stat Cards](Unit-Reference-Platform-Cards) · [Next: Sensor Reference & Live Sensor Info →](Unit-Reference-Sensor-Info)
