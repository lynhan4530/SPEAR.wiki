# Afterburner & Thermal Inertia

Replaces vanilla *Sea Power*'s flat, instant-jump aircraft infrared model with a dual-band thermal engine that simulates dry vs. afterburner plumes, engine spool-up and glowing-nozzle cool-down lag, supersonic Mach² skin heating, stealth exhaust shielding, and proper high-altitude behavior.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* treats aircraft heat as a rough, outdated shortcut that creates several immersion-breaking and tactical errors:

- **IRST and FLIR ignore heat completely:** Vanilla infrared sensors hardcode target signature to `1`, ignoring afterburners, throttle cuts, airframe heating, and stealth shaping. An F-35C cruising cold looks identical to an F-15C in full burner.
- **Instant throttle jumps:** Vanilla missile scaling snaps instantaneously across five discrete telegraph steps (`0..4` → `0.5 / 0.8 / 0.9 / 1.0 / 1.5×`) with zero spool-up delay when lighting afterburners and zero residual glow after cutting them.
- **Inverted nose vs. beam aspect:** Vanilla assigns a higher thermal multiplier straight from the nose (`0.32` at `0°`) than from the side/beam (`0.165` at `90°`), which is backwards for real jet aircraft.
- **Zero stealth reduction:** Low-observable aircraft with buried S-ducts and shielded nozzles (`F-35C`, `F-22`, `B-2`) emit roughly the same heat as unshielded 4th-generation fighters (`F-15C`).
- **Negative signatures above 120,000 ft:** Vanilla's altitude curve breaks at extreme altitudes and can produce negative thermal scaling factors.
- **Silent `.ini` parsing bug:** Numeric infrared signature values in unit definition files (such as LRASM's ultra-low `0.00001`) fail vanilla's keyword parser and silently fall back to `Medium (100.0)` — making stealthy cruise missiles glow like huge targets.

SPEAR fixes all six issues in one unified model shared by sensors and missile seekers.

## How It Works in the Real World

Infrared tracking splits into two primary atmospheric windows, and real aircraft behave very differently in each band:

- **MWIR (3–5 µm, Mid-Wave Infrared):** Dominated by very hot combustion gas and exposed engine metal — turbine blades, exhaust pipes, and afterburner plumes. Because hot metal is recessed inside the aircraft, MWIR is strongly aspect-dependent (dimmest from the nose, brightest from the tail) and can be heavily suppressed with curved **S-duct intakes**, cooled nozzles, and **dorsal (top-mounted) exhausts**.
- **LWIR (8–12 µm, Long-Wave Infrared):** Dominated by warm surfaces closer to ambient temperature — the aircraft skin, leading edges, and exhaust-heated rear fuselage. At supersonic speeds, air compresses and heats the entire airframe through **aerodynamic stagnation heating**, which scales with the square of Mach number:

```math
T_{\text{aw}} \propto T_\infty \left(1 + 0.2 \, r \, M^2\right)
```

Nozzle shaping and stealth coatings can hide an engine from the front at Mach 0.8, but **nothing can hide kinetic skin heating above Mach 1.5**. That is why supercruising stealth fighters still light up modern dual-band LWIR sensors.

When a pilot slams the throttle into afterburner, the bright gas plume blooms rapidly over roughly a second. When the pilot pulls out of burner, the fuel-fed gas flame collapses almost immediately — **but the white-hot metal nozzle stays bright for several seconds** as it cools back down.

## The Math Behind It

All scaling constants below are calibrated **Gameplay Estimates** designed to produce historically consistent detection ranges across Cold War and modern eras.

### 1. Thermal Inertia (Spool-Up & Cool-Down)

Every aircraft smoothly tracks three separate thermal states using first-order exponential lag each simulation tick:

```math
\alpha = 1 - e^{-\Delta t / \tau}, \qquad X_{\text{new}} = X_{\text{old}} + (X_{\text{target}} - X_{\text{old}}) \cdot \alpha
```

| Thermal State | Heating / Spool-Up $\tau$ | Cooling / Cutoff $\tau$ | Physical Meaning |
| --- | --- | --- | --- |
| **Dry thrust (`SmoothedDry`)** | `0.90 s` | `2.20 s` | Turbine core heat ramping up and shedding heat after throttle changes |
| **Afterburner gas plume (`AbPlume`)** | `0.85 s` | `0.50 s` | Bright exhaust flame blooms quickly and collapses fast once fuel cuts |
| **Nozzle metal glow (`NozzleHeat`)** | `1.00 s` | `3.00 s` | Superheated tailpipe metal takes ~8–9 s to fully cool down |

### 2. MWIR Engine & Plume Output

Engine scale normalizes total dry thrust across one or more engines (multiplied by `0.35×` for turboprop/piston aircraft, which have no afterburner):

```math
\text{EngineScale} = \text{Clamp}\!\left(\left(\frac{N_{\text{engines}} \cdot T_{\text{maxDry,N}}}{130{,}000}\right)^{0.75}, 0.15, 3.50\right)
```

Dry load rises nonlinearly with throttle (floored at `0.15` when the engine is idling, or `0.04` when shut down):

```math
\text{dryLoad} = \text{Clamp}(\text{thrustPct}, 0.15, 1.0)^{1.6}
```

Total MWIR combines the dry turbine/exhaust aspect curve (base nose `0.16`, beam `0.42`, tail `1.00`), the active afterburner plume, and residual glowing-nozzle heat:

```math
\text{MWIR} = \text{dryMwir} + \text{abMwir} + \text{residualMwir}
```

### 3. LWIR Skin & Mach² Aerodynamic Heating

Above Mach `0.55`, aerodynamic heating rises sharply with speed and fades gradually in thin upper air — staying strictly positive above 120,000 ft with a `0.15` floor:

```math
\text{altSkinFactor} = \text{Clamp}\!\left(\frac{1}{1 + \frac{\max(0, \text{alt}_m - 18{,}000)}{25{,}000}}, 0.15, 1.0\right)
```

```math
\text{aeroHeat} = 0.72 \cdot \text{SizeFactor} \cdot \text{aeroEmissivity} \cdot \max(0, M - 0.55)^{2.2} \cdot \text{altSkinFactor}
```

Above Mach `1.0`, low-observable skin emissivity smoothly blends toward `0.90` by Mach `1.6` because hot stagnation air heats every airframe regardless of paint. Total LWIR then combines base skin glow, kinetic heating, and rear-fuselage soak from the engine:

```math
\text{LWIR} = 0.18 \cdot \text{SizeFactor} \cdot \text{SkinEmissivity} + \text{aeroHeat} + 0.28 \cdot \text{MWIR}
```

### 4. Aircraft Stealth Tiers

| Stealth Tier | Example Platforms | Nose | Beam | Tail (Dry) | Afterburner | Base Skin |
| --- | --- | --- | --- | --- | --- | --- |
| **`Standard4thGen`** | F-15C, F-16, Su-27/33, MiG-29, legacy jets | `1.00` | `1.00` | `1.00` | `1.00` | `1.00` |
| **`ReducedIr45Gen`** | Su-57, Rafale, Typhoon, F/A-18E/F, EA-18G, Gripen, J-10C, J-16, F-15EX | `0.65` | `0.72` | `0.70` | `0.85` | `0.85` |
| **`Stealth5thGen`** | F-35, F-22, F-117, J-20, J-35 | `0.28` | `0.40` | `0.42` | `0.78` | `0.62` |
| **`FlyingWingDorsal`** | B-2, B-21, RQ-170, GJ-11 | `0.020` | `0.024` | `0.030` | `0.50` | `0.14` |

> **Dorsal shield angle:** For flying wings, deep beam/tail shielding assumes the observer is level with or below the aircraft. Above `+5°` observer elevation, shielding smoothly fades upward toward exposed top-exhaust values (`0.12` beam / `0.16` tail by `+30°`).

### 5. Numeric `.ini` IR Signature Fix

When a unit definition supplies a raw floating-point IR value instead of a keyword like `Medium`, SPEAR parses it directly and clamps positive floats to **`>= 0.0001`** instead of letting vanilla silently default to `Medium (100.0)`.

### Worked Example 1: Afterburner Spool-Up & Cutoff Cooling Curve

Tracking a fighter snapping into full afterburner (`0 → 1`) and then cutting back to military power (`1 → 0`):

| Time (`t`) | Spool-Up `AbPlume` ($\tau = 0.85\text{ s}$) | Spool-Up `NozzleHeat` ($\tau = 1.00\text{ s}$) | Cutoff `AbPlume` ($\tau = 0.50\text{ s}$) | Cutoff `NozzleHeat` ($\tau = 3.00\text{ s}$) |
| --- | --- | --- | --- | --- |
| **`0.0 s`** | `0.0%` | `0.0%` | `100.0%` | `100.0%` |
| **`1.5 s`** | `82.9%` | `77.7%` | `5.0%` | `60.7%` |
| **`3.0 s`** | `97.1%` | `95.0%` | `0.2%` | `36.8%` |
| **`9.0 s`** | ~`100.0%` | ~`100.0%` | `0.0%` | `5.0%` |

Notice the tactical takeaway: **1.5 seconds after cutting afterburner**, the gas flame is already down to `5%` — yet the glowing metal nozzle is still at **`60.7%`**, and it takes a full **`9 seconds`** to drop to `5%`. Pulling throttle the instant a missile leaves the rail won't immediately turn you cold!

### Worked Example 2: Subsonic Mach 0.8 vs. Supersonic Mach 1.8 Skin Heating

Compare only the Mach excess term $`\max(0, M - 0.55)^{2.2}`$ at the same altitude and airframe size:

- **Mach 0.8 (subsonic cruise):** $(0.80 - 0.55)^{2.2} = 0.25^{2.2} = \mathbf{0.0474}$
- **Mach 1.8 (supersonic dash):** $(1.80 - 0.55)^{2.2} = 1.25^{2.2} = \mathbf{1.6338}$

```math
\frac{1.6338}{0.0474} \approx \mathbf{34.5\times}
```

Even with zero afterburner (supercruise) and a stealth S-duct hiding the intake, accelerating from Mach `0.8` to Mach `1.8` increases aerodynamic skin heating by roughly **35×** — turning the entire airframe into a bright LWIR target.

## What to Expect In-Game

- **Aspect matters properly:** Turning nose-on toward an infrared threat now drops your signature dramatically compared to showing your beam or tail.
- **Cut burner early:** When merging or entering IRST coverage, drop out of afterburner **8–10 seconds ahead of time** so the residual nozzle glow cools down before you reach lock-on range.
- **Speed costs stealth:** Stealth fighters (`F-35`, `F-22`, `J-20`) are genuinely hard to spot head-on at subsonic cruise, but dashing at Mach 1.8+ surrenders much of that advantage to dual-band LWIR sensors.
- **Use terrain & altitude against flying wings:** A `B-2` or `B-21` is nearly invisible thermally from below or level — look-down fighters sitting more than `+5°` above it start seeing its dorsal exhaust troughs.
- **Thermal Inspector readout:** Select any aircraft and press **`Ctrl+Shift+F11`** (or **`F10 → Dynamic IR`**) to view live MWIR/LWIR values, stealth tier, active afterburner state, and 3-aspect detection ranges.
- **Config toggles** in `BepInEx/config/com.spear.seapower.cfg`:
  - `[IR.General] EnableDynamicIR = true`
  - `[IR.Parsing] EnableNumericIrSignatureFix = true`
  - Also accessible via **`F10 → SPEAR`** / **`Ctrl+Shift+F8`** → **Diagnostics** beside **IR**.
- **Scope note:** High-altitude physics stays stable past 120,000 ft, and non-infrared visual eyeball spotting is intentionally untouched.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Thermal Inspector (`Ctrl+Shift+F11`) comparing an F-15C in full afterburner vs. dry cruise, plus an F-35C head-on at Mach 0.8 vs. Mach 1.8, highlighting the MWIR/LWIR values and 3-aspect range estimates.*
<!-- Future screenshot: ir-afterburner-thermal-inspector.png -->

> **[Screenshot Placeholder]** *Side-by-side cooling curve observation 0 s, 2 s, and 9 s after cutting afterburner, showing the gas plume vanishing while residual nozzle heat lingers in the inspector readout.*
<!-- Future screenshot: ir-nozzle-cooldown-sequence.png -->

## Further Details

- **Stealth cruise missiles:** Low-signature subsonic missiles such as LRASM benefit from both the numeric `.ini` IR fix (preventing silent fallback to `100.0`) and dedicated low-MWIR cruise thermal modeling, whereas boosting rocket-powered SAMs and AShMs burn brightly in MWIR while their motor is lit.
- **Turboprops & piston aircraft:** Modeled with a `0.35×` engine scale and no afterburner, reflecting lower exhaust temperatures relative to high-thrust jet fighters.

---

[← Back to DynamicIR Overview](DynamicIR) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/Standalone/docs/kb/01_THERMAL_PHYSICS_AND_ARCHITECTURE.md)
