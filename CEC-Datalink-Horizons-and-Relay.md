# Datalink Horizons & 1-Hop Relay

SPEAR enforces realistic radio horizons per datalink standard instead of granting unlimited ship-to-ship reach across an entire theater. When two warships drift past line-of-sight, high-bandwidth links drop unless an eligible airborne or surface relay bridges them in a single hop.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* contains no datalink propagation horizon or relay routing model at all. Even older CEC versions granted ship-to-ship pairs and any SATCOM-equipped unit unlimited range across the map—letting surface groups exchange fire-control tracks hundreds of miles apart with zero aircraft overhead.

## How It Works in the Real World

Different naval datalinks operate on fundamentally different radio bands and propagation physics:

- **Microwave & L-band line-of-sight (`USG-2/3`, `Link 16` at 960–1215 MHz, `TTNT`, `MADL`, `IFDL`, `JSIDLS`, `Fort-TVM`):** Blocked by the curve of the Earth. Two destroyers with ~80–110 ft masts lose direct connectivity around **22–28 nmi**, while an AEW/BACN aircraft at 25,000–30,000 ft sees **180–250+ nmi**.
- **HF groundwave (`Link 11`, 2–30 MHz):** Bends over the horizon along the conductive sea surface, reaching **200–300 nmi** ship-to-ship with no aircraft required—at the cost of lower update rates (track-relay only).
- **GEO SATCOM:** Bridges continents, but carries **250–500 ms** round-trip latency. That makes it valuable for strategic cueing, never for tight fire-control CEC loops.

## The Math Behind It

### Per-Standard Horizon & Reach Caps

SPEAR computes radio horizon using curved-earth propagation with a minimum mast height of **20.2 m (~66 ft)**, then enforces instrumented range caps and progressive radar-damage scaling (`PairFactor`):

```math
d_{\text{LOS, nmi}} \approx 1.23 \cdot \left(\sqrt{h_{1,\text{ft}}} + \sqrt{h_{2,\text{ft}}}\right) \times \text{PairFactor}
```

| Link Family | Standards | Direct Ship↔Ship Reach | Air↔Ship / Air↔Air Reach | Beyond-Horizon Fallback |
| --- | --- | --- | --- | --- |
| **Strict LOS** | `USG-2/3`, `Link 16`, `TTNT`, `MADL`, `IFDL`, `JSIDLS`, `Fort-TVM` | Curved-earth horizon × `PairFactor`, capped at **150 nmi** | Curved-earth horizon × `PairFactor`, capped at **300 nmi** | Needs **1-hop relay**; otherwise drops |
| **HF Groundwave** | `Link 11`, `HN-900`, `RuNavalTactical` | **250 nmi × `PairFactor`** (**Gameplay Estimate**) | Uses curved-earth LOS rule | Works OTH naturally (track-relay only) |
| **SATCOM Fallback** | `SatcomUplink` (when both endpoints carry SATCOM) | Infinite if healthy; **300 nmi × `PairFactor`** when degraded | Infinite if healthy; **300 nmi × `PairFactor`** when degraded | **`Tier2_CueOnly`** only (never fire-control CEC) |

### Strict 1-Hop Relay (`A ↔ R ↔ B`)

When a direct LOS link fails (horizon or jamming), SPEAR checks eligible **1-hop** relays—multi-hop chains are never allowed. A relay candidate must be in the **same task force**, **intact** (not `Offline` or `Receive-Only`), and **not in EMCON**.

| Relay Tier | Example Platforms | Concurrent Link Cap (**Gameplay Estimate**) | Tier Bias |
| --- | --- | --- | --- |
| **Tier A — Dedicated Air Gateway** | `E-2`, `E-3`, `A-50`, `KJ-`, `GlobalEye`, `E-7`, `BACN`, `P-8`, `P-3` | **10 links** | **−0.25** |
| **Tier B — Surface Ship** | Networked cruisers, destroyers, frigates, carriers | **6 links** | **−0.10** |
| **Tier C — Helo / Fighter** | LAMPS helos, tactical fighters with compatible links | **3 links** | **0.00** |

