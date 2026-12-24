# Unit Reference & Stat Cards

SPEAR enriches *Sea Power*'s built-in **Unit Reference**, **Sensor Reference**, **Weapon Reference**, and live in-mission **Sensor Info** panels at runtime — with **zero `.ini` file edits** — across both vanilla and Workshop content.

Every card reflects only the SPEAR modules that are currently active. If you turn off a module (or toggle Unit Reference cards off in **F10 → SPEAR** / **Ctrl+Shift+F8**), the affected entries revert cleanly to vanilla values.

## Feature Guides

- [Platform Stat Cards & Loadout-Reactive Signatures](Unit-Reference-Platform-Cards) — Live radar cross-section (`m²`), clean vs. loaded external store deltas, infrared signature tier & DIRCM equipment, datalink network tier, EW bus/MAWS capabilities, and CIC command link role.
- [Weapon & Missile Guidance Templates](Unit-Reference-Weapon-Templates) — Distinct, doctrinally accurate stat blocks for ARH, SARH, Radio Command, ARM, IR/IIR, TV/EO, Laser SALH/Beam-Rider, and Chaff — replacing misleading vanilla percentages and eliminating impossible traits (like pitbull on SARH missiles).
- [Sensor Reference & Live In-Mission Sensor Info](Unit-Reference-Sensor-Info) — Distinct templates inside standalone Sensor Reference popups and live in-mission Sensor Info tabs covering Search/MFR, AWACS, Fire-Control, CW Illuminators, ECM Jammers, ESM/ELINT receivers, IR/IRST/FLIR/MAWS sensors, and Laser Designator Pods.

## Controls & Settings

- **Toggle on/off in-game:** **F10 → SPEAR** (**Ctrl+Shift+F8**) → **Unit Reference & Sensor Info cards**
- **Config key:** `[UI] EnableUnitReferenceCards = true` in `BepInEx/config/com.spear.seapower.cfg`

---

**Technical Reference:** [UNIT_REFERENCE.md](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Shared/UNIT_REFERENCE.md)

[← Back to Wiki Home](Home) · [Pillars Overview](Pillars-Overview)
