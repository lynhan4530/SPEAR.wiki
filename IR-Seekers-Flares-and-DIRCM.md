# IR Seekers, Flares & DIRCM

Calibrates infrared missile seekers across three technological generations using the same dual-band thermal engine as IRST sensors, fixes vanilla's blown-out afterburner lock ranges and EMCON eyeball clamps, adds throttle- and stealth-aware flare resistance, and includes a unit-level DIRCM equipment catalog.

> **Honest Scope Note on DIRCM:** In the current version of SPEAR, **DIRCM is an equipment catalog and Thermal Inspector readout only** (`AN/AAQ-45 DAIRCM`, `AN/AAQ-24 LAIRCM`, `CIRCM`, and `101KS-O` mapped to exact aircraft and helicopters). **Active closed-loop laser jamming is a planned future feature** — do not expect DIRCM suites to actively blind incoming missiles yet.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s infrared missile behavior breaks down in four critical ways:

- **Absurd afterburner lock ranges:** Vanilla multiplies the missile's passive seeker range by its raw thermal scaling factor — blowing a `5 nmi` IR seeker out to **`5 nmi × 15× = 75 nmi`** against an afterburning tail!
- **Stale launch-point aspect:** Vanilla evaluates target thermal aspect relative to where the missile was *launched*, rather than from the missile's actual live position during flight.
- **EMCON eyeball clamp:** When a fighter flies with radar OFF (EMCON), vanilla caps even uncaged all-aspect IR missiles down to the pilot's naked-eye visual visibility range.
- **Flat flare math:** Vanilla rolls a static countermeasure probability that ignores whether the target is blazing in full afterburner (overpowering flares) or coasting cold in a stealth airframe (making flares wildly effective).

## How It Works in the Real World

Infrared missiles evolved through three major seeker generations:

- **Gen 1–2 — Uncooled Rear-Aspect MWIR** (`AIM-9B/D/E/G/H/J`, `R-3S`, `PL-2`): Narrow-band detectors sensitive almost exclusively to scorching tailpipes (`94%` MWIR). Must be launched from behind the target and are easily lured by flares and sunlit ocean clutter.
- **Gen 3 — Cooled All-Aspect MWIR** (`AIM-9L/M`, `R-60/73`, `R-27T/ET`, `Stinger`, `Igla`): Cryogenically cooled seekers that pick up both exhaust heat and enough LWIR skin glow (`20%` LWIR) to engage fighters head-on, with stronger background rejection.
- **Gen 4–5 — Dual-Band Imaging IR (IIR)** (`AIM-9X`, `IRIS-T`, `PL-10`, `AIM-132`, `RIM-116`, `HQ-10`): Focal-plane arrays that *image* the target's actual shape across both bands (`60% MWIR / 40% LWIR`), rejecting hot point-source flares and clutter far better than reticle seekers.

When defending against IR missiles, real pilots **immediately pull out of afterburner** before popping flares. A blazing afterburner plume easily outshines a magnesium flare; a low-thrust or stealth-shielded aircraft drops closer to flare temperature so decoys become much more convincing.

## The Math Behind It

Reference baseline and flare weights below are calibrated **Gameplay Estimates** aligned with open-source air-to-air missile envelopes.

### 1. Seeker Generations

| Seeker Generation | Representative Missiles | MWIR / LWIR Mix | Clutter Rejection (`bgRej`) | Hot Target Range Cap |
| --- | --- | --- | --- | --- |
| **`RearAspectEarlyMwir`** | `AIM-9B`, `R-3S`, `R-13M`, `PL-2`, `Magic 1` | `94% / 6%` | `0.15` | `1.65×` base |
| **`AllAspectCooledMwir`** | `AIM-9L/M`, `R-60/73`, `R-27T/ET`, `Stinger`, `Mistral` | `80% / 20%` | `0.55` | `1.85×` base |
| **`ModernDualBandIir`** | `AIM-9X`, `IRIS-T`, `PL-10`, `Python-4/5`, `RIM-116`, `HQ-10` | `60% / 40%` | `0.85` | `1.85×` base |

### 2. Calibrated Seeker Range Formula

Every seeker range is anchored to one concrete reference target — an **F-15C in dry cruise (Mach `0.85`, 85% thrust, tail `180°`, `20,000 ft`)**, whose reference thermal signature is **`MWIR = 0.771`, `LWIR = 0.447`**:

$$\text{rangeNM} = \text{baseNM} \cdot \sqrt{\frac{W_{\text{MWIR}} \cdot I_{\text{MWIR}} + W_{\text{LWIR}} \cdot I_{\text{LWIR}}}{W_{\text{MWIR}} \cdot 0.771 + W_{\text{LWIR}} \cdot 0.447}} \cdot \text{atmoFactor} \cdot \text{envFactor}$$

- **Altitude factor (`atmoFactor`):** Linearly scales from **`0.86`** at sea level to **`1.00`** at `20,000 ft` (`6,096 m`), and up to **`1.12`** by `40,000 ft`.
- **Safe upper cap:** Clamped at `baseNM × HotCapMultiplier` (`1.65×` or `1.85×`), preventing the vanilla `75 nmi` afterburner lock bug.
- **Live aspect geometry:** Evaluates aspect angle from the **missile's live position**, not its launch point.

