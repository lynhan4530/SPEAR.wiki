# Anti-Jamming Comms & 1-Hop Datalink Relay

Replaces vanilla *Sea Power*'s infinite ship-to-ship datalink reach with realistic per-standard horizons and 1-hop airborne/warship relaying—bridging over-the-horizon gaps, routing around jamming corridors, rescuing mid-course missile uplinks, and relieving Compass Call isolation while exposing active relays to enemy digital ELINT.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, two destroyers separated by 60 miles share tactical tracks over line-of-sight links as if the Earth were flat and enemy jammers didn't exist. There is no reason to position an `E-2C Hawkeye` or a picket frigate as a communications bridge, and no penalty for broadcasting network data right in front of an enemy ELINT jet.

SPEAR adds real propagation limits and **1-hop cooperative relaying**—directly pairing with **[CEC — Datalink Horizons & Relay](CEC-Datalink-Horizons-and-Relay)**—so positioning your command nodes actually wins fights.

## How It Works in the Real World

Tactical datalinks live inside the physics of the radio spectrum:

- **Earth curvature limits VHF/UHF & microwave:** High-bandwidth links like `Link 16`, `CEC`, `TTNT`, `MADL`, and `IFDL` travel in straight lines. Surface ships lose direct contact over the horizon (~22–28 nmi apart), whereas an airborne `E-2C` at high altitude sees hundreds of miles across both groups and acts as a **1-hop sky bridge**.
- **Anti-jam geometry:** When a hostile jammer sits directly between two ships, an off-axis relay routes the packet around the enemy's narrow jamming corridor.
- **Honest missile limits:** Relays can forward **mid-course steering updates** for RF missiles (`SM-2`, `SM-6`, `AIM-120`, `Aster`, `9M96`), **never** continuous-wave terminal radar illumination. A relayed `SM-2` still needs a ship's illuminator in line of sight to finish the intercept, whereas active-seeker `SM-6` can complete full over-the-horizon engagements.
- **Emissions cut both ways:** An idle relay stays radio-silent, but an actively forwarding relay leaks a faint digital signal that enemy wideband ELINT aircraft can detect and triangulate—even when the relay's search radar is completely **OFF**.

## The Math Behind It

### 1. Per-Standard Datalink Horizons

| Datalink Family | Ship-to-Ship Reach | Ship-to-Air Reach | Beyond Horizon |
| --- | --- | --- | --- |
| **Directional Microwave / Stealth** (`USG-2 CEC`, `TTNT`, `MADL`, `IFDL`) | **`~22–28 nmi`** LOS | LOS (`~200+ nmi`) | Drops unless bridged by a compatible 1-hop relay |
| **Tactical Line-of-Sight** (`Link 16`, `JSIDLS`, `TKS-2`, `Fort-TVM`) | **`~22–28 nmi`** LOS | LOS (`~200+ nmi`) | Bridges via 1-hop relay; otherwise falls back to HF/SATCOM |
| **HF Groundwave** (`Link 11`, `HN-900`, `RuNaval`) | Up to **`250 nmi`** | LOS / HF reach | Wide-area fallback, far easier to jam than `Link 16` |
| **SATCOM** (`JREAP` / satellite cueing) | Global | Global | **Cue-only** picture (never supports fire-control links) |

### 2. Relay Tiers, Capacity & Selection Score

| Relay Tier | Representative Platforms | Max Concurrent 1-Hop Links |
| --- | --- | ---: |
| **Tier A — Dedicated Air Gateways** | `E-2C/D`, `E-3`, `A-50/U`, `E-7`, `KJ-500`, `EC-130`, `EA-37B` | **10** |
| **Tier B — Surface Warships** | `CG`, `DDG`, `FFG`, `CVN`, networked combatants | **6** |
| **Tier C — Tactical Aircraft & Helos** | `SH-60`, `MH-60`, `Ka-27`, `F-18`, `F-15` | **3** |

When picking the best candidate hub `R` between units `A` and `B`, SPEAR chooses the **lowest score** *(Gameplay Estimate)*:

```math
\text{score} = \max(\text{load}_{AR}, \text{load}_{RB}) + \text{bias} + 0.0005 \times \text{distNm}
```

*(Lower link load wins first; `bias` favors cleaner dedicated gateways; `0.0005 × distNm` breaks ties toward shorter paths.)*

- **Missile uplink relay trigger:** Engages when the direct uplink is jammed at **`≥ 0.35`** load or when the missile flies over the horizon (**OTH**).
- **Compass Call C2 isolation relief:** An active unjammed relay to a non-isolated peer clamps a `Severe` victim's effective C2 load to **`1.15`** (stepping it back to amber **`Heavy`** with off-board tracks restored).

### 3. Huntable Relay ELINT Detection Range

While an idle relay (`0/10` or `0/6`) produces zero signature, an **active** relay (`≥ 1` link) is detectable by digital ESM *(Gameplay Estimate)*:

