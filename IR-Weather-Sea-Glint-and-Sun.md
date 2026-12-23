# Weather, Sea Glint & Chase the Sun

Adds full environmental infrared physics to *Sea Power*: cold night-sky contrast boosts, band-dependent sunlit ocean clutter, cloud and precipitation attenuation with realistic close-range burn-through (fixing vanilla's 10 m overcast bug), solar glare, and true 4-tier **Chase the Sun** missile spoofing.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power*'s weather and sky interaction with infrared sensors has major gaps:

- **No day/night contrast:** Infrared detection performs identically against a blazing midday sky and a freezing black night sky.
- **Flat look-down penalty:** Vanilla applies one static look-down multiplier regardless of whether it's midnight or high noon, and regardless of whether you are using a 1980s single-band tracker or a modern dual-band imaging array.
- **No solar blinding or Chase the Sun:** Pilots cannot fly into the sun to break lock on older reticle IR missiles, and flying below a solid overcast cloud deck isn't modeled for sun visibility.
- **Harsh `0.001×` overcast cliff:** Vanilla collapses infrared missile seeker range by `0.001×` inside overcast weather — shrinking a `5 nmi` `AIM-9L` lock down to **~10 meters** and stalling AI fighters in launch loops!

## How It Works in the Real World

- **Cold night skies boost contrast:** Deep night skies emit very little background infrared radiation, making warm aircraft stand out more sharply by roughly `+8–11%` than against a sunlit daytime sky.
- **Sunlit ocean glint hurts early MWIR:** Reflections off choppy, sunlit waves generate intense mid-wave infrared clutter. Older single-band MWIR seekers looking down toward the sea lose huge amounts of range; modern dual-band sensors filter most of that shimmer out.
- **Clouds block sun & soften IR (not to zero):** Solid cloud decks absorb and scatter IR smoothly rather than acting like a brick wall. At close range, a jet exhaust still **burns through** haze, fog, and cloud edges. Above the cloud tops, full sunlight returns instantly.
- **Chase the Sun:** Early reticle-scan IR missiles lock onto the brightest point source in their field of view. If a defending pilot maneuvers cleanly toward the sun in clear sky, the bright solar disc can hijack the seeker and send the missile pitching harmlessly skyward. Modern **dual-band IIR seekers** (`AIM-9X`, `IRIS-T`, `PL-10`, `RIM-116`) see shape rather than just brightness and are completely immune.

## The Math Behind It

All coefficients below are calibrated **Gameplay Estimates** matching the live physics engine.

### 1. Day/Night Sky Contrast

```math
\text{skyFactor} = \text{Lerp}\!\left(1.06, 0.98 - 0.03 \cdot W_{\text{MWIR}}, \text{sun}\right)
```

At night (`sun = 0`), every sensor gains **`1.06×`** background contrast vs. `0.95–0.96×` at midday (`sun = 1`) — roughly an **`+10–11%`** clear-sky contrast boost.

### 2. Band-Aware Ocean Glint Look-Down Clutter

When looking downward toward the ocean surface (cloud cover dims glint to `0.25 × sun`):

```math
\text{clutter} = 0.24 + 0.26 \cdot \text{glint} \cdot \left(0.50 + 0.50 \cdot W_{\text{MWIR}}\right)
```

```math
\text{lookDownFactor} = 1.0 - \text{lookStrength} \cdot (1.0 - \text{bgRej}) \cdot \text{clutter}
```

### 3. Solar Glare & Cloud-Deck Gating

When the sun is bright (`sun > 0.20`), unobscured by clouds, and within the glare cone (`cosAngle > 0.90`, cone narrows from **`20°`** on early MWIR to **`6°`** on dual-band):

- **IRST / FLIR sensors:** Strong blinding glare down to **`0.25–0.62×`** range.
- **IR missile seekers:** Softer range glare down to **`0.72–0.86×`** so missiles can still launch toward the sun and physically play out Chase-the-Sun spoofing in flight.

### 4. Cloud & Precipitation Attenuation + Burn-Through

| Sky / Cloud Relation | Multiplier | Precipitation | Multiplier |
| --- | --- | --- | --- |
| **`Clear`** | `1.00×` | **Rain** | `× 0.82` |
| **`Scattered`** | `0.82×` | **Snow** | `× 0.68` |
| **`BrokenInside`** | `0.62×` | **Fog** | `× 0.55` |
| **`BrokenAcross`** | `0.48×` | *(Combined floor)* | **`0.22×`** |
| **`OvercastInside`** | `0.42×` | **Burn-through (Dry)** | **`0.80 nmi`** floor* |
| **`OvercastAcross`** | `0.28×` | **Burn-through (Hot Plume / AB)** | **`1.15 nmi`** floor* |

*\*Burn-through floors are safely capped at `min(0.35 × baseNM, 0.50 × clearNM)` so weather never extends a missile past its clear-sky range.*

### 5. Chase the Sun — 4 Seeker Spoofing Tiers

Spoofing starts only after **`> 0.35 s`** of flight time, climbs while the target stays in the missile's capture cone with visible sun, and decays rapidly at **`-2.0 / s`** whenever the missile turns away or clouds block the sun. Flying above the cloud deck restores full sunlight.

| Tier | Representative Missiles | Capture Cone | Dwell Time | Sun Resistance |
| --- | --- | --- | --- | --- |
| **Early (Gen 1–2)** | `AIM-9B`, `R-3S` | **`15°`** | **`0.30 s`** | **`0.00`** (very easily spoofed) |
| **Early Gen 3** | `AIM-9L`, `R-60` | **`6°`** | **`0.50 s`** | **`0.45`** |
| **IRCCM Gen 3** | `AIM-9M`, `R-73`, `Stinger` | **`3°`** | **`0.70 s`** | **`0.75`** *(close AB `< 2 nmi` defends lock!)* |
| **Dual-Band IIR** | `AIM-9X`, `IRIS-T`, `PL-10`, `RIM-116` | **`0°`** | — | **100% immune** |

### Worked Example 1: `AIM-9L` Overcast Burn-Through vs. Vanilla `10 m` Bug

Consider an `AIM-9L` (`5.0 nmi` base seeker range) firing through a thick **overcast cloud deck + fog** (`OvercastAcross 0.28 × Fog 0.55 = 0.154` → clamped to the **`0.22×`** floor):

- **Vanilla *Sea Power*:** `5.0 nmi × 0.001 = 0.005 nmi` (**~9–10 meters!** — virtually impossible to launch).
- **SPEAR vs. reference dry target (`5.0 nmi` clear range):**
  `5.0 × 0.22 = 1.10 nmi` (well above the `0.80 nmi` dry floor).
- **SPEAR vs. afterburning target (`5.0 nmi` clear range):**
  Raw attenuated range is `1.10 nmi`, and the hot-plume burn-through floor lifts it to **`1.15 nmi`**.
- **SPEAR vs. cold head-on target (`2.5 nmi` clear range):**
  `2.5 × 0.22 = 0.55 nmi`, safely lifted by burn-through to **`0.80 nmi`**.

### Worked Example 2: `OLS-27` vs. `EOTS` Looking Down Over Sunlit Ocean

Comparing steep look-down (`lookStrength = 1.0`) combined sky × sea-glint factor (`skyFactor × lookDownFactor`):

| Sensor | `bgRej` | `MWIR` Weight | Night (`sun = 0`) Combined Factor | Sunlit Midday (`sun = 1`) Combined Factor |
| --- | --- | --- | --- | --- |
| **`OLS-27` (`EarlyMwir`)** | `0.15` | `0.85` | `1.060 × 0.796` = **`0.844×`** | `0.955 × 0.592` = **`0.565×`** |
| **`EOTS` (`ModernDualBand`)** | `0.85` | `0.55` | `1.060 × 0.964` = **`1.022×`** | `0.964 × 0.934` = **`0.900×`** |

At night, even the Cold War `OLS-27` keeps **`84%`** of its look-down range. Under a blazing midday sun, ocean glint cuts `OLS-27` down to **`~56%`** — while dual-band `EOTS` stays rock-solid at **`90%`**.

## What to Expect In-Game

- **Use the sun tactically:** Against Cold War and early Gen 3 IR missiles, break hard toward a bright visible sun — just remember overcast clouds shield the missile from seeing it, while climbing *above* the deck brings the sun back!
- **Close AB beats IRCCM Gen 3 spoofing:** Against `AIM-9M`, `R-73`, or `Stinger`, a blazing afterburner inside `2 nmi` can actually help the missile stay locked instead of jumping onto the sun outside a tight `1.8°` edge.
- **No more stuck fighters in overcast:** Overcast skies shorten IR shots cleanly instead of reducing seekers to 10 meters.
- **Fight at night with older jets:** Cold War IRSTs and early Sidewinders perform meaningfully better after sunset over dark ocean water.
- **Yellow event alert:** When Chase the Sun hijacks a missile in flight, SPEAR logs a yellow **`SUN LOCK:`** event so you immediately know the sun saved your aircraft (also works seamlessly with *ExtendedGuidance*).
- **Config toggles** in `BepInEx/config/com.spear.seapower.cfg`:
  - `[IR.Environment] EnableEnvironmentalEffects = true`
  - `[IR.Environment] EnableSunSpoofing = true`

## In-Game Screenshots

> **[Screenshot Placeholder]** *Midday chase showing a Cold War IR missile (e.g., `AIM-9B` or `AIM-9L`) pitching upward off target toward the visible sun disc alongside a yellow `SUN LOCK:` alert.*
<!-- Future screenshot: ir-chase-the-sun-spoof.png -->

> **[Screenshot Placeholder]** *High-altitude look-down intercept over sunlit ocean comparing `OLS-27` vs. `EOTS` range in the Thermal Inspector (`Ctrl+Shift+F11`).*
<!-- Future screenshot: ir-sea-glint-lookdown.png -->

---

[← Back to DynamicIR Overview](DynamicIR) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/IR/Standalone/docs/kb/01_THERMAL_PHYSICS_AND_ARCHITECTURE.md)