### 3. Uncaged EMCON Bypass

For non-rear-aspect IR missiles with a seeker range limit of at least **`0.75 nmi`**, SPEAR lifts vanilla's pilot eyeball cap when radar is OFF — allowing uncaged all-aspect seekers (`AIM-9L/M/X`, `R-73`, `IRIS-T`, etc.) to lock on strictly by their own infrared head.

### 4. Throttle- & Stealth-Aware Flare Resistance

In standalone/non-*ExtendedGuidance* mode, SPEAR dynamically adjusts the missile's anti-flare resistance (clamped strictly within **`[0.00, 0.95]`**) based on the target's live heat state:

| Target Condition | Resistance Modifier | Effect |
| --- | --- | --- |
| **Afterburner / hot nozzle** | `+0.22 × clamp01(max(AbPlume, 0.75 × NozzleHeat))` | Hard for flares to overpower the plume or glowing nozzle |
| **5th-gen / flying-wing stealth (non-AB)** | `-0.16` | Lower contrast makes decoy flares much more believable |
| **Low / idle throttle (`< 65%` dry or engine off)** | `-0.14` | Stacks with stealth down to **`-0.30`** total! |

### Worked Example: Flare Resistance Shift (Full AB vs. Stealth Idle)

Assume an illustrative missile with a **`0.40`** baseline anti-flare resistance value (*example baseline for comparison*):

- **Target in full afterburner (`AbPlume = 1.00`):**
  $$0.40 + 0.22 \times 1.00 = \mathbf{0.62} \quad (\text{much harder to spoof with flares})$$
- **Target cuts throttle to idle (`< 65%` dry, conventional 4th-gen, cooled down):**
  $$0.40 - 0.14 = \mathbf{0.26} \quad (\text{flares far more effective})$$
- **Stealth 5th-gen (`F-35C`) idling with no afterburner:**
  $$0.40 - 0.16 - 0.14 = \mathbf{0.10} \quad (\text{flares overwhelmingly effective — }\mathbf{-0.30}\text{ swing vs. baseline, }\mathbf{-0.52}\text{ swing vs. AB!})$$

*(Note: When **ExtendedGuidance** is installed, SPEAR automatically yields dynamic flare probability back to ExtendedGuidance so flare ratios are never double-modified.)*

## What to Expect In-Game

- **No more 75 nmi Sidewinder locks:** Hot tail locks extend seeker range realistically up to `1.65×–1.85×` base range, never absurdly across the entire map.
- **Radar-off dogfights work properly:** Uncaged all-aspect IR missiles now lock at full seeker range even while staying EMCON silent.
- **Cut burner *before* popping flares:** Leaving afterburner lit while dumping flares wastes your countermeasures. Remember thermal inertia too — glowing nozzles take several seconds to cool after pulling out of burner.
- **Thermal Inspector diagnostics:** Press **`Ctrl+Shift+F11`** (or **`F10 → Dynamic IR`**) to inspect live IR missile launch-gate readouts (`LimSens`) and the selected aircraft/helicopter's **`EO/IR DIRCM (equipment)`** row.
- **Config toggles** in `BepInEx/config/com.spear.seapower.cfg`:
  - `[IR.Seekers] EnableSeekerSynergy = true`
  - `[IR.Seekers] EnableUncagedIrSeeker = true`
  - `[IR.Countermeasures] EnableDynamicFlares = true`

## In-Game Screenshots

> **[Screenshot Placeholder]** *Thermal Inspector (`Ctrl+Shift+F11`) showing the `--- IR Missile Launch Gate ---` section during an uncaged EMCON IR lock-on beyond visual eyeball range.*
<!-- Future screenshot: ir-seeker-launch-gate-emcon.png -->

> **[Screenshot Placeholder]** *Thermal Inspector displaying the `EO/IR DIRCM (equipment)` readout for an equipped aircraft or helicopter (e.g., `AH-64E` showing `CIRCM`, `Su-57` showing `101KS-O`, or `MH-60S` showing `AN/AAQ-45 DAIRCM`).*
<!-- Future screenshot: ir-dircm-catalog-inspector.png -->

## Further Details

### Current DIRCM Equipment Catalog (Readout Only)

Matching is exact and case-insensitive on the unit ID. Unlisted variants (such as `SH-60B`, `AH-1W`, or `E-2D`) correctly report `No catalog entry`.

| DIRCM Suite | Cataloged Unit IDs | Status in Current Build |
| --- | --- | --- |
| **`AN/AAQ-45 DAIRCM`** | `usmc_ah-1z`, `usmc_uh-1y`, `usn_mh-60s` | Readout only (active jamming planned) |
| **`AN/AAQ-24 LAIRCM`** | `usn_p-8a`, `usn_p_8a`, `usmc_mv-22b`, `usmc_kc-130j` | Readout only (active jamming planned) |
| **`CIRCM`** | `usa_ah-64e` | Readout only (active jamming planned) |
| **`101KS-O`** | `wp_su-57` | Readout only (active jamming planned) |

---

[← Back to DynamicIR Overview](DynamicIR) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/Standalone/docs/kb/01_THERMAL_PHYSICS_AND_ARCHITECTURE.md)
