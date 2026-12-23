# Stealth Warships & Damage

DynamicRCS fixes ship radar geometry for high-altitude observers, captures sharp bow-versus-beam shaping on stealth and reduced-LO hulls, models bright broadside specular flashes, and progressively ruins a warship's signature as battle damage, fires, and sinking tear open the superstructure.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, naval surface stealth breaks down in three common ways:

- **High-altitude look-down punishes bow-on ships:** Vanilla's 3D angle check treats a high-flying AWACS or fighter looking down at a bow-on warship as if it were staring at the ship's full broadside profile, erasing bow-aspect tactical maneuvering.
- **Unrealistic default bow ratio:** Whenever a hull is missing explicit `FrontalArea` or `SideArea` entries, vanilla falls back to a coarse `2:1` ratio (bow RCS = `0.5 × broadside`), far too flat for modern tumblehome and faceted hulls.
- **Battle damage and fires are invisible to radar:** A burning destroyer with buckled deckhouse panels, blown hangar doors, and a roaring superstructure fire keeps the exact same pristine radar return as when it sailed out of port.

## How It Works in the Real World

Warships sit flat on the horizontal sea plane, so radar aspect is driven primarily by horizontal azimuth:

- **Bow-on stealth:** Faceted tumblehome hulls (`Zumwalt`, `Visby`, `Mogami`, `FDI`, `FREMM`) angle flat plates away from dead ahead, shrinking bow RCS to roughly **`10–15%`** of beam return.
- **Broadside specular flash:** Near dead beam (`90°`), massive vertical hull walls and flat superstructure faces reflect energy straight back in a narrow, bright flash.
- **Stern / transom penalty:** Looking from astern catches flat helicopter decks, open boat bays, wake corners, and flat transoms — typically raising stern RCS **`15–25%`** above the bow.
- **Battle damage & fires destroy LO shaping:** Missile hits peel away composite skin panels, blow open hangar doors, shatter radar-absorbent coatings, and twist sharp edges into jagged corner reflectors. Meanwhile, dense roaring fires, smoke, and debris fields add further radar scattering until a sinking wreck blossoms dramatically on every scope.

## The Math Behind It

All class ratios, flash boosts, and damage weights below are calibrated **Gameplay Estimates**.

### 1. Warship Signature Classes

| Hull Class | Example Ships | Bow / Beam Ratio | Stern vs. Bow | Beam Flash Boost | Max Damage Multiplier |
| --- | --- | ---: | ---: | ---: | ---: |
| `Stealth` | `Zumwalt`, `Visby`, `Mogami`, `FDI`, `FREMM` | `0.10–0.15` | `1.25×` | `+0.22–0.28` | `3.8–5.0×` |
| `ReducedLO` | `Type 055`, `Type 45`, `Arleigh Burke` | `0.14–0.19` | `1.22–1.25×` | `+0.18–0.22` | `2.1–3.0×` |
| `Conventional` | `Ticonderoga`, `Slava`, `Nimitz` | `0.20–0.28` | `1.15–1.20×` | `+0.15` | `1.30–1.35×` |

### 2. Horizontal XZ Aspect & Beam Flash

Ship aspect is evaluated strictly on the horizontal sea plane (`horizFwdDot` from the XZ projection toward the radar):

```math
\sigma_{\text{end}} = \text{Lerp}(\sigma_{\text{bow}}, \sigma_{\text{bow}} \times M_{\text{stern}}, \text{horizFwdDot}^2)
```

```math
\text{beamFlash} = 1 + \text{boost} \times \sin^6(\text{az})
```

```math
\sigma_{\text{intact}} = \text{Lerp}(\sigma_{\text{end}}, \sigma_{\text{broadside}}, t_{\text{Az}}) \times \text{beamFlash}
```

The sixth-power sine term (`sin⁶`) keeps the specular flash tightly concentrated right near dead beam (`90°`) instead of bloating every oblique quarter angle.

### 3. Battle Damage, Active Fires & Sinking

Active compartment fires are weighted by severity:

- `Severe` = **`1.00`**
- `Moderate` = **`0.60`**
- `SelfExtinguishing` = **`0.25`**

```math
\text{fireSeverity} = \text{clamp}_{0,1}\!\left(\frac{\text{fireSum}}{\max(1, \text{numCompartments} \times 0.65)}\right)
```

