# Directional Jamming & Era Separation

Models focused radar jamming corridors, realistic sidelobe rejection, finite power split across frequency bands, friendly co-band interference, and the huge ECCM gap between Cold War dish radars and modern AESA arrays.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, radar jamming behaves like an invisible sphere rather than a real radio beam:

- **360° blanket noise & UI clutter:** A single jammer applies full noise at every azimuth around the target and stamps a **`"Jammed"`** warning label 360° around the ship, hiding which direction the attack actually comes from.
- **Self-screeners ignore power state:** Vanilla self-screening jammers (SSJ) continue protecting ships even when switched **OFF** or sitting in **EMCON**, while search radars ignore SSJ altogether.
- **Infinite multi-band power:** A jammer tagged to cover all bands radiates **100% full power on all 9 bands simultaneously** as if it had nine separate transmitters.
- **Flat era math & missing database tags:** Roughly **97%** of vanilla radars default to `JamResistance = 0` (treating a 1960s air-search dish and a modern AESA panel almost identically), **25 Workshop radars** fall into an `Undefined` frequency band that makes them **100% immune** to jamming, and **63 missiles** default to a flat `AntiJammerBonus = 1.0`.

DynamicEW fixes every one of these gaps with symmetric, era-aware RF physics for both player and AI forces.

## How It Works in the Real World

Real electronic attack is a game of **geometry, bandwidth, and hardware generation**.

A directional radar concentrates most of its energy inside a narrow **mainlobe**—just a few degrees wide—while keeping stray **sidelobes** far quieter. When a jammer shines straight down that mainlobe, the radar loses huge detection range. When a flanking radar looks off-axis through its low sidelobes, the same jammer may barely scratch its display.

Transmitter power is also **finite**. Spreading one pod across nine frequency bands slashes the energy per band; focusing it onto a single threat band hits far harder. Modern **PESA**, **AESA**, and **LPI** arrays widen the gap even further using ultra-low sidelobes, rapid frequency agility, and **adaptive digital nulling** that actively carves out the jammer's bearing.

Finally, radio energy obeys no flag colors. If an escort ship blasts high power on the exact same frequency band as a nearby friendly radar, it can blind its own consort—unless units coordinate bands, maintain spacing, or use directional separation. Meanwhile, active radars must choose between sneaking silently (**LPI**), fighting normally (**Balanced**), or cranking output up to punch through heavy noise (**Burn-Through**) at the cost of turning into a bright beacon for enemy ESM.

## The Math Behind It

### 1. Radar ECCM Eras & Adaptive Nulling

DynamicEW classifies every radar into an era tier with calibrated **Gameplay Estimate** parameters:

| ECCM Tier | Base Jam Resistance (`jr`) | 1st Sidelobe | Far Sidelobe | Adaptive Null | Own-Ship Blanking | Base ESM Exposure |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Legacy Mechanical** | `0.00` | −18 dB | −24 dB | 0 dB | 0.60 | 1.00 |
| **Monopulse** | `0.25` | −24 dB | −30 dB | 3 dB | 0.40 | 1.00 |
| **PESA** | `0.50` | −32 dB | −38 dB | 6 dB | 0.20 | 1.00 |
| **AESA** | `0.74` | −42 dB | −48 dB | 12 dB | 0.08 | 0.85 |
| **LPI** | `0.82` | −48 dB | −55 dB | 14 dB | 0.06 | 0.42 |

### 2. Residual Jamming Formula

Raw jamming effectiveness (`jamEff`) is attenuated by the radar's jam resistance (`jr`) and scaled by how modern the **jammer architecture** is (`eraFactor`):

- **Jammer era factors** *(Gameplay Estimate)*: `Barrage = 0.25`, `Spot = 0.55`, `Deceptive = 0.75`, `MultiBeamAESA = 1.00`.
- **Base residual & era blend:**

```math
\text{baseRes} = \min\!\left(1, \text{jamEff} \times 10^{-3.2 \times jr}\right)
```

```math
\text{blend} = \min(1, jr \times 1.4), \qquad \text{eraScale} = 1 + (\text{eraFactor} - 1) \times \text{blend}
```

```math
\text{residual} = \min(1, \text{baseRes} \times \text{eraScale})
```

Notice how legacy radars (`jr = 0.00`) suffer full jamming regardless of jammer era, whereas modern AESA radars (`jr = 0.74`) crush old barrage noise and force an attacker to bring a modern `MultiBeamAESA` jammer to punch back through.

### 3. Mainlobe, Sidelobes & `"Jammed"` UI Strip

Each radar's half-beamwidth is clamped from its beamwidth:

```math
\text{halfBeam} = \text{clamp}(\text{bw} \times 0.5, 0.5^\circ, 12^\circ)
```

- **Mainlobe edge (`1 × halfBeam`):** −3 dB relative to boresight.
- **First sidelobe (`4 × halfBeam`):** `1stSL − AdaptiveNull`.
- **Far sidelobe (`12 × halfBeam`):** `FarSL − AdaptiveNull`.
- **Tactical UI honesty:** The vanilla `"Jammed"` contact indicator is stripped outside **20°** off the jamming axis (**35°** for legacy mechanical radars) so flanking ships report clean angles.

### 4. Band Dilution, Friendly EMI & Radar Postures