Every eligible relay is ranked by a composite score (**lowest wins**):

```math
\text{score} = \text{worstHopLoad} + \text{tierBias} + 0.0005 \times \text{totalDistNm}
```

### Worked Example: Two Destroyers 45 nmi Apart

Imagine two destroyers with **100 ft** masts separated by **45 nmi**, both equipped with `USG-2/3`, `Link 16`, and `Link 11`. An **E-2D** cruises midway at **25,000 ft** (horizontal leg `22.5 nmi` to each ship), alongside an idle picket ship and a helicopter at the same midpoint (`45 nmi` total path, all experiencing equal `worstHopLoad = 0.20`):

1. **Direct ship-to-ship LOS:**
   - Formula: $`d_{\text{LOS}} \approx 1.23 \cdot (\sqrt{100} + \sqrt{100}) = 1.23 \cdot 20 = 24.6\text{ nmi}`$
   - Since $`45 \gt 24.6\text{ nmi}`$, direct `USG-2/3` and `Link 16` **drop**.
2. **Without a relay:**
   Direct `Link 11` HF groundwave survives ($45 \le 250\text{ nmi}$), keeping **`Tier3_TrackRelay`** tracks only.
3. **With air/surface relay candidates:**
   The E-2D's horizon to a 100 ft destroyer mast is $1.23 \cdot (\sqrt{25000} + \sqrt{100}) \approx 206.8\text{ nmi}$ per leg—easily clearing `22.5 nmi`. Scoring the three candidates:
   - **E-2D (Tier A):** $0.20 + (-0.25) + 0.0005 \times 45 = -0.0275$ ← **wins**
   - **Picket ship (Tier B):** $0.20 + (-0.10) + 0.0005 \times 45 = 0.1225$
   - **Helicopter (Tier C):** $0.20 + 0.00 + 0.0005 \times 45 = 0.2225$

The E-2D wins the tie-break cleanly and restores full cooperative `Link 16` / `USG-2/3` reach over the horizon.

## What to Expect In-Game

- **AWACS and pickets matter tactically:** Surface groups separated by 30+ nmi lose direct fire-control CEC unless an airborne gateway or intermediate ship holds position between them.
- **Anti-jamming synergy:** Off-axis relays also help defeat standoff jammers and Compass Call isolation—see the [Comms Relay Guide](EW-Comms-Relay) for ELINT risk and anti-jam mechanics.
- **Config toggles (`BepInEx/config/com.spear.seapower.cfg` under `[CEC.Relay]`):**
  - `RealisticDatalinkHorizon` — Enforce per-standard LOS vs. HF groundwave reach.
  - `EnableOthDatalinkRelay` — Enable automatic 1-hop airborne/ship relay selection.
- **Diagnostics:** Select a unit and press **`Alt+F10`** or **`Ctrl+F10`** (or **`F10 → CEC Datalink`** / **`F10 → SPEAR → Diagnostics`**) to inspect reach estimates and active links.
- **Scope limits:** Relays are strictly **1-hop**—you cannot daisy-chain three ships across an ocean. Stealth `MADL`/`IFDL` links still require a gateway rather than any generic `Link 11` unit.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Two destroyers 45 nmi apart showing direct Link 16/USG-2 severed while Link 11 remains active, contrasted with E-2D restoring the 1-hop CEC bridge.*
<!-- Future screenshot: cec-horizon-e2d-relay.png -->

> **[Screenshot Placeholder]** *CEC Diagnostics panel showing a Fallback estimate horizon alongside active peer relay status.*
<!-- Future screenshot: cec-horizon-diagnostics.png -->

---

[← Back to CEC Overview](CEC) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/ANTI_JAM_COMMS_RELAY.md)
