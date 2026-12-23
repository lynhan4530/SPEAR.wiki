# SPEAR CIC — Combat Information Center & OODA Loop

SPEAR's CIC overhaul makes *Sea Power*'s native **Observe → Orient → Decide → Act (OODA)** command loop honest, transparent, and seamlessly coupled with **CEC** datalink tiers, radar battle damage, and **DynamicEW** C2 jamming—while honoring your chosen **Realism → OODA Loop** difficulty setting (`Full`, `Half`, `Quarter`, or `Off`).

## Features

- **[Datalink Tiers, Battle Damage & EW Disruption](CIC-Datalink-Tiers-and-Battle-Damage)** — Ties every ship's and aircraft's OODA datalink tier directly to its real CEC standard and live air-search radar battle damage, removes free modern tiers on undated Workshop hulls, and layers cleanly with Compass Call EW C2 jamming.
- **[Observable Threat Perception & Surface Orient Lane](CIC-Threat-Perception-and-Surface-Lane)** — Eliminates "psychic" missile and torpedo target-intent peeking, sorts the orient queue by relative-velocity CPA so passing missiles never jump ahead of your orders, and adds a dedicated surface/subsurface orient lane with an urgent torpedo cap.
- **[Save/Load Persistence & Live OODA Board](CIC-Save-Load-and-OODA-Board)** — Saves and restores evaluated contact memory and active air/surface orient queues inside standard save files, displays live `[CEC ...]` / `[EW C2 ...]` status badges and visible `SURFACE` / `SUB` / `TORPEDO` cards on the native Engagement Board, and steps aside cleanly when `OODA Loop = Off`.

## Quick Controls

| Control / Panel | What It Shows / Does |
| --- | --- |
| **Native Engagement Board** | Select any friendly unit and open its Engagement Board to see live datalink tier, `[CEC Reduced]` / `[CEC Heavy Damage]` / `[CEC Offline]` tags, `[EW C2 ...]` disruption badges, and `| Surface: X eval, Y queued` plus live surface/sub/torpedo orient cards. |
| **Settings → Realism → OODA Loop** | Controls global OODA tempo (`Full`, `Half`, `Quarter`, or `Off`). SPEAR CIC honors your chosen difficulty setting and steps aside completely when set to `Off`. |
| **`F10 → SPEAR` / `Ctrl+Shift+F8`** | Check live `CIC` status (`Built-in active`) or toggle `[CIC] Enabled` for the next game launch (`BepInEx/config/com.spear.seapower.cfg`). |

---

[← Back to Wiki Home](Home) · [Getting Started](Getting-Started) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CIC/README.md)
