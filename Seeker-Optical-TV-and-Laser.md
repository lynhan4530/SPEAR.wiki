# Optical Seekers: TV/EO Contrast & Two-Leg Laser Extinction

Brings real-world atmospheric optics, targeting-pod limits, and gimbal kinematics to **Laser-guided** (`67` munitions, `59` designators) and **TV / Electro-Optical** (`36` munitions) weapons—including guided bombs, missiles, and laser-guided artillery projectiles.

## Why This Exists (What Vanilla *Sea Power* Does)

Vanilla *Sea Power* treats optical weapons almost like all-weather radar:
- **All-weather magic lasers:** Vanilla laser designators and laser seekers ignore clouds, rain, snow, fog, and sea spray completely, mark **59/59** pods as night-capable (including Cold War daylight-only pods), and suffer an engine bug that double-offsets the seeker range check and leaves `0`-range weapons broken.
- **No pod banking/body masking:** An aircraft can bank sharply away or invert and still lase through its own wing or fuselage.
- **Flat TV/EO tracking & zero-error datalinks:** Vanilla TV missiles ignore optical background contrast, dusk washout, and direct sun glare, snap straight along the missile nose with no gimbal limit, and transmit zero-error target positions back to the shooter.

## How It Works in the Real World

1. **Two-Leg 1.064 µm Laser Extinction:** Semi-active laser homing (SALH) requires clear optical energy along **two separate paths**—from the **designator to the target** (Leg 1) *and* from the **target back up to the weapon's seeker** (Leg 2). Clouds, rain, snow, thick fog, and rough sea spray scatter 1.064 µm near-infrared light along *both* legs.
2. **Solid Overcast Blocks Optical Weapons:** Laser beams and TV/EO cameras cannot see through solid overcast cloud decks. To employ LGBs or TV missiles under overcast, the aircraft must drop **below the cloud base**. *(Note: Automatic AI cloud-dip strike profiles are planned for the future `SPEAR.AI` pillar—until then, manually order your strike aircraft below the cloud deck!)*
3. **Daylight-Only Cold War Pods & Pod Masking:** Early targeting pods (`AN/AVQ-23 Pave Spike`, `ATLIS`, `Su-25` laser, `Kaira-23L`) lacked FLIR and could only designate in daylight. Furthermore, belly/chin airborne pods lose line-of-sight when the carrier aircraft banks away so the target rises above the wing/fuselage plane (`> 12°` above local plane).
4. **TV/EO Contrast, Dusk & Glare:** Early analog contrast trackers (`AGM-65A/B`, `GBU-8`, `Walleye`, `Kh-29T`) rely on stark sunlit edges; twilight/dusk, flat gray skies, terrain clutter, or looking straight into the sun or shimmering ocean sun-glint rapidly degrade lock range. Modern EO/DSMAC seekers resist contrast washout much better.
5. **Laser Beam-Riders:** Weapons like `Starstreak` ride a rear-facing projected laser grid rather than homing on a reflected spot and are flagged accurately as `[BEAM RIDER]`.

## The Math Behind It

Atmospheric coefficients and contrast curves below are calibrated **`[Gameplay Estimate]`** parameters matched to *Sea Power*'s visual weather model.

### 1. Two-Leg Laser Transmittance (Beer-Lambert + Cloud Deck)

Each leg (`designator → target` and `target → seeker`) computes atmospheric transmittance $`T = e^{-\beta R_{\text{km}}} \cdot M_{\text{cloud}}`$:

| Weather / Cloud Condition | Extinction Add ($\beta$, km⁻¹) or Cloud Multiplier |
| --- | --- |
| **Clear air (sea level → high alt)** | `0.045 / km` × altitude aerosol scale (`3.5 km` scale height) |
| **Rain / Snow / Fog** *(below cloud base)* | `+0.14` (Rain) / `+0.26` (Snow) / `+0.34` (Fog) |
| **Rough Sea Spray** *(Sea State ≥ 4, `< 45 m`)* | up to `+0.16 / km` |
| **Scattered / Broken Clouds** | `0.72×` (Scattered) · `0.48×` (Broken inside) · `0.34×` (Broken across) |
| **Overcast Cloud Deck** | **`0.00×` across** (`[CLOUD BLOCKED]`) · `0.04×` inside (`> 350 m` blocked) |

