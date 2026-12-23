# Datalink Tiers, Battle Damage & EW Disruption

Connects *Sea Power*'s native OODA command loop directly to **CEC** platform datalink standards, live air-search radar battle damage, and **DynamicEW** Compass Call C2 jamming—so your ship's reaction speed and shared workup discounts always reflect the real hardware and damage state on board.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, the OODA loop's datalink tier is disconnected from real combat-system capability and battle damage:
- **Free modern datalinks for undated Workshop ships:** Any custom Workshop ship missing both an explicit `DatalinkTier` and a `ServiceEntryYear` silently receives a high-tier modern datalink by default.
- **Static tier under battle damage:** Blowing off a cruiser's air-search radars or knocking out its CEC suite does not step down its OODA datalink tier or remove its coordinator deconfliction bonus.
- **No visibility into EW C2 disruption:** When an enemy `EA-37B` or `EA-6B` jams your task force's command network, the Engagement Board does not clearly distinguish CEC battle damage from active EW C2 suppression.

## How It Works in the Real World

A warship's Combat Information Center can only share tracks and coordinate air defense as fast as its **combat data system and surviving radios/radars** allow:
- **Cooperative (`CEC / NIFC-CA`, Tier 5):** Real-time composite track network across the fleet (`shared workups ×0.1`, full coordinator deconfliction).
- **Automated C2 (`Link 16 / NTDS / Aegis`, Tier 4):** Fast automated digital picture sharing (`shared workups ×0.2`, coordinator deconfliction).
- **Track Relay (`Link 11 / Digital Receive`, Tier 3):** Slower track exchange (`shared workups ×0.35`, no coordinator deconfliction).
- **Receive-Only (Tier 2) / Early Manual (Tier 1) / Standalone (Tier 0):** Limited or zero network sharing—ships like a Cold War `Knox`-class frigate (`Tier 0`) fight purely on their own sensors (`shared workups ×1.0`).
- **Graceful Degradation Under Fire:** As air-search and combat-system nodes take hits in [CEC](CEC-Progressive-Radar-Damage), a ship loses coordinator status first, drops to receive-only under heavy damage, and finally falls back to standalone own-sensors-only when offline.

## The Math Behind It

### 1. Live CEC Tier & Damage Step-Down Mapping

| Intact CEC Tier | Intact OODA Tier | Reduced Damage (`delay < 12 s`) | Heavy Damage (`delay ≥ 12 s`) | CEC Offline |
| --- | --- | --- | --- | --- |
| **Tier 1 (Cooperative / CEC)** | **Tier 5** (`×0.10`, Can Send) | **Tier 4** (`×0.20`, Can Send) `[CEC Reduced]` | **Tier 2** (`×0.55`, Receive-Only) `[CEC Heavy Damage]` | **Tier 0** (`×1.00`, Standalone) `[CEC Offline]` |
| **Tier 2 (Automated C2 / Link 16)** | **Tier 4** (`×0.20`, Can Send) | **Tier 3** (`×0.35`, Can Send) `[CEC Reduced]` | **Tier 2** (`×0.55`, Receive-Only) `[CEC Heavy Damage]` | **Tier 0** (`×1.00`, Standalone) `[CEC Offline]` |
| **Tier 3 (Track Relay / Link 11)** | **Tier 3** (`×0.35`, Can Send) | **Tier 2** (`×0.55`, Receive-Only) `[CEC Reduced]` | **Tier 2** (`×0.55`, Receive-Only) `[CEC Heavy Damage]` | **Tier 0** (`×1.00`, Standalone) `[CEC Offline]` |
| **Standalone / Unlisted Undated** | **Tier 0** (`×1.00`, Own Sensors) | **Tier 0** | **Tier 0** | **Tier 0** |

- **Dated unlisted Workshop ships** (with a `ServiceEntryYear` but no CEC row): `< 1970` → Tier `1` (`×0.75`), `1970–1984` → Tier `4` (`×0.20`), `≥ 1985` → Tier `5` (`×0.10`). Explicit `.ini` `DatalinkTier` values are always respected.

### 2. Clean Layering with EW C2 Jamming (No Double-Counting)
When an enemy Compass Call jammer drives your unit's C2 disruption load to `≥ 0.35`, **DynamicEW** layers cleanly on top of your live CIC tier without double-penalizing your orient cost, displaying `[EW C2 Light X.XX]`, `[EW C2 Heavy X.XX]`, `[EW C2 Isolated X.XX]`, or `[EW C2 Relieved X.XX]` directly beside your CEC status.

### Worked Example: Damaged `Ticonderoga` vs. Undamaged `Knox`
- **Undamaged `Ticonderoga` (CEC Tier 2 → OODA Tier 4):** Evaluates a shared contact already oriented by a fleet consort in **`20%`** of its normal base orient time (`shared workups ×0.2`).
- **Battle-damaged `Ticonderoga` (`[CEC Heavy Damage]`):** Steps down to **Receive-Only (Tier 2)**—shared workups slow from `×0.2` to `×0.55`, coordinator deconfliction drops off, and the ship can no longer broadcast its own tracks to the fleet until repaired.
- **Cold War `Knox` (`Tier 0`):** Always shows `No link - own sensors only` (`×1.00`)—its CIC must orient every threat from scratch.

## What to Expect In-Game

- **Era differences feel real:** Modern CEC/Aegis task forces share tracks effortlessly, while Cold War escorts and undated legacy hulls must work up contacts independently.
- **Protect your air-search radars and relays:** Taking topside hits immediately slows your ship's CIC tempo and removes deconfliction; watch the Engagement Board header for `[CEC Reduced]`, `[CEC Heavy Damage]`, or `[CEC Offline]`.
- **Use anti-jam comms relays against Compass Call:** If you see `[EW C2 Heavy]` or `[EW C2 Isolated]` on your Engagement Board, bring an airborne or warship [1-Hop Comms Relay](EW-Comms-Relay) into range to restore `[EW C2 Relieved]`.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Native Engagement Board headers comparing `Ticonderoga` (Tier 4), `Oliver Hazard Perry` (Tier 3), and `Knox` (Tier 0) side-by-side.*
<!-- Future screenshot: cic-datalink-tier-comparison.png -->

> **[Screenshot Placeholder]** *Engagement Board showing live `[CEC Reduced]` and `[EW C2 Heavy 0.82]` badges during combat.*
<!-- Future screenshot: cic-damage-and-ew-c2-badges.png -->

---

[← Back to CIC Overview](CIC) · [CEC Progressive Radar Damage](CEC-Progressive-Radar-Damage) · [Compass Call C2 Attack](EW-Compass-Call) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CIC/README.md)