```math
\text{degrade01} = \text{clamp}_{0,1}(0.70 \times \text{damageFrac} + 0.55 \times \text{fireSeverity})
```

*(If the ship is actively **sinking**, `degrade01` is floored at **`0.85`**.)*

```math
\text{damageMult} = 1 + (\text{maxDmgMult} - 1) \times \text{degrade01} \times \text{severityScale}
```

```math
\sigma_{\text{final}} = \sigma_{\text{intact}} \times \text{bandFactor} + \sigma_{\text{intact}} \times (\text{damageMult} - 1)
```

Just like stores, bay blooms, and plumes, low-band radar scaling (`bandFactor`) applies **only** to the intact hull — battle damage never gets multiplied a second time by low-frequency shaping.

### Worked Example: Stealth Warship Intact vs. Damaged & Burning

Consider a `Stealth`-class ship (such as `Zumwalt`) using an **illustrative `100 m²` broadside baseline** with `bow/beam = 0.12`, `stern = 1.25×`, `beamFlash boost = 0.25`, `maxDmgMult = 5.0×`, and default `VesselDamageSeverityMultiplier = 1.0`:

| Ship State & Aspect | Calculation (`m²`) | Final RCS (`m²`) | Detection Range vs. Intact Bow |
| --- | --- | ---: | ---: |
| Intact, dead bow-on | `100 × 0.12` | `12.0` | `1.00×` |
| Intact, dead stern-on | `12.0 × 1.25` | `15.0` | `1.06×` |
| Intact, dead beam flash (`az = 90°`) | `100 × (1 + 0.25)` | `125.0` | **`1.80×`** |
| Damaged/burning (`degrade01 = 0.60`), bow-on | `12.0 × (1 + 4.0 × 0.60) = 12.0 × 3.40` | `40.8` | **`1.36×`** |
| Sinking (`degrade01 = 0.85`), bow-on | `12.0 × (1 + 4.0 × 0.85) = 12.0 × 4.40` | `52.8` | **`1.45×`** |

Notice how hard a pristine stealth warship falls off once it takes hits: even keeping its bow pointed straight toward the threat, heavy damage and fires (`degrade01 = 0.60`) multiply its RCS **`3.40×`** (`+36%` detection range) — erasing much of its stealth edge and helping incoming missiles lock on more cleanly.

## What to Expect In-Game

- **Bow-on positioning works against AWACS too:** Because aspect uses horizontal XZ geometry, turning a stealth frigate or destroyer bow-on against a threat axis genuinely protects its signature even against high-flying aircraft.
- **Avoid showing dead beam:** Turning broadside for a full salvo or course change triggers the sharp `sin⁶` specular flash (`1.80×` detection range vs. bow-on for our `Stealth` example) — time turns carefully inside enemy radar horizons.
- **Stealth hurts worst when hit:** Conventional hulls (`1.30–1.35×` max damage multiplier) barely notice radar degradation, while ultra-clean `Stealth` hulls (`3.8–5.0×`) lose dramatically more of their camouflage once battered and burning.
- **Direct chaff synergy:** Lowering your ship's live aspect bow-on directly improves the odds that blooming chaff clouds outshine your hull — see **[Seeker — Physical Expanding Chaff & Active RF Decoys](Seeker-Physical-Chaff)**.
- **Config toggles** (`BepInEx/config/com.spear.seapower.cfg`, section `[RCS.Vessels]`):
  - `EnableVesselAspectRealism`
  - `EnableVesselDamageAndFireRcs`
  - `VesselDamageSeverityMultiplier` (default `1.0`)

## In-Game Screenshots

> **[Screenshot Placeholder]** *Side-by-side RCS Diagnostics overlay (`Ctrl+Shift+F9`) on a `Zumwalt`- or `Visby`-class ship comparing intact bow-on stealth, broadside specular flash, and a burning damaged hull with elevated `damageMult`.*
<!-- Future screenshot: rcs-stealth-warship-damage-zumwalt.png -->

---

[← Back to DynamicRCS Overview](DynamicRCS) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/RCS/Standalone/docs/kb/01_VISION_AND_PHYSICS_DOCTRINE.md)
