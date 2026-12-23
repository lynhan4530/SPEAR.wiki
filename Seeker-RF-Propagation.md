# RF Propagation: Look-Down, Doppler Notch & Multipath

SPEAR models real-world radar clutter, Doppler velocity filtering, sea-surface multipath fading, and wave-crest shadowing for active radar (`ARH`), semi-active radar (`SARH`), and radio-command (`CMD`) missiles. Older conical-scan missiles struggle over land and rough seas, beaming fighters can break early pulse-Doppler locks, and sea-skimmers gain genuine protection in high waves until a SAM dives steeply enough to look down past the horizon.

## Why This Exists (What Vanilla *Sea Power* Does)

In vanilla *Sea Power*, airborne and surface-launched RF missiles fly in an idealized bubble that ignores almost all near-surface radar physics:

- Active radar seekers never evaluate look-down clutter, Doppler filtering, or seeker technology generation.
- Semi-active radar seekers bypass radar echo calculations entirely, letting shipboard illuminators hold crisp locks on wave-top sea-skimmers at extreme grazing angles.
- Radio-command guidance links ignore look-down clutter penalties against low targets hugging terrain or ocean swells.
- A flat sea-state penalty (`1 - 0.05 × SeaState`) applies only to ships and surfaced submarines — completely ignoring aircraft and sea-skimming missiles.
- Low-altitude intercept difficulty relies on a static dice penalty that ignores sea state, radar band, grazing angle, and seeker generation.

## How It Works in the Real World

**4/3-Earth Radar Horizon & Look-Down Clutter:** Atmospheric refraction bends radar waves slightly past the visual horizon (modeled as a 4/3-radius Earth). Whenever a missile looks *down* below its radar horizon onto a target backed by waves or terrain, the ground or sea reflects intense unwanted clutter straight into the seeker's mainlobe. Land produces much stronger, rougher clutter than calm water, and rough seas throw sharply stronger sea clutter than glassy water.

**Clutter-Gated Doppler Notch:** Pulse-Doppler (`PD`) seekers separate moving aircraft from stationary ground/sea clutter using the Doppler frequency shift created by radial velocity (`v_rad`). If a fighter turns roughly 90° perpendicular to the radar ("beaming" / entering the notch), its radial speed matches the ground clutter and gets filtered out along with the noise.

- **Monostatic (`ARH`):** Uses the target's radial speed relative to the missile itself.
- **Bistatic (`SARH`):** Uses the average of the target's radial speed toward the ship/aircraft illuminator *and* toward the missile: $`0.5 \times v \cdot (\hat{u}_{IT} + \hat{u}_{ST})`$.
- **Surface Targets Are Never Notched:** Ships and land vehicles move slowly relative to stationary clutter, so Doppler-notch logic applies strictly to airborne targets.

