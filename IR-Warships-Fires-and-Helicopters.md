# Warships, Fires & Helicopters

Replaces flat surface-vessel and helicopter infrared signatures with propulsion-aware funnel heat, hull aspect curves, stealth ship exhaust cooling, dramatic all-aspect shipboard fire beacons, and HIRSS helicopter exhaust suppressors.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, thermal stealth and battle damage barely exist outside jet aircraft:

- **Every warship glows the same:** Vanilla gives surface vessels a flat `1.0` IR signature. A massive gas-turbine cruiser steaming at 30 knots, a quiet nuclear carrier idling at station, and a stealth frigate with water-cooled exhausts all look nearly identical to an infrared sensor.
- **Battle damage fires are invisible to IR:** A burning destroyer whose superstructure is engulfed in flames emits no extra thermal beacon compared to an undamaged hull.
- **Every helicopter runs equally hot:** Vanilla applies a flat offset (`kinetic + 1.0`) to helicopters, completely ignoring infrared exhaust suppressors fitted to modern combat and naval helicopters.

SPEAR brings realistic thermal contrast to maritime surface warfare and low-altitude rotorcraft operations.

## How It Works in the Real World

At sea, thermal contrast is driven by three main heat sources:

- **Propulsion stacks (MWIR):** Uncooled gas-turbine exhausts vent massive plumes of hot gas and scale sharply with engine load as a ship accelerates. Steam plants are also bright, diesels run cooler, and **nuclear, electric, and AIP vessels** have no hot combustion exhaust stack — leaving only faint auxiliary and hull heat.
- **Stealth exhaust cooling:** Modern low-observable warships (`Zumwalt`, `Type 055`, `FREMM`, `Type 45`, `Mogami`) mix cool ambient air or seawater spray into their exhausts via eductors and baffle ducts, dramatically cutting their funnel MWIR signature and lowering hull skin emissivity.
- **Shipboard fires:** Once fuel or ordnance ignites inside a warship compartment, the ship stops behaving like a normal naval target. Flames and superheated steel turn the vessel into a massive **all-aspect MWIR + LWIR beacon** visible from **40+ nmi** away — even bow-on and even on an otherwise stealthy hull.
- **Helicopter IR suppressors (HIRSS):** Modern naval and attack helicopters fit **Hover Infrared Suppressor Systems** that mix cold rotor downwash air with hot turboshaft exhaust and shield hot metal from line of sight, slashing MWIR output significantly compared to legacy unshielded designs.

## The Math Behind It

All scaling constants below are calibrated **Gameplay Estimates** benchmarked against realistic maritime FLIR and IRST detection ranges.

### 1. Warship Propulsion & Stealth Tiers

SPEAR reads each vessel's main/auxiliary propulsion plant type directly from its unit data:

| Propulsion Plant | MWIR Stack Multiplier | Relative Stack Heat |
| --- | --- | --- |
| **`GasTurbine`** | `1.25×` | Hottest uncooled exhaust plumes |
| **`Steam`** | `1.05×` | Warm boiler stacks and piping |
| **`Diesel`** | `0.75×` | Cooler, lower-flow exhaust |
| **`Nuclear` / `Electric` / `AIP`** | `0.22×` | Minimal funnel heat (no main combustion exhaust) |
| **`Unknown` (fallback)** | `0.85×` | Neutral default for unclassified plants |

| Vessel Tier | Example Classes | `tailDryShield` (Stack) | `skinEmiss` (Hull) |
| --- | --- | --- | --- |
| **`VesselStealthIr`** | *Zumwalt*, *Constellation*, *Type 055*, *Type 052D*, *FREMM*, *Type 45*, *Type 26*, *Mogami*, *Project 22350* | `0.38` | `0.65` |
| **`SubmarineSurfaced`** | Surfaced submarines (submerged stay on vanilla) | `0.65` | `0.75` |
| **`VesselNuclear`** | Nuclear carriers, cruisers, and escorts | `1.00` | `0.95` |
| **`VesselConventional`** | Conventional cruisers, destroyers, frigates, auxiliaries | `1.00` | `1.00` |

### 2. Warship Load, Aspect & Stack/Hull Equations

Engine load equals `0.30` when nearly stopped (`< 1.5 kn` and telegraph `≤ 0`), otherwise:

```math
\text{load} = 0.35 + 0.65 \cdot \max\!\left(\frac{|\text{telegraph}|}{5}, \frac{\text{speed}_{\text{kn}}}{30}\right)
```

Funnel MWIR and hull LWIR (using bow `0.60`, broadside `1.00`, stern `0.65` aspect interpolation) are:

```math
\text{stackMwir} = 0.35 \cdot \text{Size} \cdot \text{PlantFactor} \cdot \text{load} \cdot \text{tailDryShield}
```

```math
\text{hullLwir} = 0.48 \cdot \text{Size} \cdot \text{aspect}(0.60, 1.00, 0.65) \cdot \text{skinEmiss}
```

### 3. Shipboard Fire Beacons

Active compartment fires add **all-aspect** thermal intensity per burning compartment:

