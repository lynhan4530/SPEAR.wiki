# CEC — Network Datalink

Cooperative Engagement Capability (CEC) brings real-world networked warfare to *Sea Power*: 4-tier platform and missile qualification, per-standard radio horizons with 1-hop relays, progressive radar-damage degradation, repair recovery, and transparent diagnostics.

## Features

- **4-tier datalink sharing** — Doctrinal networks, pairwise compatibility rules, Launch-on-Remote, Forward Pass, and own-ship terminal illumination gating. → [4-Tier Datalink Sharing](CEC-4-Tier-Datalink-Sharing)
- **Aegis illumination time-sharing** — Own-ship `SPY-1`/`SPY-6`/`SPY-7` mid-course datalink handoff to per-dish `SPG-62` X-band CW terminal illumination, salvo sharing, late RWR warnings, EMCON launch, and realistic saturation limits. → [Aegis Time-Sharing](CEC-Aegis-Time-Sharing)
- **Realistic datalink horizons & 1-hop relay** — Per-standard line-of-sight vs. HF groundwave reach, SATCOM cue-only fallback, and airborne/surface-ship OTH relay scoring. → [Datalink Horizons & Relay](CEC-Datalink-Horizons-and-Relay)
- **Progressive radar damage** — Damaged air-search radars step down sharing tier, range, EW resistance, and track refresh speed without false EMCON penalties. → [Progressive Radar Damage](CEC-Progressive-Radar-Damage)
- **Repair recovery** — Restored air-search hardware immediately recovers network capacity, speeds up pending tracks, and keeps emission control in your hands. → [Repair Recovery](CEC-Repair-Recovery)
- **Equipment diagnostics panel** — Side-by-side Configured vs. Observed sensor health, fallback transparency, target evaluation, and quick actions. → [Equipment Diagnostics](CEC-Equipment-Diagnostics)

## Quick Controls

| Control / Setting | Purpose |
| --- | --- |
| **`Alt+F10`** / **`Ctrl+F10`** | Open **CEC Datalink** diagnostics for the selected unit (also via **`F10 → CEC Datalink`**, toolbar **`CEC`**, or **`F10 → SPEAR → Diagnostics`**). |
| **`BepInEx/config/com.spear.seapower.cfg`** | Configure `[CEC.Simulation] RadarDamageDisablesLink`, `[CEC.Relay] RealisticDatalinkHorizon`, and `[CEC.Relay] EnableOthDatalinkRelay`. |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/README.md)