- **Lock thresholds:** Leg 1 must retain $`T_1 \ge \mathbf{0.14}`$ and the two-leg product must satisfy $`T_1 \cdot T_2 \ge \mathbf{0.08}`$.
- **Daylight-only pod cutoff:** Rejected when sunlight intensity falls below `0.25` (`[DAY-ONLY POD]`).

### 2. TV/EO Contrast, Dusk & Sun Glare Multipliers

| Factor | Early Analog TV (`EarlyTvContrast`) | Modern EO / DSMAC (`ModernEoDsmac`) |
| --- | --- | --- |
| **Background (Sky / Sea / Land)** | `1.00×` / `0.92→0.76×` / `0.78×` | `1.00×` / `0.98→0.90×` / `0.94×` |
| **Dusk / Twilight (`sun < 0.55`)** | Down to `0.55×` (`-45%`) | Down to `0.86×` (`-14%`) |
| **Flat Overcast (below deck)** | `0.86×` | `0.95×` |
| **Direct Sun Glare** | Within `24°` cone (down to `0.42×`) | Within `10°` cone (down to `0.76×`) |
| **Ocean Sun-Glint (looking down)** | Within `24–34°` cone (down to `0.58×`) | Within `10–15°` cone (down to `0.84×`) |
| **Datalink Track Error (Bearing / Range)** | `0.50°` / `18%` of range | `0.20°` / `8%` of range |
| **Slew Rate / Blind Coast Window** | `35 °/s` · `3.5 s` coast | `55 °/s` · `5.0 s` coast |

### Worked Example: LGB Release in Fog vs. Clear Air
Consider a `GBU-12` released `4.0 km` (`2.16 nmi`) from a target while the laser pod orbits `5.0 km` (`2.70 nmi`) away below the cloud base:
- **Clear air ($\beta \approx 0.040\text{/km}$):** $`T_1 = e^{-0.20} = 0.82`$, $`T_2 = e^{-0.16} = 0.85`$, combined $`T_1 T_2 = \mathbf{0.70} \gg 0.08`$ → crisp laser lock.
- **Dense Fog ($\beta \approx 0.38\text{/km}$):** $`T_1 = e^{-1.90} = 0.15`$ (barely above `0.14`), $`T_2 = e^{-1.52} = 0.22`$, combined $`T_1 T_2 = \mathbf{0.033} \lt 0.08`$ → seeker loses the reflected laser spot (`[WEATHER/HAZE]`) and enters a `5.0 s` blind ballistic coast unless the designator moves closer!

## What to Expect In-Game

- **Drop beneath the cloud deck for LGBs & TV strikes:** If the mission has `Overcast` clouds, attacking from above the clouds triggers `[CLOUD BLOCKED]`. Descend below the cloud base to establish line-of-sight.
- **Keep your designator wing level/banked gently:** Banking hard away from the target masks belly/chin targeting pods (`[POD MASKED]`), forcing the bomb to coast blindly (`[COASTING]`) until the spot returns (`[REACQ]`).
- **Avoid attacking into a low sun with Cold War TV weapons:** Early Mavericks and Walleyes suffer `[SUN GLARE]` and `[LOW CONTRAST]` at dusk or when staring straight into sunlit ocean glint—attack with the sun behind you.
- **Inspect live status:** Click any in-flight optical bomb/missile for native badges (`[CLOUD BLOCKED]`, `[DAY-ONLY POD]`, `[POD MASKED]`, `[SUN GLARE]`, `[LOW CONTRAST]`, `[WEATHER/HAZE]`, `[GIMBAL LIMIT]`, `[COASTING]`, `[REACQ]`), or press **`Ctrl+Shift+F7`** for full telemetry.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Native seeker badge showing `[CLOUD BLOCKED]` above an overcast layer vs. clean lock after descending below the cloud base.*
<!-- Future screenshot: seeker-optical-laser-overcast-block.png -->

> **[Screenshot Placeholder]** *`Ctrl+Shift+F7` Seeker Diagnostics displaying TV/EO `[LOW CONTRAST]` / `[SUN GLARE]` factors during a dusk attack.*
<!-- Future screenshot: seeker-optical-tv-dusk-glare.png -->

---

[← Back to Seeker Overview](Seeker) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_4_OPTICAL_TV_LASER.md)