| Fire Severity (per compartment) | Fire Units Added | Added MWIR (`0.90 × units`) | Added LWIR (`0.45 × units`) |
| --- | --- | --- | --- |
| **`SelfExtinguishing`** | `+0.25` | `+0.225` | `+0.113` |
| **`Moderate`** | `+0.85` | `+0.765` | `+0.383` |
| **`Severe`** | `+1.85` | `+1.665` | `+0.833` |

```math
\text{MWIR}_{\text{total}} = \text{stackMwir} + 0.90 \cdot \text{fireUnits}, \qquad \text{LWIR}_{\text{total}} = \text{hullLwir} + 0.25 \cdot \text{stackMwir} + 0.45 \cdot \text{fireUnits}
```

### 4. Helicopter Thermal Model

Helicopter power load is `0.10` when parked on deck or ground, and rises in flight with airspeed:

```math
\text{powerLoad} = 0.78 + 0.22 \cdot \text{Clamp01}\!\left(\frac{\text{speed}}{\text{maxSpeed}}\right)
```

| Helicopter Tier | Example Platforms | `tailDryShield` | `skinEmiss` |
| --- | --- | --- | --- |
| **`HelicopterHirss`** | MH-60, AH-64, AH-1Z, NH90, AW101, Ka-52, Mi-28, Z-10, Z-20, V-22, CH-53K | `0.38` | `0.78` |
| **`HelicopterStandard`** | Legacy/unshielded helicopters (e.g., older Sea King, Ka-27) | `1.00` | `1.00` |

### Worked Example: Nuclear vs. Gas-Turbine Stack MWIR + Severe Fires

Compare three identical-size warships (`Size = 1.0`, full load `load = 1.0`) — first undamaged, then taking **2 severe compartment fires**:

1. **Nuclear vessel (undamaged):**
   ```math
   \text{stackMwir} = 0.35 \times 1.0 \times 0.22 \times 1.0 \times 1.00 = \mathbf{0.077}
   ```
2. **Conventional gas-turbine vessel (undamaged):**
   ```math
   \text{stackMwir} = 0.35 \times 1.0 \times 1.25 \times 1.0 \times 1.00 = \mathbf{0.438} \quad (\mathbf{5.68\times}\text{ hotter stack!})
   ```
3. **Stealth gas-turbine vessel (`tailDryShield = 0.38`, undamaged):**
   ```math
   \text{stackMwir} = 0.35 \times 1.0 \times 1.25 \times 1.0 \times 0.38 = \mathbf{0.166}
   ```
4. **Adding 2 Severe fires** (`2 × 1.85 = 3.70` fire units):
   ```math
   \text{fireMwir} = 0.90 \times 3.70 = \mathbf{+3.33}, \qquad \text{fireLwir} = 0.45 \times 3.70 = \mathbf{+1.67}
   ```

Even on the stealthy gas-turbine hull, two severe fires raise MWIR from `0.166` to **`3.50`** — over **21× hotter** than its normal cruising funnel, instantly lighting up IR sensors from beyond **38 nmi**!

## What to Expect In-Game

- **Calibrated benchmark detection ranges** (modern dual-band FLIR/IRST reference):
  - *Slava*-class cruiser broadside: **`22–35 nmi`**
  - *Type 055* stealth destroyer broadside: **`14–22 nmi`**
  - Any major warship with severe fires: **`> 38 nmi`** (`> 3.5×` baseline contrast)
- **Slow down to stay cooler:** Dropping telegraph reduces gas-turbine stack MWIR meaningfully, especially on conventional warships trying to evade maritime patrol FLIR.
- **Damage control matters thermally:** Putting out severe deck fires doesn't just save the ship from sinking — it shuts down a beacon that pulls IR sensors and IR-guided missiles straight to you.
- **HIRSS helicopters survive better:** An `MH-60` or `AH-64` running low over the ocean shows a much smaller tailpipe plume to enemy IRST and MANPADS than an unshielded legacy helicopter.
- **Thermal Inspector:** Select any ship, surfaced submarine, or helicopter and press **`Ctrl+Shift+F11`** (or **`F10 → Dynamic IR`**) to see its plant type, stealth tier, load factor, active fire units, and live MWIR/LWIR values.
- **Config toggle:** `[IR.General] EnableVesselsAndHelos = true` in `BepInEx/config/com.spear.seapower.cfg`.
- **Scope note:** **Submerged submarines remain on vanilla logic** (they have no open air exhaust or ocean-surface thermal hull). Only surfaced submarines use SPEAR's thermal surface model.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Thermal Inspector (`Ctrl+Shift+F11`) comparing a Slava-class cruiser vs. a Type 055 stealth destroyer at flank speed, plus an undamaged destroyer vs. one with two Severe compartment fires burning.*
<!-- Future screenshot: ir-warships-and-fire-beacon.png -->

> **[Screenshot Placeholder]** *Side-by-side Thermal Inspector view of an MH-60R (HIRSS suppressed) vs. an unshielded legacy helicopter showing the tail MWIR reduction.*
<!-- Future screenshot: ir-helicopter-hirss-comparison.png -->

---

[← Back to DynamicIR Overview](DynamicIR) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/Standalone/docs/kb/01_THERMAL_PHYSICS_AND_ARCHITECTURE.md)