- **Band dilution:** Spreading a transmitter across `totalBands` reduces per-band power to $`\max\!\left(0.35, \sqrt{\text{effSim} / \text{totalBands}}\right)`$ (e.g., 1 simultaneous channel across 9 bands clamps to **0.35×**). Choosing **Focused** boosts the target band to **2.2×** while dropping unfocused bands to **0.25×**.
- **Friendly EMI:** Defensive `SLQ-32` emitters never blind their own ship's fire-control radars. Off-band focused jamming receives **−25 dB** isolation against neighboring bands.
- **Radar emission postures** *(Gameplay Estimate)*:

| Posture | Range Change | Jammed Signal Boost | Flank Penalty | ESM Detectability |
| --- | ---: | ---: | ---: | ---: |
| **LPI** | −22% | — | — | −70% (`0.30×`) |
| **Balanced** | Baseline | Baseline | None | Baseline (`1.00×`) |
| **Burn-Through** | — | `3.0×` PESA / `3.5×` AESA & LPI | `0.62×` PESA / `0.78×` AESA | `2.60×` PESA / `1.95×` AESA / `1.60×` LPI |

- **Workshop ERP soft-clamp** *(prevents modded runaway power)*: Aircraft jammers clamp at **600 kW** soft / **1,500 kW** hard (**1,200 / 2,500 kW** for AESA); shipboard jammers clamp at **1,500 kW** soft / **3,500 kW** hard (**2,500 / 6,000 kW** for AESA).

### Worked Example — `Buket` OECM vs. Three Radar Eras

**A. Step-by-step formula check** *(illustrative raw `jamEff = 100`, **Gameplay Estimate**)*:

| Radar (Tier) | `jr` | `10^(-3.2 × jr)` | `baseRes` | `blend` | Residual vs. `Barrage` (`0.25`) | Residual vs. `Spot` (`0.55`) | Residual vs. `MultiBeamAESA` (`1.00`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **SPS-40** (`LegacyMechanical`) | `0.00` | `1.0000` | `1.000` | `0.00` | **100.0%** | **100.0%** | **100.0%** |
| **SPY-1A** (`PESA`) | `0.50` | `0.0251` | `1.000` | `0.70` | **47.5%** | **68.5%** | **100.0%** |
| **Type 346A** (`AESA`) | `0.74` | `0.0043` | `0.429` | `1.00` | **10.7%** | **23.6%** | **42.9%** |

Look at `SPY-1A` against `Barrage`: $\text{blend} = 0.50 \times 1.4 = 0.70$, so $\text{eraScale} = 1 + (0.25 - 1) \times 0.70 = 0.475$, cutting residual jamming from `100%` down to **47.5%**.

**B. Calibrated in-game benchmarks** *(full link geometry, **Gameplay Estimate**)*:

- **`Buket` OECM** blinds a Cold War **`SPS-40`** by **97.5%**, degrades an early-modern **`SPY-1A`** by **69.5%**, and only cuts a modern **`Type 346A`** AESA by **33.3%**.
- Swapping the attacker to a modern **`AN/ALQ-249 NGJ`** (`MultiBeamAESA`) pushes that same AESA radar back down to **83.2%** blinded.

## What to Expect In-Game

- **Before vs. after:** Instead of a map-wide fog of `"Jammed"` tags, you now see distinct directional corridors slicing across the tactical map. Flanking picket ships and off-axis AWACS aircraft keep crisp, clean plots even while the lead destroyer is heavily blinded.
- **Strict EMCON honesty:** Clicking **`EMCON`** silences all jammers, including defensive self-screeners. You can never magically self-screen while claiming to be totally radio silent.
- **Watch for tight-formation EMI:** When two friendly ships crowd close together on the same jamming band, the bottom-right **`EW`** map button turns amber (**`EW !`**) to warn you of friendly co-band interference. Separate your ships, focus your bands, or let **Shot Caller** deconflict them.
- **Exact controls:**
  - Select a friendly unit → **Radio Routine → Electronic Warfare** to adjust radar posture (**`LPI`**, **`Balanced`**, **`Burn-Through`**), focus band (**`Wide` / `Focused`**), and **`EMCON`**.
  - Press **`Alt+E`** (or click **`EW`** / **`EW !`**) to toggle directional jamming corridors on the tactical map.
  - Press **`Ctrl+Shift+F12`** (or **`F10 → Dynamic EW`**) for Diagnostics, and **`Ctrl+Shift+F8`** (or **`F10 → SPEAR`**) for global settings.
- **Edge cases:** Workshop radars that previously defaulted to `Undefined` band are automatically mapped by platform role so they are no longer 100% immune, and extreme modded ERP numbers are smoothly soft-clamped so a single fictional pod cannot wipe out an entire theater.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Tactical map with `EW` overlay (`Alt+E`) turned ON, showing a directional jamming corridor blinding a lead destroyer head-on while an off-axis picket ship retains a clean radar plot without the `"Jammed"` label.*
<!-- Future screenshot: ew-directional-corridor-and-flank.png -->

> **[Screenshot Placeholder]** *Electronic Warfare panel comparing radar posture (`LPI` / `Balanced` / `Burn-Through`) and amber `EW !` tight-formation EMI warning button in the bottom-right corner.*
<!-- Future screenshot: ew-emi-warning-and-posture.png -->

---

[← Back to DynamicEW Overview](DynamicEW) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/EW/Standalone/Task/PHASE_1_Core_RF_Jamming_And_Energy_Strip.md)
