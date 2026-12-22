# CEC — Network Datalink

Simulates Cooperative Engagement Capability (CEC) track sharing, network roles, and progressive battle-damage degradation.

## Features

- **4-tier datalink sharing** — Networked ships, aircraft, and AWACS share live target tracks based on platform tier. → [Datalink & Damage](CEC-Datalink-and-Damage#how-datalink-sharing-works)
- **Realistic datalink horizons & 1-hop relay** — Per-standard line-of-sight vs. HF groundwave reach, SATCOM cue-only fallback, and airborne/surface-ship OTH relays. → [Datalink & Damage](CEC-Datalink-and-Damage#realistic-datalink-horizons--1-hop-relay)
- **Progressive radar damage** — Damaged air-search radars step down sharing tier, range, EW resistance, and refresh speed. → [Datalink & Damage](CEC-Datalink-and-Damage#progressive-radar-damage)
- **Repair recovery** — Repairing damaged air-search radars automatically restores full datalink capability. → [Datalink & Damage](CEC-Datalink-and-Damage#progressive-radar-damage)
- **Equipment diagnostics panel** — Inspect configured CEC tiers alongside live observed ship and aircraft sensors. → [Datalink & Damage](CEC-Datalink-and-Damage#how-datalink-sharing-works)

## Quick Controls

- **Diagnostics window:** Select a unit and press **Alt+F10** or **Ctrl+F10** (or open **F10 → SPEAR → Diagnostics** beside CEC).

---

[← Back to Docs Index](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/README.md)