```math
\text{detectNm} = \text{baseNm} \times \sqrt{\frac{\text{clamp}(\text{txPowerKw}, 0.15, 0.60)}{0.25}} \times \text{lookThrough}
```

| Enemy ESM Receiver Tier | `baseNm` | Typical Range *(normal transmit)* |
| --- | ---: | ---: |
| **Wideband Digital** (`EA-37B`, `EA-18G`, `EP-3E`, `RC-135`, `F-35`, `SLQ-32(V)6–7`) | **`68 nmi`** | **`~61–96 nmi`** |
| **Early Digital** (`EA-6B`, `E-2C`, `SLQ-32(V)4–5`) | **`28 nmi`** | **`~25–40 nmi`** |
| **Analog** (`SLQ-32(V)1–3`, `Watch_Dog`) | **`0 nmi`** | Cannot hear datalink relays |

### Worked Example — Active `E-2C` Relay vs. Three Hostile Receivers

Suppose an **`E-2C`** sits radar-silent with **`Relay: ON (2/10)`** forwarding `Link 16` around a jammer at `txPowerKw = 0.25 kW` *(and `lookThrough = 1.0`)*:

1. **Hostile `EA-37B` (Wideband):** $68 \times \sqrt{0.25 / 0.25} \times 1.0 = \mathbf{68.0\text{ nmi}}$ *(rising to **`96.2 nmi`** if transmit power reaches `0.50 kW`!)*.
2. **Hostile `EA-6B` (Early Digital):** $28 \times 1.0 \times 1.0 = \mathbf{28.0\text{ nmi}}$ *(rising to **`39.6 nmi`** at `0.50 kW`)*.
3. **Hostile Cold War frigate (Analog):** **`0 nmi`** — completely blind to the relay.

And if the `E-2C` drops to **`0/10`** idle links (or clicks **`Relay: OFF`**), its signature drops straight to zero against all three!

## What to Expect In-Game

- **Covert radar-silent relaying:** Turn search radars **OFF** (`Air: OFF` / `Surf: OFF`) while keeping **`Relay: ON`** so a picket ship or `E-2C` bridges your fleet covertly. Clicking **`EMCON`** mutes the relay (`Relay: EMCON`); click **`Relay: EMCON`** directly to turn relaying back on while staying radar-silent.
- **Damage & self-jamming lockouts:** Damaged topside radars force **`Relay: DMG`** until repaired. Non-AESA jammers blasting the same frequency band as the link cannot relay on that band simultaneously.
- **Exact UI labels** *(Radio Routine → Electronic Warfare → `EMITTER POWER` row)*:
  - **`● Relay: ON (2/10)`** *(bright cyan)* — Actively forwarding links (header shows **`· Relaying 2`** or **`Radar quiet · Relaying 2`**).
  - **`Relay: ON (0/10)`** *(neutral)* — Standing by, zero ELINT signature.
  - **`Relay: OFF`** *(muted)* — Manually disabled without forcing EMCON.
  - **`Relay: EMCON`** *(amber)* — Muted by EMCON; click directly for covert relay.
  - **`Relay: DMG`** *(amber)* — Disabled by topside radar damage.
- **Hover & map overlay:** Hover **`Datalink / CEC`** in **`Incoming Spectrum Picture`** to see **`DIRECT CLEAR`**, **`RELAYED (1-HOP)`** (`OTH` vs `Anti-Jam`), **`DISRUPTED`**, and **`MISSILE UPLINKS`**. Toggle **`Alt+E`** to draw cyan/teal relay arcs **strictly for the currently selected friendly unit** (never a fleet-wide spiderweb).
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`):
  - **`[CEC.Relay]`**: `RealisticDatalinkHorizon` *(default `true`)*, `EnableOthDatalinkRelay` *(default `true`)*.
  - **`[EW.CommsRelay]`**: `EnableAntiJamRelay` *(default `true`)*, `EnableRelayEsmSignature` *(default `true`)*, `MapRelayOverlayMode` *(`SelectedOnly` default, `AntiJamOnly`, or `Off`)*.
- **Honest scope limit:** Pure radio-command SAM beams (`SA-2`/`SA-3`), already-active seekers, and IR/TV/laser weapons are never relayed.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Tactical map (`Alt+E`) showing selected-unit-only dashed cyan 1-hop relay arcs routed through an off-axis `E-2C` hub diamond, bypassing a hostile jamming corridor.*
<!-- Future screenshot: ew-comms-relay-map-arcs.png -->

> **[Screenshot Placeholder]** *`EMITTER POWER` row showing bright cyan `● Relay: ON (2/10)` with `Radar quiet · Relaying 2` header and the `Datalink / CEC` hover tooltip grouping `DIRECT CLEAR` and `RELAYED (1-HOP)` peers.*
<!-- Future screenshot: ew-comms-relay-button-tooltip.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [CEC — Datalink Horizons & Relay](CEC-Datalink-Horizons-and-Relay) · [Compass Call C2 Attack](EW-Compass-Call) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/ANTI_JAM_COMMS_RELAY.md)