**Multipath Fading & Wave-Crest Shadowing:** Over calm water, radar waves bounce off the sea like a mirror (Lloyd's mirror effect), creating an image target beneath the waves that interferes with the real echo and pulls tracking elevation downward (glint). As waves grow rougher, specular reflection breaks up into diffuse scatter—and at **Sea State 3+**, tall wave crests physically block low-grazing sightlines to sea-skimmers for fractions of each wave cycle. A steep **diving SAM** increases the grazing angle (`ψ`), cutting both multipath and wave shadowing dramatically.

## The Math Behind It

### WMO Sea State Table

Wave roughness drives both specular scattering (`ρ_s`) and physical wave-crest shadowing. Root-mean-square wave height is $`\sigma_h = 0.25 H_s`$.

| Sea State | Significant Wave Height `H_s` (m) | RMS Roughness `σ_h` (m) | Wave Period `T_p` (s) |
| --- | --- | --- | --- |
| SS0 | 0.00 | 0.000 | 2.0 |
| SS1 | 0.10 | 0.025 | 3.0 |
| SS2 | 0.30 | 0.075 | 3.8 |
| SS3 | 0.85 | 0.213 | 4.8 |
| SS4 | 1.85 | 0.463 | 6.2 |
| SS5 | 3.25 | 0.813 | 7.8 |
| SS6 | 5.00 | 1.250 | 9.2 |
| SS7 | 7.50 | 1.875 | 11.0 |
| SS8 | 11.50 | 2.875 | 13.0 |
| SS9 | 14.00 | 3.500 | 14.5 |

### Seeker Generation Tiers *(Gameplay Estimate)*

Every RF seeker is classified into one of four technology tiers controlling its clutter rejection, Doppler notch width, and multipath resilience:

| Tier | Doppler | Notch Half-Width | Look-Down Sea (`SS0 → SS6`) | Look-Down Land | Notch Floor (`Sea / Land`) | Multipath Resistance | Max Grazing `ψ` (X-band) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **`ConicalScan`** | No | — | `0.70 → 0.34` | `0.28` | `0.34 / 0.28` | `0.05` | `4.0°` |
| **`EarlyMonopulsePd`** | Yes | `75 kt` (`×1.20` opening) | `0.88 → 0.68` | `0.62` | `0.22 / 0.15` | `0.30` | `3.2°` |
| **`ModernMonopulsePd`** | Yes | `42 kt` | `0.95 → 0.82` | `0.78` | `0.32 / 0.24` | `0.62` | `2.2°` |
| **`AesaDigital`** | Yes | `24 kt` | `0.98 → 0.90` | `0.88` | `0.45 / 0.35` | `0.85` | `1.5°` |

*Early pulse-Doppler seekers (`EarlyMonopulsePd`) suffer a `×1.20` wider notch and `×0.88` background multiplier when a target is actively opening (tail-chase), modeling early medium-PRF receding-target clutter overlap.*

### Raised-Cosine Doppler Notch

With normalized radial velocity $`u = \frac{|v_{\text{rad}}|}{\text{notchWidth}}`$:

```math
d_{\text{notch}}(u) = \begin{cases} 1.0 & u \le 0.35 \\ 0.5\left(1 + \cos\!\big(\pi(u - 0.35)\big)\right) & 0.35 < u < 1.35 \\ 0.0 & u \ge 1.35 \end{cases}
```

- **`[NOTCH]`** displays when Doppler is present, clutter weight exceeds `0.25`, and `d_notch ≥ 0.55`.
- **SARH Lock Block:** Semi-active illumination cannot hold lock during active wave-crest shadowing or when `d_notch ≥ 0.70`.
- **CMD Radio Link Break:** Command-guided links drop when `d_notch ≥ 0.75` beyond `25%` of the fire-control radar's max range.

### Rayleigh Specular Multipath & Wave Shadowing

The Rayleigh surface roughness parameter and specular reflection coefficient are:

```math
g = \frac{4\pi \, \sigma_h \, \sin\psi}{\lambda}, \qquad \rho_s = e^{-0.5\, g^2}
```

Lloyd's mirror path-length phase interference uses sensor height $`h_s`$, target height $`h_t`$, wavelength $\lambda$, and horizontal range $d$: $`\phi = \frac{4\pi h_s h_t}{\lambda d} + \pi`$. For rough seas (`SS ≥ 3`), grazing angle $`\psi \lt 3.5^\circ`$, and target altitude below the wave-shadow ceiling:

```math
h_{\text{ceil}} = 2.5 \, H_s + 2.0\text{ m}
```

targets are deterministically occluded by wave crests for a fraction of each wave period (duty cycle capped at **`0.60`**):

```math
\text{dutyCycle} = \left(1 - \frac{h_t}{h_{\text{ceil}}}\right)\left(1 - \frac{\psi}{3.5^\circ}\right)\left(\frac{\text{SeaState} - 2}{4}\right) \times 0.60
```

Finally, SPEAR replaces vanilla's static low-altitude dice penalty with a physical retention factor computed from clutter degradation and multipath/wave-shadow loss:

```math
\text{retention} = \max\!\big(0.15, \text{clutterHit} \times \text{multipathHit}\big)
```

### Worked Examples

**1. `AIM-54A` vs. `PL-15` Against a Beaming Low Fighter (SS4)**

A low-altitude fighter turns across the beam over **Sea State 4** (`seaT = 4/6 = 0.667`) in full look-down, holding `|v_rad| = 30 kt` closing:

- **`AIM-54A` (`EarlyMonopulsePd`, `75 kt` notch, sea `0.88 → 0.68`, floor `0.22`):**
  - Background sea clutter: `0.88 + (0.68 - 0.88) × (4/6) = 0.747`.
  - Normalized speed: `u = 30 / 75 = 0.40`.
  - Notch depth: `0.5 × (1 + cos(0.05π)) = 0.994` → **deeply notched (`[NOTCH]`)**.
  - Range multiplier: `0.747 × (1 - 0.994) + 0.22 × 0.994 = 0.223×` (loses ~78% of detection range!).
  - Clutter hit retention drops to **`0.467`** (`lerp(0.80, 0.52, 0.994) × (0.85 + 0.15 × 0.30)`).
- **`PL-15` (`AesaDigital`, `24 kt` notch, sea `0.98 → 0.90`, floor `0.45`):**
  - Background sea clutter: `0.98 + (0.90 - 0.98) × (4/6) = 0.927`.
  - Normalized speed: `u = 30 / 24 = 1.25`.
  - Notch depth: `0.5 × (1 + cos(0.90π)) = 0.024` → **outside the notch** (no tag).
  - Range multiplier: `0.927 × (1 - 0.024) + 0.45 × 0.024 = 0.915×` (keeps ~92% of its range and `1.00` clutter hit retention!).

**2. Sea-Skimmer Wave-Crest Shadowing (`h_t = 4.0 m`, `ψ = 1.0°`)**

- At **Sea State 4** (`H_s = 1.85 m`, `T_p = 6.2 s`): wave ceiling is `2.5 × 1.85 + 2.0 = 6.625 m` (`≈ 6.6 m`). Since `4.0 m < 6.625 m`, `heightRatio = 0.396`, `angleRatio = 0.714`, `seaFactor = 0.50` → **`dutyCycle = 0.085`** (`8.5%` occluded, or `~0.53 s` per wave cycle, blocking lock during crests with `[WAVE SHADOW]`).
- At **Sea State 6** (`H_s = 5.00 m`, `T_p = 9.2 s`): ceiling jumps to `14.5 m`, giving `heightRatio = 0.724`, `seaFactor = 1.00` → **`dutyCycle = 0.310`** (`31%` occluded, or `~2.86 s` of every `9.2 s` wave cycle!).

## What to Expect In-Game

- **Notching Actually Works (Depending on Era):** Turning perpendicular to an `AIM-7` or `AIM-54A` over land or water triggers `[NOTCH]` and breaks lock or dramatically shortens detection range. Modern `AESA` missiles like `PL-15` demand a razor-tight beam to notch.
- **Rough Weather Shields Sea-Skimmers:** In **SS3+**, missiles flying below wave-crest height intermittently flash `[WAVE SHADOW]` and degrade low-angle shipborne SAMs. Lofted missiles diving from above steepen `ψ` above `3.5°` and slice cleanly through the shadow layer.
- **Terrain Masking Matters:** Low-level attack flights over land trigger heavier clutter (`[LOOK-DOWN]`) than identical flights over glassy water, rewarding nap-of-the-earth routing against older seekers.
- **Native UI Tags:** Click any in-flight RF missile to see `[LOOK-DOWN]`, `[NOTCH]`, `[MULTIPATH]`, and `[WAVE SHADOW]` directly inside the native seeker panel.
- **Diagnostics & Config:** Press **`Ctrl+Shift+F7`** to open the live Seeker Diagnostics overlay (sea state, `Vr/gate`, active tags). Toggle native tags via `[Seeker.UI] EnableNativeSeekerUiBadges` or logging via `[Seeker.Diagnostics] VerboseLogging` under **`F10 → SPEAR`** / **`Ctrl+Shift+F8`**.
- **Scope Notes:** Bistatic `SARH` missiles evaluate multipath on *both* the missile-to-target leg and the shipboard illuminator leg (weighted `0.75×` on the illuminator fade/glint), so a low masthead illuminator can still suffer sea-skimmer multipath even as a lofted SAM dives steeply onto the target.

## In-Game Screenshots

> **[Screenshot Placeholder]** *Split-screen or sequential native Missile Seeker panel on an `AIM-54A` (`Early PD`) vs. `PL-15` (`AESA`) pursuing a low beaming fighter at SS4 — showing `[NOTCH]` and reduced detection on the Phoenix alongside steady track on the PL-15.*
<!-- Future screenshot: seeker-rf-notch-aim54-vs-pl15.png -->

> **[Screenshot Placeholder]** *`Ctrl+Shift+F7` Seeker Diagnostics overlay during a Sea State 5 sea-skimmer engagement showing `[WAVE SHADOW]` and `[MULTIPATH]` tags flashing on a low-grazing interceptor missile.*
<!-- Future screenshot: seeker-rf-wave-shadow-ss5.png -->

## Further Details

**Optional Modder Overrides:** Enable `[Seeker.ExternalProfiles] EnableExternalProfiles` (on by default) and drop a `seeker_profiles.ini` or `seeker/*.ini` file into any active mod folder to customize seeker tier, radar band, notch width, or multipath resistance. Set `AllowExternalOverrides = true` if you want external files to overwrite built-in catalog rows.

**Troubleshooting:** If an older missile appears unaffected by notching against a surface ship, that is intentional — Doppler notching only applies to airborne targets. If `[NOTCH]` does not show in the native seeker panel, confirm `[Seeker.UI] EnableNativeSeekerUiBadges` is enabled and verify the target is actually inside look-down clutter geometry.

---

[← Back to Seeker Overview](Seeker) · [Wiki Home](Home) · [Technical Reference](https://github.com/lynhan4530/SPEAR/blob/main/docs/internal/Seeker/PHASE_1_CLUTTER_DOPPLER_MULTIPATH.md)
