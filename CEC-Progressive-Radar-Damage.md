# Progressive Radar Damage

Topside missile hits and gunfire shred antennas, waveguides, and radar arrays—rarely knocking an entire ship offline in a single instant. SPEAR models this as a **Gameplay Estimate** that steps down a damaged unit's cooperative sharing tier, range, jamming resistance, and track refresh rate based on its intact air-search radars.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, combat systems and datalinks do not participate in ordinary battle-damage lifecycles: a unit's datalink tier stays static forever, even after losing most of its superstructure radars. Because the base game does not report native per-link health, SPEAR uses intact air-search radars as an honest, predictable proxy.

## How It Works in the Real World

Modern surface combatants rely on distributed masthead arrays, rotating air-search backups, and redundant combat-system cabinets. Battle damage degrades cooperative networking progressively before a ship goes completely dark (**Gameplay Estimate** proxy):

- Losing one antenna trims bandwidth, track capacity, and angular/jamming margin.
- Heavy topside damage forces a ship into defensive listening—receiving warnings from escorts without feeding or relaying outgoing targeting tracks.
- Total loss of air-search hardware cuts the unit off the cooperative picture until damage control restores a working sensor.

## The Math Behind It

### Intact Fraction

SPEAR counts distinct **air-search radar slots** (ignoring power `IsOn` state so turning a radar off for EMCON never counts as damage, and skipping synthetic/helper entries):

```math
\text{Factor} = \frac{\text{Intact}}{\text{Total}}
```

If a unit has **no** qualifying air-search radar entries (`Total = 0`), its status stays **`Unknown`** with `Factor = 1.0`. **`Tier0`** platforms always remain **`Offline`**.

### Degradation Bands (Exact Integer Checks)

Bands are evaluated using exact integer counts **before** rounding for UI display:

| Exact Condition | Intact Share | Effective Network Role | Added Track Delay |
| --- | --- | --- | --- |
| `Intact == Total` | **100%** | Configured role | **+0 s** |
| `Total / 2 < Intact < Total` | **> 50% and < 100%** | Step down 1 tier (`T1 → T2`, `T2 → T3`, `T3 → Receive-Only`) | **+4 s** |
| `0 < Intact <= Total / 2` | **> 0% and ≤ 50%** | **`Receive-Only`** (all tiers; cannot send or relay) | **+12 s** |
| `Intact == 0` | **0%** | **`Offline`** (no sharing) | **No sharing** |

### Range, Jamming & C2 Resilience Scaling

- **Peer link range:** Scales by the **lower** endpoint fraction: $`\min(\text{Factor}_A, \text{Factor}_B)`$. Degraded SATCOM links switch from infinite reach to a **300 nmi** finite base; terrestrial caps stay **150 nmi** (ship-to-ship) and **300 nmi** (air/helo).
- **EW jam load on a degraded peer:** Divides by `Factor`:
  ```math
  \text{JamLoad}_{\text{eff}} = \frac{\text{JamLoad}_{\text{base}}}{\text{Factor}}
  ```
  A ship at `2/3` intact suffers **`1.5×`** effective jam load!
- **C2 attack resilience:** Multiplies by:
  ```math
  \text{Resilience}_{\text{C2}} = 0.5 + 0.5 \times \text{Factor}
  ```

### Worked Example: `Tier1` Cruiser With 3 Air-Search Radars

Watch how a `Tier1` warship with **3** air-search radars degrades step by step (using `250 nmi` Link 11 HF baseline and `300 nmi` degraded SATCOM base):

| Intact / Total | `Factor` | Effective Role | Delay | HF Range | Degraded SATCOM Cap | EW Jam Load | C2 Resilience |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **3 / 3** | `1.00` | **`Tier1`** (Configured) | **+0 s** | **250 nmi** | Unlimited | **1.00×** | **1.00×** |
| **2 / 3** | `0.67` | **`Tier2`** (stepped down) | **+4 s** | **167 nmi** | **200 nmi** | **1.50×** | **0.83×** |
| **1 / 3** | `0.33` | **`Receive-Only`** | **+12 s** | **83 nmi** | **100 nmi** | **3.00×** | **0.67×** |
| **0 / 3** | `0.00` | **`Offline`** | — | **0 nmi** | **0 nmi** | — | — |

(Note: $`2/3 > 50\%`$ triggers the `+4 s` step-down band; $`1/3 \le 50\%`$ triggers the `+12 s` `Receive-Only` band.)

## What to Expect In-Game

- **No instant track blinking:** Already-held shared tracks stay visible when a hit lands. The added delay (`+4 s` or `+12 s`) applies **once** to new acquisitions, loss updates, and reacquisitions after `Offline` or outgoing `Receive-Only` transitions.
- **EMCON is never penalized:** Turning a radar **Off** manually does **not** reduce `Intact`. Only battle damage or destruction lowers the fraction.
- **Tactical impact:** Protect your lead gateway ships, keep redundant AWACS or pickets on station, and target damaged enemy escorts with EW jamming—their weakened links break far more easily.
- **Config toggle:** In `BepInEx/config/com.spear.seapower.cfg`, `[CEC.Simulation] RadarDamageDisablesLink = true` controls this rule (default **on**). Restart after changing.
- **Diagnostics:** Open **`Alt+F10`** / **`Ctrl+F10`** (or **`F10 → CEC Datalink`** / **`F10 → SPEAR → Diagnostics`**) and look for **`SPEAR simulation`** to see the live `Intact/Total` count, effective role, and active delay.

## In-Game Screenshots

> **[Screenshot Placeholder]** *CEC Diagnostics `SPEAR simulation` section on a damaged warship showing `2/3` intact air-search radars, stepped-down effective tier, and `+4 s` track delay.*
<!-- Future screenshot: cec-progressive-damage-2of3.png -->

> **[Screenshot Placeholder]** *Same ship at `1/3` intact showing `Receive-Only` status, `+12 s` delay, and suspended outgoing relay.*
<!-- Future screenshot: cec-progressive-damage-1of3.png -->

---

[← Back to CEC Overview](CEC) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/CEC/README.md)
